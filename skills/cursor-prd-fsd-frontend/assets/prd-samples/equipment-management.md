# PRD: 설비 관리 화면

화면 라벨·문구는 [제품 용어집](../product-glossary.md)을 따른다. 설비 도메인 키는 용어집의 `equipment`를 사용한다 (`facility` 사용 금지).

## 목표

발전소 **전체설비** 목록을 한 화면에서 조회하고, **검색·호기·설비 구분·상태** 필터로 범위를 좁혀 본다. 초기 데이터는 BFF 목업 API로 제공하고, 추후 백엔드 설비 마스터 API로 교체할 수 있도록 계약을 유지한다.

## 범위 (라우트)

- Path: `/equipment`
- 메뉴: 사이드바 **설비 관리** (`equipment`), [`src/app/api/menu/route.ts`](../../src/app/api/menu/route.ts)와 일치

## 데이터 소스

| 항목 | 내용 |
| --- | --- |
| 엔드포인트 | `GET /api/equipments` |
| 응답 형식 | `{ total: number, equipments: Equipment[] }` |
| `Equipment` 필드 | `id`, `tagNo`, `name`, `category`, `unit`, `status`, `location?` |
| `status` 허용값 | `운전` \| `정지` \| `정비` \| `대기` |

타입 정의는 `@/shared/api/equipments`의 SSOT를 따른다.

## 화면 구성

### 헤더

- 제목: **설비 관리**
- 부가 문구: `전체설비 {total}건 · 필터 적용 시 {filteredCount}건 표시` (로딩 중에도 `total`은 직전 성공 값 또는 0으로 표시 가능)

### 필터 영역 (`aria-label="설비 필터"`)

| 컨트롤 | id / 접근성 | 동작 |
| --- | --- | --- |
| 검색 | `eq-search`, 라벨 "검색 (태그·명칭·위치·ID)" | `id`, `tagNo`, `name`, `location`에 대소문자 무관 부분 일치 |
| 호기 / 구역 | `eq-unit`, `aria-label` 호기 필터 | 단일 선택, `전체` 시 미적용 |
| 설비 구분 | `eq-category` | 데이터에 존재하는 `category` 목록 동적 생성, 정렬은 `ko` 로케일 |
| 상태 | `eq-status`, `aria-label` 운전 상태 필터 | `운전`·`정지`·`정비`·`대기` 고정 옵션 |

필터는 **클라이언트 측**에서 목록을 줄인다 (응답 전체를 받은 뒤 적용). 추후 서버 사이드 필터·페이지네이션 도입 시 PRD·API를 개정한다.

### 목록 (테이블)

컬럼 순서: **태그** · **설비명** · **구분** · **호기** · **상태** · **위치**  
`location` 없음 시 표시: `—`

상태는 배지로 표시하며, 운전/정지/정비/대기별 시각 구분을 둔다.

### 상태·에러

- 로딩: 테이블 영역에 스켈레톤 행 표시, 필터 입력은 `disabled`
- 실패: 사용자에게 에러 메시지 표시, **다시 시도** 버튼으로 `GET /api/equipments` 재호출
- 필터 결과 0건: 본문에 **조건에 맞는 설비가 없습니다.** 표시

## 비기능

- 권한: 보호 라우트 `(protected)` 및 사이드바 메뉴 노출 정책과 동일 (기존 `equipment` 메뉴 권한).
- 접근성: 필터 콤보는 `label`/`aria-label`로 식별 가능하게 유지.
- 성능: 현재 건수(목업 71건) 기준 전역 필터만으로 충분; 500건 이상 시 가상 스크롤·서버 필터 검토.

## 수용 기준 (체크리스트)

1. `/equipment` 진입 시 `GET /api/equipments`를 호출하고, 성공 시 테이블에 행이 표시된다.
2. 검색어가 태그·설비명·위치·ID 중 하나에 포함되면 해당 행만 남는다.
3. 호기·구분·상태를 선택하면 해당 값과 일치하는 행만 남는다.
4. API 실패 시 에러 문구와 **다시 시도**가 보이고, 재시도 시 다시 요청한다.
5. 필터 조합 결과가 없으면 안내 문구가 표시된다.

## 테스트

- 순수 필터 함수: `src/features/equipment/lib/filterEquipments.test.ts` (Vitest)
- UI: `src/features/equipment/ui/EquipmentListView.test.tsx` — `equipmentsApi` 모킹, RTL로 로딩·목록·필터·에러·재시도 검증
