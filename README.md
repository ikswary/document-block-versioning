# 연 5억 행 버전 이력이 쌓이는 웹 에디터 백엔드

> **재구성본 안내.** 이 저장소는 회사 코드가 아닙니다. 전 직장에서 도메인 설계를 주도하고 구현·운영한(2021.12 ~ 2022.03 재구축, 2025.11까지 운영·최적화) 번역·검수용 웹 에디터 백엔드의 편집 단위·버전 모델을, 퇴사 뒤 회사 코드·데이터 없이 처음부터 다시 구현했습니다. 회사·고객사 이름과 실제 업무 데이터·API는 넣지 않았고, 구현과 테스트 작성에는 AI 코딩 에이전트를 썼습니다. 타입 수·이력 규모·DB 지표·Read Replica 대응은 운영 경험이고, 이 저장소에는 대표 4개 타입과 버전·계보 모델만 있습니다. 둘의 경계는 끝의 [`공개 코드와 증명 범위`](#공개-코드와-증명-범위)에 표로 정리했습니다.

> 문서 전체를 저장하고 콘텐츠 타입별 로직이 결합된 MVP 구조에서는 작은 편집과 신규 타입 추가가 여러 저장·직렬화 코드 변경으로 번졌습니다.
>
> 서버 측 편집 데이터를 `EditorUnit`으로 단위화하고 값·위치·액션 정책, 유효구간과 수정·분할·병합 계보를 공통 모델로 설계했습니다.
>
> 운영 중 버전 행이 연 5억 행씩 쌓이며 최신 Unit 조회가 이력 행까지 훑는 읽기 부하가 생겼습니다. 인덱스를 최신·이력용 부분 인덱스로 나누고, 남은 부하는 지연을 허용하는 조회부터 Read Replica로 분산했으며, 복제 지연으로 후처리가 최신 상태를 놓치자 그 조회만 Primary로 돌렸습니다.

## 설계가 운영 규모에 따라 어떻게 바뀌었나

| 단계 | 문제·변화 | 선택 | 결과·대가 |
|---|---|---|---|
| 초기 | 문서 전체 저장과 타입별 강결합 | `EditorUnit`을 서버 측 편집 최소 단위로 정의 | 부분 저장과 타입별 동작 분리 |
| 확장 | 요구사항이 다른 편집 리소스 증가 | 공통 저장·버전 규칙과 타입별 값·위치·액션 정책 | 실제 21개 타입 운영 |
| 성장 | 과거 이력을 보존하며 단일 테이블 증가 | 유효구간과 계보를 유지하고 조회 경로 최적화 | 연간 약 5억 신규 row, DB 부하 증가 |
| 교정 | CPU 상승과 Replica 최신 row 누락 | 부분 인덱스·Read Replica, 최신 조회 Primary 분리 | CPU 피크 약 90%→30~40%, 같은 최신 row 누락 재관측 없음 |

이 프로젝트의 핵심은 확장 모델을 만든 시점에서 끝나지 않고, 그 모델이 만든 이력 비용과 읽기 일관성 문제까지 장기 운영에서 교정한 경험입니다.

## 왜 EditorUnit이 필요했나

- **변경 범위가 너무 컸습니다.** 작은 수정도 문서 전체 저장으로 이어지고, 새 콘텐츠 타입은 직렬화·저장·동작 코드를 함께 바꿔야 했습니다.
- **작업물의 형태가 바뀌었습니다.** 편집 단위가 수정될 뿐 아니라 분할·병합되고 후속 공정으로 복제돼 단일 ID나 위치만으로 관계를 이어갈 수 없었습니다.
- **과거 이력을 버릴 수 없었습니다.** 최신 Unit이 과거 Unit을 의존하는 경우가 있어 현재 행만 남기는 방식으로 단순화할 수 없었습니다.

## 핵심 모델: EditorUnit

| 문제 | 모델 선택 | 책임 |
|---|---|---|
| 문서 전체 저장 | 편집 가능한 최소 단위 `EditorUnit` | 변경된 Unit만 새 버전으로 기록 |
| 타입별 강결합 | `EditorUnitType`과 타입별 서비스 | create·modify·split·merge 정책 분리 |
| 값·위치 구조의 차이 | `UnitValue`와 `UnitPosition` | 내용과 정렬 규칙을 독립된 축으로 확장 |
| 수정·분할·병합 추적 | 논리 `key`·유효구간·origin 집합 | 수정 연속성·현재성·파생 관계 보존 |

### 편집 단위와 재사용

텍스트 한 줄, 이미지 한 장처럼 사용자가 독립적으로 편집하는 범위를 하나의 Unit으로 두고, Unit 조합으로 에디터를 구성했습니다. 저장 단위와 추적 단위가 함께 작아져 문서 전체를 매번 다시 기록하지 않아도 됩니다.

`EditorUnitType`의 경계는 프론트엔드 컴포넌트와 대응했습니다. 예를 들어 원문 뷰와 번역문 뷰는 서로 다른 화면 역할을 가지지만 같은 텍스트 Unit 타입을 재사용할 수 있습니다. 이 경계 덕분에 백엔드 저장 모델과 프론트엔드 구성 요소가 같은 확장 단위를 공유했습니다.

### 타입별 액션

`UnitTypeDispatcher`는 구체 타입을 직접 분기하지 않고 등록된 타입별 서비스에 create·modify·split·merge를 위임합니다. 공통 동작은 기본 구현을 사용하고, 이미지 분할·병합 거부나 경로 검증처럼 의미가 갈리는 동작만 타입별로 구현합니다.

```mermaid
flowchart LR
    SVC["EditorUnitEditService"] -->|"type"| DISP{{"UnitTypeDispatcher"}}
    DISP --> SVCS["타입별 UnitTypeService<br/>SubscriptionText · Image · TextBox · Comment"]
    SVCS -->|"create · split · merge · modify"| OUT["변환 결과"]
    DISP -. "미등록 타입" .-> EX1["UnsupportedUnitTypeException"]
    SVCS -. "타입 정책상 거부" .-> EX2["UnsupportedSplit / MergeException"]
```

공개 재구성에서 새 종류를 추가하려면 `EditorUnitType` 하위 타입과 전용 서비스가 필요합니다. 기존 `UnitValue`·`UnitPosition`을 재사용할 수 없는 경우에는 해당 타입도 함께 추가합니다. 런타임 설정만으로 임의 타입이 추가되는 구조는 아닙니다.

### 값과 위치의 두 확장 축

`EditorUnitContent`는 값과 위치를 한 객체로 묶되, 두 정책은 별도 sealed hierarchy로 분리합니다.

| 축 | 확장점 | 공통 계약 | 얻은 것 |
|---|---|---|---|
| 값 | `UnitValue` | `textContent()` | 검색·미리보기용 평문 추출 |
| 위치 | `UnitPosition` | `sortKey()` | 위치 종류가 달라도 하나의 정렬 결과 생성 |

각 `EditorUnitType<V, P>`가 사용할 값·위치 타입을 선언하고 parsing을 구현하도록 강제해 매핑 누락을 컴파일 단계로 앞당겼습니다. 대신 persistence 경계에서 `<*, *>`를 다루는 구간과 새로운 sealed subtype 추가에는 코드 변경이 필요합니다.

## 형태가 바뀌어도 이어지는 작업물 관계

세 식별 축은 서로 다른 질문에 답합니다.

- **논리 `key`** — 수정 전후 버전이 같은 편집 단위인가?
- **유효구간 `[validFrom, validTo)`** — 특정 시점에 어떤 버전이 현재였는가?
- **origin Unit UUID 집합** — 분할·병합·복제 뒤 어떤 원본에서 파생됐는가?

수정 시 기존 행을 덮어쓰지 않고 유효구간을 닫은 뒤 같은 `key`의 새 버전을 추가합니다.

```mermaid
flowchart LR
    subgraph BEFORE["modify 전 · key=K"]
        R1["id=1 · [validFrom, null) · 최신"]
    end
    subgraph AFTER["modify(at) 후 · key=K"]
        R1C["id=1 · [validFrom, at) · 닫힘"]
        R2["id=2 · [at, null) · 최신"]
    end
    BEFORE -->|"endAt + append"| AFTER
```

같은 Unit에 대한 동시 저장은 잠금과 최신 버전 검증으로 직렬화했습니다. 먼저 저장된 변경 뒤의 두 번째 저장은 stale 변경으로 실패시키고, 호출자가 최신 상태를 다시 읽어 변경을 재적용하도록 했습니다. 자동 병합보다 충돌을 드러내는 쪽을 선택한 것입니다.

## 대규모 이력의 운영 비용과 교정

### 부분 인덱스와 읽기 분리

최신 Unit이 과거 Unit을 참조하는 경우가 있어 이력을 계속 보존했고, 모든 타입의 변경 행이 단일 테이블에 연간 약 5억 건씩 추가됐습니다. 조회 특성에 맞춰 최신 행용 부분 인덱스(`validTo IS NULL`)와 마감된 이력 행용 부분 인덱스로 나누고, 남은 부하는 Read Replica로 분산했습니다(Replica 분리 구현은 팀과 함께 했습니다).

이 조치 이후 운영 당시 CloudWatch에서 관측한 RDS CPU 피크는 약 90%에서 30~40%로 낮아졌습니다. 인덱스와 읽기 분산을 합친 결과라 각각의 몫은 나눠 재지 않았습니다. 공개 코드의 부하 테스트 결과가 아니며, p99 latency처럼 측정하지 않은 수치로 확장하지 않습니다.

### Replica lag 실패와 읽기 경로 재분류

초기에는 최신 row 조회까지 Replica로 보냈다가 replica lag 때문에 방금 저장된 최신 row가 조회에서 누락되는 문제를 겪었습니다. 이후 현재 상태 판정과 저장 직후 조회는 Primary, 지연을 허용할 수 있는 과거 이력 조회는 Replica로 분리했고 같은 누락은 다시 관측되지 않았습니다.

Replica를 단순한 읽기 확장 수단으로 보지 않고, **조회별 일관성 요구에 따라 사용할 수 있는 경로가 다르다**는 기준으로 교정한 사례입니다.

## 선택과 대가

- **이력 보존** — 작업물 계보와 과거 의존을 유지했지만 저장량과 인덱스 관리 비용을 떠안았습니다.
- **파티셔닝 보류** — 단순 시간 파티셔닝은 과거 행 의존과 시간 외 조건 조회에서 이점이 제한적이었습니다. 다른 키 기반 파티셔닝도 운영 복잡도 대비 효과가 불명확해 부분 인덱스와 읽기 분리를 먼저 적용했습니다.
- **sealed 타입** — 매핑 누락을 컴파일 단계에서 막는 대신 외부 설정만으로 동적 타입을 추가할 수 없습니다. 동적 플러그인이 필요해지면 런타임 registry로 경계를 바꿔야 합니다.
- **충돌 거부** — 두 변경을 자동 병합하지 않고 두 번째 stale 저장을 실패시켜 사용자가 최신 상태에서 재적용하게 했습니다.
- **수동 운영 복구** — 보존 이력은 복구 대상을 식별하는 근거였지만, 실제 복구는 개발자가 DB에서 현재 Unit을 비활성화하고 과거 Unit을 활성화하는 방식이었습니다.

## 공개 코드와 증명 범위

| 구분 | 이 README에서 다루는 범위 |
|-|-|
| 실제 운영 경험 | Unit별 버전 구조로의 재구축, 편집 리소스 21개 타입과 연 5억 행 이력 증가, 최신 행 부분 UNIQUE(exclusion constraint 대신 선택), 최신·이력용 부분 인덱스, Read Replica 분산과 최신 판정 조회의 Primary 전환, CPU 변화, 수동 DB 복구 |
| 공개 재구성 코드 | 대표 4개 타입의 값·위치 다형성, 유효구간 버전, 분할·병합 계보, stale 변경 거부, `asOf(t)` 조회 |
| 공개 범위 밖 | 실제 DB adapter·잠금 SQL·인덱스 DDL·Primary/Replica 라우팅, 운영 21개 타입과 CloudWatch 지표 |

### 공개 asOf(t)와 실제 복구의 차이

공개 코드의 `Editor.asOf(t)`는 `validFrom <= t < validTo` 조건으로 key별 유효 버전을 선택해 모델의 시점 조회 능력을 검증합니다.

![asOf(t) — 세 key의 유효구간에서 조회 시점에 해당하는 버전을 선택](assets/temporal-asof.svg)

이는 실제 운영에서 제공한 자동 복원 기능이 아닙니다. 실제 복구는 개발자가 DB에서 대상 Unit의 활성 상태를 직접 전환했습니다.

### 코드에서 확인할 것

| 확인할 질문 | 대표 코드 | 대표 테스트 |
|---|---|---|
| 버전·유효구간·계보는 어디에 있는가 | [`EditorUnit.kt`](src/main/kotlin/dev/portfolio/docversion/domain/EditorUnit.kt) | [`EditorUnitLineageTest.kt`](src/test/kotlin/dev/portfolio/docversion/EditorUnitLineageTest.kt) |
| 타입·값·위치 축은 어떻게 결합되는가 | [`EditorUnitType.kt`](src/main/kotlin/dev/portfolio/docversion/domain/EditorUnitType.kt), [`UnitValue.kt`](src/main/kotlin/dev/portfolio/docversion/domain/UnitValue.kt), [`UnitPosition.kt`](src/main/kotlin/dev/portfolio/docversion/domain/UnitPosition.kt) | [`ThreeAxisExtensibilityTest.kt`](src/test/kotlin/dev/portfolio/docversion/ThreeAxisExtensibilityTest.kt) |
| 타입별 액션을 어디서 위임하는가 | [`UnitTypeDispatcher.kt`](src/main/kotlin/dev/portfolio/docversion/app/UnitTypeDispatcher.kt) | [`UnitTypeDispatcherTest.kt`](src/test/kotlin/dev/portfolio/docversion/UnitTypeDispatcherTest.kt) |
| 시점별 버전을 어떻게 선택하는가 | [`Editor.kt`](src/main/kotlin/dev/portfolio/docversion/domain/Editor.kt) | [`EditorUnitTemporalTest.kt`](src/test/kotlin/dev/portfolio/docversion/EditorUnitTemporalTest.kt) |
| stale 변경을 어떻게 거부하는가 | [`EditorUnitEditService.kt`](src/main/kotlin/dev/portfolio/docversion/app/EditorUnitEditService.kt) | [`ConcurrencyLogicTest.kt`](src/test/kotlin/dev/portfolio/docversion/ConcurrencyLogicTest.kt) |

순수 Kotlin 단일 모듈로 도메인·애플리케이션 계층과 인메모리 repository 기반 단위 테스트를 포함합니다.

- **환경**: `./gradlew test` · Kotlin 2.0.21 · JDK 17 · Kotest 5.9.1
