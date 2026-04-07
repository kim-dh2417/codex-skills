# PRD: 작업허가 메뉴·접근

화면·메뉴 용어는 [제품 용어집](../product-glossary.md)을 따른다.

## 목표

정비접수 흐름과 연계된 **작업허가** 화면(`/workflow/work-permit`)을 사이드바에서 제공하고, 역할별로 메뉴·직접 URL 접근을 제한한다.

## 역할·접근

**작업허가 메뉴 및 `/workflow/work-permit` 경로**: `cp`, `admin`, `ncp`, `sap`, `pfwo`만.

- `pfwo`(작업허가 오피서, PFW Officer)는 작업허가·정비접수 중심 최소 메뉴를 갖는다. (`ROLE_MENU_PERMISSIONS_STUB`의 `menuItemIds`·`landingPath`; 경로 허용은 `menus.getMenuHref`와 조합)

**정비접수**(`/workflow/maintenance-intake`)는 동일 5역할만 접근한다. 이후 프로세스 관점에서는 정비접수 이후 단계를 **작업허가·작업수행** 중심으로 다룬다(통지 유형·필터는 `maintenance_intake` / `work_permit` / `work_execution`).

## 용어·역할 정의

- 역할: `ROLES` — `src/shared/auth/roles.ts`
- 메뉴 마스터: `MENUS` — `src/shared/auth/menus.ts` (`work_permit`, `work_execution` 등 `pathSegment`에 `workflow/...` 포함)

## 범위 (라우트)

- Path: `/workflow/work-permit` (`work_permit` 용어의 `abbrEn`과 일치)
- 구현: `app/(protected)/workflow/work-permit/page.tsx` → `WorkPermitPage` → `NoticeWorkflowListPage` (정비접수와 동일 목록·API). 유형 퀵 필터는 **작업허가·작업수행**만 (`WORK_PERMIT_PAGE_QUICK_FILTER_OPTIONS`).
- 목록: **접수번호 필수** — API `requireMaintenanceId=1`로 접수번호 없는 행 제외. **통지번호·접수번호** 열을 모두 표시한다.

## 비기능

- `canAccessRoute` / 역할별 메뉴 필터로 접근 제어.
