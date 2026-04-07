# PRD: 통지관리 화면

화면 라벨·문구는 [제품 용어집](../product-glossary.md)을 따른다.

## 목표

작업 프로세스의 통지를 **통지관리** 메뉴에서 조직·기간·유형 퀵 필터로 조회·관리한다 (목록은 BFF API 연동).

## 범위 (라우트)

- Path: `/workflow/notice` (용어 `notice.abbrEn` 유지)
- Path: `/workflow/notice/new` — 통지 등록(현재 스텁 UI)
- 메뉴 라벨: 용어집 **통지관리**

## 사용자·역할

| 역할 코드 (`RoleId`) | 약어  | 통지관리 접근 |
| -------------------- | ----- | ------------- |
| `ap`                 | AP    | 예            |
| `cp`                 | CP    | 예            |
| `admin`     | Admin | 예 (전 메뉴)  |
| 기타        | —     | 메뉴·경로 제외 |

역할 마스터는 **공통코드 API 일괄 조회**를 기준으로 관리하며, 프론트는 BFF를 통해 권한/메뉴를 조회한다.

## 화면 상태: `filter`

통지관리 페이지의 필터는 **`filter` 객체**로 묶는다.

| 필드                      | 설명 |
| ------------------------- | ---- |
| `filter.allowedOrganizationIds` | 요청·표시 조직 범위 (세션 `permittedOrganizationIds`와 교집합 검증) |
| `filter.yearMonth`        | `YYYY-MM`, 기본값 당월 |
| `filter.quickFilter`      | 퀵 필터 id → on 여부 (**최초 진입 시 모두 on**) |

세션(로그인): AP/CP는 `permittedOrganizationIds` (비어 있지 않음). 관리자는 조직 상한 없음(`null`/미설정).

## 필터 UI (shadcn `@/components/ui`)

- **통지 목록** 카드 헤더 툴바([Tasks 예제](https://ui.shadcn.com/examples/tasks)와 유사): 큰 화면에서 한 행으로 **좌측** 검색(`Input`)·유형 퀵 필터(`QuickFilterToggles`), **우측** 상세 필터(`Button` → `Dialog`)·통지 등록(`Link` + `buttonVariants`).
- **상세 필터** (`Dialog`): 허용 조직(`Checkbox` + `Label`)·조회 연월(`Input` `type="month"`). 적용 시에만 `filter` 반영.
- 적용된 조직·연월 요약은 통지 목록 카드에서 **상세 필터 버튼 줄 아래** 구분선 다음 행에 **오른쪽 정렬**, 작고 흐린 보조 텍스트(`text-muted-foreground`)로 표시.
- 프로젝트 공통 규칙: `.cursor/rules/ui-shadcn.mdc` 참고

## 목록 행·상태 코드

통지 **유형**(`noticeType`)에 따라 표 **상태** 컬럼은 코드 문자열(`statusCode`)을 유형별 배지 스타일로 표시한다. 데이터 소스는 `GET /api/workflow/notices`.

| 유형 (`noticeType`)   | 허용 코드        |
| --------------------- | ---------------- |
| 통지요청              | A1 ~ A4          |
| 정비접수              | B1 ~ B4, B9      |
| 작업허가              | D1 ~ D4          |
| 작업수행              | E1 ~ E6          |

## 퀵 필터 (통지관리 전용 라벨)

- 통지요청 (`notice_request`)
- 정비접수 (`maintenance_intake`)
- 작업허가 (`work_permit`)
- 작업수행 (`work_execution`)

토글 UI는 **`src/components/ui` 공통 컴포넌트** (`QuickFilterToggles`, shadcn `Toggle`). on 시 Primary 스타일, off 시 `outline`. 검색 입력과 **한 줄**로 두고, 유형별 건수는 목록 API의 `noticeTypeCounts`(연·월·조직·검색 반영, 유형 퀵 필터 제외)를 토글 내 배지로 표시.

## 비기능

- 권한: `canAccessRoute` / 사이드바 메뉴로 `/workflow/notice` 제한.
- 조직: 선택·쿼리 값이 허용 목록 밖이면 목록 미노출 또는 안내 (클라이언트 가드).
