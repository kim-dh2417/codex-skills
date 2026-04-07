# PRD: 앱 사이드바 (네비게이션)

화면·메뉴 용어는 [제품 용어집](../product-glossary.md)을 따른다.

## 목표

보호 영역 레이아웃에서 역할·권한에 맞는 메뉴를 보여 주고, 사용자가 현재 작업 맥락과 일치하는 항목이 활성으로 표시되도록 한다. **활성 메뉴 상태는 Zustand로만 관리**하며, 본문에서의 `router.push` 등으로 URL만 바뀌어도 활성 표시가 덮어씌워지지 않는다.

## UX

- **메뉴 구조**: 섹션(그룹 라벨) + 항목(아이콘, 라벨, 링크). 접기 시 아이콘만 보이는 패턴(shadcn Sidebar).
- **헤더**: 로고(앱 홈 `/`) — 클릭 시 활성 메뉴를 대시보드(`dashboard`)로 맞춘다.
- **본문 메뉴**: `GET`으로 받은 `sections`를 권한으로 필터링해 표시. 항목 클릭 시 해당 메뉴 id로 활성 상태를 갱신하고 이동한다.
- **푸터**: 설정(`/settings`) — 읽기 권한이 있을 때만 표시; 클릭 시 활성을 `settings`로 맞춘다.
- **활성 표시**: `activeMenuItemId`와 항목 `id`가 같을 때만 하이라이트. URL과 자동 동기화하지 않는다(아래 “초기 하이드레이션” 예외).

## 데이터·기술

- **메뉴 소스**: BFF API 모듈(`navigationApi.getMenu`) → JSON `{ sections: SidebarMenuSection[] }`.
  - BFF(이 시스템) 응답은 `app/api/navigation/menu`에서 제공한다.
  - 이후 실제 백엔드로 옮길 때는 **API 모듈의 baseUrl/엔드포인트만 교체**해 UI/스토어 변경을 최소화한다.
- **상태 (`useSidebarStore`)**: `menuSections`, `activeMenuItemId`, 각 setter. 메뉴 항목 DTO는 `id`, `label`, `href`, `icon`(Lucide 이름 문자열).
- **권한**: 로그인 사용자에 대해 `hasPermission(item.id, "read")`로 항목 필터. 미로그인 시에는 API 그대로 표시(개발·스토리용).
- **초기 하이드레이션**: 메뉴가 처음 준비되고 `activeMenuItemId`가 비어 있을 때 **한 번만** `resolveActiveMenuItemIdFromPath`로 현재 URL과 가장 잘 맞는 메뉴 id를 설정한다(최장 prefix 일치, `/`는 `dashboard` 후보). 이후 경로 변경으로는 스토어를 다시 맞추지 않는다.

### BFF 응답(이 시스템 Stub 데이터)

`GET /api/navigation/menu`는 아래 `sections`를 그대로 반환한다.

```json
[
  {
    "id": "main",
    "label": "메인",
    "items": [
      { "id": "dashboard", "label": "대시보드", "href": "/dashboard", "icon": "LayoutDashboard" },
      { "id": "work_management", "label": "통합 작업 관리", "href": "/work-management", "icon": "ClipboardList" },
      { "id": "equipment", "label": "설비 관리", "href": "/equipment", "icon": "Factory" }
    ]
  },
  {
    "id": "workflow",
    "label": "작업 프로세스",
    "items": [
      { "id": "notice", "label": "통지관리", "href": "/workflow/notice", "icon": "Bell" },
      { "id": "maintenance_intake", "label": "정비접수", "href": "/workflow/maintenance-intake", "icon": "Inbox" },
      { "id": "work_permit", "label": "작업허가", "href": "/workflow/work-permit", "icon": "FileCheck" }
    ]
  },
  {
    "id": "planned",
    "label": "계획 정비",
    "items": [
      { "id": "planned_maintenance", "label": "계획 정비", "href": "/planned/planned-maintenance", "icon": "Calendar" }
    ]
  },
  {
    "id": "tools",
    "label": "정비 도구",
    "items": [
      { "id": "material", "label": "자재 관리", "href": "/material/material", "icon": "Material" },
      { "id": "simulation", "label": "시뮬레이션", "href": "/material/simulation", "icon": "PlayCircle" }
    ]
  }
]
```

## 비기능

- 사이드바는 클라이언트 컴포넌트(`"use client"`).
- 아이콘 매핑은 `getSidebarIcon` / `SIDEBAR_ICON_MAP`.

## 수용 기준

- 사이드바에서 메뉴·로고·설정 링크를 눌렀을 때만 `activeMenuItemId`가 해당 id로 바뀐다.
- 목록 행 클릭 등으로 같은 레이아웃 안에서 URL만 바뀌는 경우, 활성 메뉴는 이전 선택을 유지한다(통지 상세 등).
- 새로고침 또는 최초 진입 시, 메뉴 로드 직후 URL에 맞는 항목이 한 번 선택된 것처럼 보인다(하이드레이션).
- 읽기 권한 없는 메뉴 항목은 보이지 않는다.
