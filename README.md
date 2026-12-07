# TMS — Task Management System (Prototype)

> **"팀의 모든 업무를 한눈에. 복잡함 없이, 빠짐없이."**

팀 단위 업무를 **칸반 보드 · 테이블 · 타임라인(간트) · 대시보드** 네 가지 뷰로 관리하는 업무관리 시스템 프로토타입입니다.
React 19 + TypeScript + Tailwind CSS 기반으로, 실제 백엔드 연동 전 UI/UX와 업무 흐름을 검증하기 위해 만들었습니다.

![대시보드](docs/01-dashboard-hd.jpg)

---

## 화면

같은 업무 데이터를 목적에 맞게 네 가지 방식으로 보여줍니다.

### 대시보드: 팀 전체 현황을 한눈에
전체·완료·진행중·기한 초과·마감 임박·긴급 태스크 수와 상태별, 팀원별, 우선순위별 분포를 보여줍니다.

### 칸반 보드: 지금 무엇이 어디에 있는지
상태별 컬럼에 카드를 놓고, 카드를 끌어 옮기면 상태가 바로 바뀝니다. 카드마다 우선순위, 태그, 서브태스크 진행률, 마감일이 보입니다.

![칸반 보드](docs/02-kanban-hd.jpg)

### 테이블: 많은 업무를 빠르게 훑고 정렬
상태, 우선순위, 담당자, 마감일, 진행률을 한 줄에 모아 보고 컬럼을 눌러 정렬합니다.

![테이블](docs/03-table-hd.jpg)

### 타임라인: 일정과 선후 관계
날짜 축 위에 업무 기간을 막대로 그리고, 진행률을 함께 표시합니다.

![타임라인](docs/04-timeline-hd.jpg)

### 업무 상세: 한 업무의 모든 기록
카드를 누르면 오른쪽에서 상세 패널이 열립니다. 담당자와 기간, 진행률, 서브태스크, 댓글, 변경 이력을 한곳에서 확인합니다.

![업무 상세](docs/05-task-drawer-hd.jpg)

> 화면의 업무와 사람 이름은 모두 샘플 데이터입니다.

---

## 주요 기능

### 4가지 뷰
| 뷰 | 설명 |
|---|---|
| **대시보드** | 전체·진행중·완료·긴급(HIGHEST)·마감 임박(3일 이내)·기한 초과 태스크 KPI 위젯과 상태·우선순위·담당자별 현황 |
| **칸반 보드** | 상태별 컬럼(대기 → 진행중 → 검토 → 완료 / 보류)에 카드 배치, **드래그 앤 드롭**으로 상태 변경 |
| **테이블** | 스프레드시트형 고밀도 목록, 컬럼 클릭 정렬, 상태·우선순위 뱃지 |
| **타임라인** | 날짜 축 기반 **간트 차트**, 오늘 기준선 표시, 선후행(의존 관계) 연결 |

### 업무 상세 (우측 드로어)
- 태스크 클릭 시 오른쪽에서 슬라이드인되는 상세 패널
- 상태·우선순위·진행률·기간·담당자 편집
- **서브태스크** 추가/체크 → 진행률 자동 반영
- **댓글**: 일반 댓글 / 블로커 / 질문 / 메모 유형 구분
- **액티비티 로그**: 상태 변경 등 이력 자동 기록 (변경 전 → 후)

### 필터 & 정렬
- 내 업무만 보기, 상태·우선순위·담당자 다중 필터, 키워드 검색
- 마감일 / 우선순위 / 생성일 / 제목 기준 오름·내림차순 정렬
- 새 태스크 추가 다이얼로그

<img src="docs/06-filter-hd.jpg" alt="상태 필터" width="480">

---

## 디자인 방향 — *Structured Clarity*

Swiss International Style + 모던 SaaS 생산성 도구의 결합을 목표로 했습니다. (상세 기획: [`ideas.md`](./ideas.md))

- **정보 밀도 우선**: 한 화면에서 최대한 많은 업무를 가독성 있게
- **계층적 명확성**: 우선순위·상태·마감일이 색과 아이콘만으로 즉시 인식
- **마찰 없는 인터랙션**: 드래그, 필터, 상태 변경에 즉각 반응(낙관적 업데이트)

| 요소 | 값 |
|---|---|
| 주색 (Primary) | 인디고 `#4F46E5` |
| 강조 | 앰버 `#F59E0B` (긴급/중요) |
| 배경 | 쿨 그레이 `#F8F9FB` |
| 상태 색 | 회색(대기) · 파랑(진행중) · 노랑(검토) · 초록(완료) · 빨강(보류) |
| 폰트 | Inter (본문·제목), JetBrains Mono (ID·날짜) |
| 레이아웃 | 좌측 사이드바 240px + 상단 필터바 56px + 우측 드로어 480px |

---

## 데이터 모델

```ts
type TaskStatus   = "TODO" | "IN_PROGRESS" | "REVIEW" | "DONE" | "HOLD";
type TaskPriority = "HIGHEST" | "HIGH" | "MEDIUM" | "LOW";

interface Task {
  id: string;
  title: string;
  description: string;
  status: TaskStatus;
  priority: TaskPriority;
  progress: number;               // 0–100
  startDate: string;
  dueDate: string;
  assigneeId: string;
  creatorId: string;
  subTasks: SubTask[];
  comments: Comment[];            // COMMENT | BLOCKER | QUESTION | NOTE
  activityLog: ActivityLog[];
  dependencies: TaskDependency[]; // 선행 → 후행
  tags: string[];
}
```

전체 타입은 [`client/src/lib/types.ts`](./client/src/lib/types.ts)에 있습니다.

---

## 프로젝트 구조

```
tms-prototype/
├── client/
│   ├── index.html
│   └── src/
│       ├── pages/Home.tsx           # 레이아웃: 사이드바 + 필터바 + 뷰 + 드로어
│       ├── components/
│       │   ├── DashboardView.tsx    # KPI · 차트
│       │   ├── KanbanBoard.tsx      # 드래그 앤 드롭 보드
│       │   ├── TableView.tsx        # 정렬 가능한 표
│       │   ├── TimelineView.tsx     # 간트 차트
│       │   ├── TaskDrawer.tsx       # 상세 · 서브태스크 · 댓글 · 로그
│       │   ├── FilterBar.tsx / Sidebar.tsx / AddTaskDialog.tsx
│       │   └── ui/                  # shadcn/ui 컴포넌트
│       ├── contexts/TaskContext.tsx # 전역 상태 (태스크 · 필터 · 뷰)
│       └── lib/
│           ├── types.ts             # 도메인 타입
│           └── mockData.ts          # 샘플 사용자 · 태스크
├── server/index.ts                  # Express 정적 서버 (프로덕션)
├── shared/
├── ideas.md                         # 디자인 기획서
└── vite.config.ts
```

---

## 실행 방법

> 패키지 매니저: **pnpm** · Node.js 18+ 권장

```bash
pnpm install

pnpm dev       # 개발 서버 (Vite)
pnpm check     # 타입 체크
pnpm build     # 클라이언트 + 서버 번들 → dist/
pnpm start     # 프로덕션 서버 실행 (기본 포트 3000, PORT 환경변수로 변경)
```

---

## 기술 스택

- **Frontend**: React 19, TypeScript, Vite, Tailwind CSS
- **UI**: shadcn/ui (Radix UI), lucide-react, framer-motion, Recharts
- **Routing / Form**: wouter, react-hook-form, zod
- **Server**: Express (정적 파일 서빙 및 SPA 라우팅)
