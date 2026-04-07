# PRD: 정비접수 화면

화면·메뉴 용어는 [제품 용어집](../product-glossary.md)을 따른다.

## 목표

통지관리와 동일한 목록·필터 UX로 **정비접수** 유형(`maintenance_intake`) 통지만 조회한다. 목록 API는 통지관리와 동일 엔드포인트를 사용한다.

## 사용자·역할

정비접수 경로(`/workflow/maintenance-intake`)·메뉴 접근: **`cp`, `admin`, `sap`, `ncp`, `pfwo`만** (작업허가 메뉴와 동일). 이후 단계는 작업허가·작업수행 중심으로 정의한다.

역할 정의·약어는 `src/shared/auth/roles.ts`의 `ROLES`를 따른다.

## 화면

- 통지관리와 유사: 조직·연월 상세 필터, 검색, 페이지네이션, 유형 퀵 필터는 **통지요청 제외**(정비접수·작업허가·작업수행).
- 목록 컬럼: **통지번호**(`noticeId`), **접수번호**(`maintenanceId`), 제목, KKS, 호기, 구역, 상태, 등록·수정 감사 열 등(통지관리·작업허가와 동일 테이블 스키마).
- **CP·NCP** 역할: `정비접수 등록` → `/workflow/maintenance-intake/new`(스텁).

## 범위 (라우트)

- Path: `/workflow/maintenance-intake` (`maintenance_intake` 용어의 `abbrEn`과 일치)
- 메뉴: 작업 프로세스 섹션에서 통지관리 다음.

## 비기능

- `canAccessRoute` / 사이드바로 접근 제어.
