# Fashion Planner

[![Repositories](https://img.shields.io/badge/Multi--Agent_Services-5_Public_Repos-111827?style=flat-square)](#레포-구성)
[![Knowledge Graph](https://img.shields.io/badge/Neo4j_GraphRAG-32%2C212_Products_%C2%B7_240_Styles-008CC1?style=flat-square&logo=neo4j&logoColor=white)](#핵심-설계와-구현-포인트)
[![Multimodal](https://img.shields.io/badge/OpenCLIP_%2B_DuckDB-79%2C174_Items_Indexed-2563EB?style=flat-square)](#핵심-설계와-구현-포인트)
[![E2E Verified](https://img.shields.io/badge/Offline_Stub_E2E-23%2F23_Passed-059669?style=flat-square)](#핵심-설계와-구현-포인트)
[![License](https://img.shields.io/badge/License-MIT_(Code)-475569?style=flat-square)](#고지)

> **"패션 매거진 트렌드 지식그래프(GraphRAG)와 멀티에이전트 협업으로 근거 기반 신상품 기획서 PNG를 생성하는 오픈소스 시스템"**

MD가 *"2027년 봄 발레코어에서 유행하는 핑크색 상의를 기획하고 싶어"*처럼 요청하면, 다섯 서비스가 **트렌드 분석 → 과잉재고 매칭 → 신상품 기획·이미지 생성 → 판매·시장 검토 → 통합 → 기획서 PNG 합성**의 6단계를 계약 검증과 함께 순차 실행하고 모든 응답의 출처와 해시를 기록합니다.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/kg-trend/.github/main/profile/system-dark.png">
  <img alt="시스템 구성: orchestrator가 trend, inventory, novelty, research를 차례로 호출하고 계약으로 검증해 기획서를 생성한다" src="https://raw.githubusercontent.com/kg-trend/.github/main/profile/system.png" width="900">
</picture>

---

## 레포 구성

모든 서비스는 독립 실행·테스트가 가능하며, [**`fashion-planner-orchestrator`**](https://github.com/kg-trend/fashion-planner-orchestrator)가 5개 레포를 Docker Compose와 JSON Schema 계약 게이트로 통합합니다.

| 레포 | 서비스 | 핵심 역할 |
|---|---|---|
| [**`fashion-planner-orchestrator`**](https://github.com/kg-trend/fashion-planner-orchestrator) | `orchestrator :8765` | 질의 구조화, 6단계 워크플로우·계약 검증, 실행 기록(SQLite·SHA-256), 웹 UI, 3200px 기획서 PNG, Docker 통합 배포 (**시작점**) |
| [**`fashion-planner-trend`**](https://github.com/kg-trend/fashion-planner-trend) | `trend :8768` | Vogue Korea 기사 LLM 구조화 추출, K-Fashion 표준 어휘 정규화, Neo4j 지식그래프 구축 및 결정적 Cypher 유사 상품 검색 |
| [**`fashion-planner-inventory`**](https://github.com/kg-trend/fashion-planner-inventory) | `inventory :8002` | 짝 카테고리·색 조합 규칙, read-only DuckDB SQL, OpenCLIP 멀티모달 필터 기반 동반 과잉재고 매칭 |
| [**`fashion-planner-novelty`**](https://github.com/kg-trend/fashion-planner-novelty) | `novelty :8767` | 근거 ID 연결 신상품 기획 초안(규칙 기반 자동 폴백 포함)과 2단계 상품→착장 이미지 생성 |
| [**`fashion-planner-research`**](https://github.com/kg-trend/fashion-planner-research) | `research :8766` | R2 집계 스냅샷 기반 과거 거래가(환율 환산)·고객 연령대(비식별)·원단 단가 참고값·마진 시나리오·선택적 타깃 가설 |

---

## 핵심 설계와 구현 포인트

- **계약으로 검증하는 6단계 파이프라인**: 서비스 간 직접 호출을 금지하고, 모든 요청·응답을 JSON Schema(Draft 2020-12) 동결 기준선(`baseline.json`)으로 검증합니다. 응답 원문은 SHA-256 내용 주소 blob과 SQLite 체크포인트에 보존하며 `partial`·`no_results`는 은폐하지 않습니다.
- **설명 가능한 Neo4j 지식그래프 (`trend`)**: `Style–Item–Article–Product–Brand`와 K-Fashion 공유 표준 어휘(`Category 4 · Color 21 · Material 26 · Pattern 19 · Detail 62`)를 연결해, 질의 시점에는 LLM 호출 없이 결정적 Cypher 탐색과 원문 블록 인용 근거를 반환합니다. *(연구 구축 그래프 기준: Article 193 · Style 240 · Item 528 · Product 32,212)*
- **규칙 + OpenCLIP 멀티모달 재고 매칭 (`inventory`)**: H&M 거래 데이터(의류 79,178건 중 **79,174건** 인덱싱) 기반 read-only DuckDB와 OpenCLIP(`ViT-B-32-quickgelu`, 흑백 이미지 0.6 + 영문 소재·디테일 텍스트 0.4) 필터, 4지표 백분위 순위로 동반 과잉재고를 결정적으로 선정합니다.
- **근거 추적형 신상품 기획·시각화 (`novelty`)**: 모든 기획 필드에 출처(`user_requested`/`evidence_observation`/`proposal`)를 부여하고, 검증 실패 시 규칙 기반 초안으로 폴백합니다. 상품 이미지 생성 후 동반 재고 상품과 함께 입힌 착장 이미지를 2단계 편집으로 완성합니다.
- **비식별·옵트인 시장 검토 (`research`)**: 오프라인 DuckDB로 생성한 단일 R2 집계 스냅샷을 프로세스당 1회 읽어 응답하며, 10명 미만 연령대 구간은 자동 숨김 처리합니다. 외부 LLM 전송은 기본 비활성(opt-in)입니다.
- **오프라인 재현성 (`stub` E2E 23/23)**: 외부 API 키·데이터셋·비용 없이 5개 컨테이너 전체 워크플로우와 3200px 기획서 생성을 검증하는 `stub` 프로필을 제공합니다.

<details>
<summary><b>6단계 워크플로우 시퀀스 &amp; 오프라인 stub 기획서 산출물 예시 보기</b></summary>

<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/kg-trend/.github/main/profile/sequence-workflow-dark.png">
  <img alt="6단계 워크플로우 시퀀스: 질의 구조화, trend, inventory, novelty, research, 통합, 기획서 PNG 생성 및 MD 결정" src="https://raw.githubusercontent.com/kg-trend/.github/main/profile/sequence-workflow.png" width="900">
</picture>

<br>

<img alt="오프라인 stub 프로필로 생성한 3열(Analysis, Design, Marketing) 기획서 PNG 예시" src="https://raw.githubusercontent.com/kg-trend/.github/main/profile/planning-sheet-example.png" width="900">

*오프라인 `stub` 프로필(합성 데이터·합성 이미지)로 생성한 기획서 예시입니다.*

</details>

---

## 기술 스택

`Python 3.11 / 3.12` · `FastAPI` · `Pydantic v2` · `JSON Schema (Draft 2020-12)` · `Neo4j 5.26 / AuraDB` · `DuckDB` · `SQLite` · `Cloudflare R2` · `OpenCLIP (ViT-B-32-quickgelu · PyTorch)` · `OpenAI API` · `Pillow` · `Vanilla ES Modules` · `Docker Compose` · `GitHub Actions`

---

## 빠르게 실행해 보기 (오프라인 `stub`, 비용 없음)

다섯 레포를 나란히 받은 뒤 합성 데이터만 사용하는 `stub` 프로필로 전체 워크플로우와 웹 UI(`http://127.0.0.1:18765`)를 실행할 수 있습니다. 자세한 절차와 `rehearsal`/`live` 프로필은 [orchestrator README](https://github.com/kg-trend/fashion-planner-orchestrator#readme)를 참고하세요.

```bash
mkdir fashion-planner && cd fashion-planner
for svc in orchestrator trend inventory novelty research; do
  git clone https://github.com/kg-trend/fashion-planner-$svc.git
done
cd fashion-planner-orchestrator
deploy/bin/fashion-planner init-env && deploy/bin/fashion-planner preflight stub
deploy/bin/fashion-planner build && deploy/bin/fashion-planner stub
```

## 생성 결과 예시

<p align="center">
  <img src="https://raw.githubusercontent.com/kg-trend/.github/main/profile/execution-result.png" alt="Fashion Planner가 생성한 기획서와 신상품·착장 이미지" width="100%">
</p>

---

## 고지

- 학습·교육 목적의 비상업 프로젝트입니다. Condé Nast, Vogue Korea(두산매거진), 무신사, H&M과 관련이 없으며 이들의 승인이나 후원을 받지 않았습니다. 'Vogue'는 해당 권리자의 상표입니다.
- 공개 레포에는 제3자 데이터(기사 원문, 이미지, 상품·거래 데이터)가 들어 있지 않습니다.
- 코드는 각 레포의 MIT 라이선스로 배포합니다. MIT 라이선스는 외부 데이터셋과 그 파생물에는 적용되지 않습니다.

**만든 사람들**: [Ryu-Jemu](https://github.com/Ryu-Jemu)(류제무) · [5aro](https://github.com/5aro) · [Chaewon-Leee](https://github.com/Chaewon-Leee)(이채원) · [ley0n7](https://github.com/ley0n7)(이윤지)
