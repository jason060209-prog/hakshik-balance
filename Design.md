# DESIGN.md - 학식 밸런스 AI (Hakshik Balance AI)

## 1. 개요 및 디자인 철학 (Design Overview & Philosophy)

**학식 밸런스 AI**는 주머니 사정이 빠듯하고 불균형한 식단을 반복하기 쉬운 대학생들을 위해, **'탄·단·지 영양 밸런스'**와 **'일일 식비 예산 관리'**를 단 두 번의 터치로 해결해주는 초간편 모바일 웹앱 서비스입니다.

### 핵심 디자인 원칙 (Core Design Principles)
1. **Fresh & Vitality (활력과 신선함)**: 캠퍼스의 싱그러움과 건강한 식문화를 상징하는 에메랄드/민트 그린(`Emerald #10b981`)을 기본조로 채택하여 긍정적이고 경쾌한 인상을 줍니다.
2. **Speed & Zero-Friction (초저마찰 UX)**: 로그인 없는 즉시 진입(5초 컷), 큰 터치 영역의 카드 칩 선택 방식으로 바쁜 점심시간 이동 중에도 한 손으로 쾌속 조작이 가능합니다.
3. **Data Clarity (영양·예산의 직관적 시각화)**: 복잡한 칼로리/영양소 계산을 단일 숫자 나열이 아닌 삼색 프로그레스 바(탄:파랑, 단:분홍, 지:노랑) 및 잔여 예산 계산 카드로 즉시 인지시킵니다.
4. **Friendly AI Companion (친근한 코칭 톤앤매너)**: 위압적인 식단 관리자가 아닌, 따뜻하고 친근한 봇 어조("설재웅님의 목표에 맞춘 최적의 학식!", "가벼운 산책으로 활력을 유지하세요!")를 일관되게 유지합니다.

---

## 2. 디자인 토큰 및 스타일 가이드 (Design Tokens & Style Guide)

### 2.1 컬러 시스템 (Color Palette)

#### Primary Brand Colors
- **Primary Main**: `#10b981` (Fresh Emerald / 활력 및 건강 밸런스 주색)
- **Primary Dark (CTA / Active State)**: `#065f46` / `#047857` (버튼 텍스트 및 가독성 확보용 딥 에메랄드)
- **Primary Light / Container**: `#ecfdf5` / `#d1fae5` (선택된 카드 배경, 성공 뱃지 배경)

#### Secondary & Accent Colors (Nutritional Semantics)
- **탄수화물 (Carbs)**: `#3b82f6` (Blue-500) | 배경: `#eff6ff` | 보더: `#bfdbfe`
- **단백질 (Protein)**: `#f43f5e` (Rose-500) | 배경: `#fff1f2` | 보더: `#fecdd3` (목표 달성 트로피 및 1등 강조)
- **지방 (Fat)**: `#f59e0b` (Amber-500) | 배경: `#fef3c7` | 보더: `#fde68a`
- **예산 절약 / 보너스 (Savings)**: `#059669` (Green-600) | 배경: `#ecfdf5` | 보더: `#a7f3d0`

#### Neutral & Surface Colors
- **Background (Canvas)**: `#f8f9ff` (맑고 시원한 오프화이트)
- **Surface / Card Background**: `#ffffff` (순백색 카드)
- **Surface Variant / Input**: `#f1f5f9` (Slate-100)
- **Surface High**: `#e2e8f0` (Slate-200 / 구분선 및 비활성 보더)
- **Border Default**: `#e2e8f0` (Slate-200, 1px solid)
- **Border Active**: `#10b981` (Emerald-500, 2px solid)
- **Text Primary**: `#0f172a` (Slate-900 / 본문 및 헤드라인)
- **Text Secondary**: `#475569` (Slate-600 / 서브 텍스트 및 레이블)
- **Text Muted / Caption**: `#94a3b8` (Slate-400 / 캡션 및 플레이스홀더)

---

### 2.2 타이포그래피 (Typography)

- **Primary Font Family**: `Plus Jakarta Sans`, `-apple-system`, `BlinkMacSystemFont`, `Pretendard`, sans-serif
- **계층 구조 (Scale)**:
  - **Display / Hero Title**: `22px ~ 24px` | Bold (`700`) | Line-height `1.3`
  - **Section Title / Screen Header**: `18px ~ 20px` | Bold (`700`) | Line-height `1.35`
  - **Card Title / Menu Name**: `16px ~ 17px` | SemiBold/Bold (`600~700`) | Line-height `1.4`
  - **Body / Main Text**: `14px ~ 15px` | Medium/Regular (`400~500`) | Line-height `1.5`
  - **Caption / Tag / Status**: `11px ~ 12px` | SemiBold/Medium (`500~600`) | Line-height `1.4`

---

## 3. 핵심 컴포넌트 상세 규격 (Component Specifications)

### 3.1 하단 고정 CTA 버튼 (Primary Sticky CTA Button)
- **용도**: 메인 화면 추천받기, 리포트 화면 식단 확정하기 등 주요 액션
- **치수 & 패딩**:
  - `Width`: `100%` (부모 컨테이너 너비 충족, `max-w-md`)
  - `Height / Min-Height`: `54px` (터치 안전 영역 48px 이상 준수)
  - `Padding`: `py-4 px-6` (상하 16px, 좌우 24px)
  - `Border Radius`: `16px` (`rounded-2xl`)
- **스타일 & 토큰**:
  - `Background`: Primary Dark (`#047857` ~ `#065f46`) 그라디언트 또는 솔리드
  - `Typography`: `16px` | Bold (`700`) | Color `#ffffff`
  - `Box Shadow`: `0 10px 25px -5px rgba(4, 120, 87, 0.3)`
  - `Icon Gap`: 텍스트와 우측/좌측 아이콘 간격 `8px`
- **인터랙션 상태 (States)**:
  - **Hover / Active**: `transform: scale(0.98)`, `background-color: #064e3b`
  - **Disabled**: Background `#e2e8f0`, Text `#94a3b8`, Cursor `not-allowed`, No Shadow

---

### 3.2 2×2 그리드 예산 선택 칩 카드 (Budget Selector Grid Card)
- **용도**: 메인 화면에서 4가지 예산 옵션 중 택1 선택
- **치수 & 패딩**:
  - `Grid`: 2열 2행 (`grid-cols-2 gap-3`)
  - `Min-Height`: `88px`
  - `Padding`: `p-4` (16px 일괄)
  - `Border Radius`: `16px` (`rounded-2xl`)
- **기본 상태 (Default / Unselected)**:
  - `Background`: `#f8fafc` (Slate-50) 또는 `#eff6ff` (Light Slate Tint)
  - `Border`: `1px solid #e2e8f0`
  - `Sub-label (알뜰 가벼운 한 끼 등)`: `12px` | Regular (`400`) | `#64748b`
  - `Price Text (5,000원 이하 등)`: `17px` | Bold (`700`) | `#0f172a`
- **선택된 상태 (Selected / Active)**:
  - `Background`: `#f0fdf4` (Emerald-50/Mint Tint)
  - `Border`: `2px solid #10b981` (Primary Emerald)
  - `Badge / Checkmark`: 우측 상단 18px 체크 아이콘 인디케이터 (`#10b981`)
  - `Shadow`: `0 4px 12px rgba(16, 185, 129, 0.12)`

---

### 3.3 영양 목표 선택 리스트 카드 (Nutritional Goal Selection Card)
- **용도**: '단백질 충전', '가성비 최고', '탄단지 황금밸런스' 중 택1
- **치수 & 패딩**:
  - `Width`: `100%`, 수직 배치 `gap-3` (12px)
  - `Padding`: `p-4` (상하좌우 16px)
  - `Border Radius`: `20px` (`rounded-2xl`)
  - `Icon Box`: 좌측 `44px × 44px` 둥근 사각 컨테이너 (`rounded-xl`, 배경 `#ffffff` 또는 `#f1f5f9`)
- **선택 상태 스타일 규칙**:
  - **Default**: Border `1px solid #f1f5f9`, Background `#ffffff`, 우측 상태 뱃지 `선택하기` (`bg-slate-100`, text `#64748b`)
  - **Active**: Border `2px solid #059669`, Background `#f0fdf4`, 우측 상태 뱃지 `선택됨` (`bg-emerald-800`, text `#ffffff`)
- **내부 타이포그래피**:
  - `Title`: `16px` | Bold (`700`) | `#0f172a`
  - `Description`: `13px` | Regular (`400`) | `#475569` | Line-height `1.4`
  - `Tags / Badges Row`: 카드 하단 간격 `8px`, 미니 필 뱃지 (`px-2.5 py-0.5`, `11px`, `font-semibold`)

---

### 3.4 맞춤 메뉴 추천 카드 (Recommendation Menu Card)
- **용도**: 결과 화면에서 3대 추천 메뉴의 정보(장소, 가격, 칼로리, 탄단지, 절약액) 비교
- **치수 & 패딩**:
  - `Width`: `100%`, 카드 간 수직 간격 `16px` (`gap-4`)
  - `Padding`: `p-5` (20px 일괄)
  - `Border Radius`: `24px` (`rounded-3xl`)
  - `Background`: `#ffffff`
  - `Border`: `1px solid #f1f5f9` (BEST 추천 1위 카드는 `1px solid #a7f3d0` 미세 강조)
  - `Shadow`: `0 4px 20px -2px rgba(0, 0, 0, 0.05)`
- **헤더 영역 구성 (Header Section)**:
  - `식당 위치 칩`: Height `26px`, `px-3 py-1`, `rounded-full`, Text `12px` SemiBold (`#047857`), Background `#ecfdf5`
  - `가격 정보`: `20px` | Bold (`800`) | `#0f172a` (예: `6,000원`)
  - `절약 뱃지`: `px-2 py-0.5`, `rounded-md`, Text `11px` Bold (`#059669`), Background `#ecfdf5` (예: `+1,000원 절약!`)
- **바디 & 영양 영역 (Nutrition Section)**:
  - `메뉴명`: `18px` | Bold (`700`) | `#0f172a` | Margin-bottom `6px`
  - `AI 한줄 요약`: `13px` | Medium (`500`) | `#475569`
  - `영양 칩 행 (Nutrition Chips Row)`:
    - 전체 배경: `#f8fafc` 캡슐 컨테이너 (`p-2.5`, `rounded-2xl`)
    - 칼로리/탄·단·지 성분별 칩: `px-2 py-1`, `rounded-lg`, `11px~12px`, 폰트 `SemiBold`
- **카드 푸터 (Card Footer)**:
  - 대기시간/분위기 캡션: `12px` Regular (`#64748b`)
  - `영양 리포트 보기 >` 링크: `13px` Bold (`#047857`), 마우스 오버 시 `underline`

---

### 3.5 삼색 분할 영양 프로그레스 바 (Tri-Color Macro Progress Bar)
- **용도**: 한 끼 식단의 탄수화물, 단백질, 지방 비율을 단일 바에 3색으로 연속 표현
- **치수 규격**:
  - `Width`: `100%`
  - `Height`: `10px` (카드 내부) / `14px` (리포트 화면 메인)
  - `Border Radius`: `9999px` (`rounded-full`, 완전 둥근 알약형)
  - `Overflow`: `hidden`
- **색상 분할 및 그라데이션**:
  - `탄수화물 (Carbs Segment)`: Background `#3b82f6` (Blue-500)
  - `단백질 (Protein Segment)`: Background `#f43f5e` (Rose-500)
  - `지방 (Fat Segment)`: Background `#f59e0b` (Amber-500)
  - `분할선`: 각 세그먼트 간 `border-r: 1.5px solid #ffffff`
- **하단 범례 레이블 (Legend Row)**:
  - 간격: 프로그레스 바 상단과 `gap-2` (8px)
  - 도트 인디케이터: 직경 `8px × 8px` 원형 도트 (`rounded-full`)
  - 레이블: `12px` Medium (`#334155`), 예: `● 탄 49%   ● 단 31%   ● 지 20%`

---

### 3.6 링 차트 칼로리 게이지 (Calorie Circular Ring Gauge)
- **용도**: 리포트 화면 상단 칼로리 권장량 달성률(25%) 시각화
- **치수 & SVG 파라미터**:
  - `Container Size`: `96px × 96px`
  - `Stroke Width`: `8px` (두께)
  - `Background Ring (Track)`: `#f1f5f9` (Slate-100)
  - `Active Ring (Progress)`: `#3b82f6` ~ `#f43f5e` 그라디언트 또는 `#f59e0b`
  - `Stroke Linecap`: `round`
- **중앙 텍스트 (Center Typography)**:
  - 숫자: `20px` | Bold (`800`) | `#0f172a` (예: `610`)
  - 단위: `11px` | Medium (`500`) | `#64748b` (예: `kcal`)

---

### 3.7 성분별 상세 영양 카드 (Macro Breakdown Item Card)
- **용도**: 탄수화물, 단백질, 지방 각각의 절대량(g)과 원재료, 평가 뱃지 표기
- **치수 & 패딩**:
  - `Height`: `68px`
  - `Padding`: `px-4 py-3`
  - `Border Radius`: `16px` (`rounded-2xl`)
  - `수직 배치 간격`: `gap-2.5` (10px)
- **상세 스타일**:
  - `탄수화물 카드`: Background `#f0f7ff`, Border `1px solid #dbeafe`
  - `단백질 카드`: Background `#fff1f2`, Border `1px solid #ffe4e6` (목표 초과 시 테두리 강조)
  - `지방 카드`: Background `#fffbeb`, Border `1px solid #fef3c7`
- **내부 요소 배치**:
  - 좌측: 색상 심볼 원형 도트 (10px) + 명칭(`14px Bold`) + 재료 설명(`12px Regular Slate-500`)
  - 우측: 중량 수치(`16px Bold`) + 비율(`12px Slate-500`) + 상태 뱃지(`적정 / 우수! 🏆 / 양호`)

---

### 3.8 일일 식비 예산 계산 카드 (Daily Budget Calculator Card)
- **용도**: 총 예산에서 오늘 점심 비용 차감 후 잔여 식비를 강조하여 심리적 안도감 제공
- **치수 & 패딩**:
  - `Padding`: `p-5` (20px)
  - `Border Radius`: `24px` (`rounded-3xl`)
  - `Background`: `#ffffff`
  - `Border`: `1px solid #e2e8f0`
- **내부 연산 블록 구성**:
  - `1행 (오늘 총 식비)`: Text `14px` (`#475569`) | Value `20,000원` (`15px SemiBold #0f172a`)
  - `2행 (이번 점심 식비)`: Text `14px` Red Tint (`#e11d48`) | Value `-6,000원` (`15px Bold #e11d48`)
  - `구분선 (Divider)`: `border-t: 1px dashed #cbd5e1`, Margin `my-3`
  - `3행 강조 컨테이너 (남은 일일 잔여 예산)`:
    - Background: `#ecfdf5` (Emerald Light Container)
    - Border: `1px solid #a7f3d0`
    - Padding: `p-4`, `rounded-2xl`
    - 잔액 수치: `22px` | Extrabold (`800`) | `#047857` (예: `14,000원`)
    - 보존율 뱃지: `12px` SemiBold (`#059669`), `초기 예산의 70% 잔여`

---

### 3.9 네비게이션 & 탭바 규격 (App Shell & Navigation Specs)
- **Top App Bar (상단 헤더)**:
  - `Height`: `60px` 고정
  - `Padding`: `px-4 py-3`
  - `Logo / Brand Mark`: 직경 `28px × 28px` 원형 심볼 + 텍스트 `16px Bold` (`#0f172a`)
  - `캠퍼스 뱃지`: `px-2 py-0.5`, `rounded-full`, `11px SemiBold`, `#047857`, Background `#ecfdf5`
  - `Action Icons`: 종(알림), 프로필(아바타) 아이콘 `24px × 24px`, Slate-700
- **Bottom Tab Bar (하단 탭바)**:
  - `Height`: `64px` 고정 (Safe Area 하단 여백 별도)
  - `Border Top`: `1px solid #f1f5f9`
  - `Background`: `#ffffff` (약한 블러 처리 `backdrop-blur-md`)
  - `Tab Items`: 4개 균등 분할 (`메뉴 추천`, `오늘의 밸런스`, `학식당 주간메뉴`, `마이식단`)
  - `Icon Size`: `22px × 22px`
  - `Active State`: Icon & Label `#047857`, 폰트 `font-bold`
  - `Inactive State`: Icon & Label `#94a3b8`, 폰트 `font-medium`

---

## 4. 화면별 UI/UX 명세 (Screen Specifications)

### 4.1 메인 조건 입력 화면 (`SCREEN_9`)
- **역할**: 진입 즉시 5초 안에 예산과 오늘 원하는 영양 성향을 고르고 결과를 도출하는 허브
- **주요 컴포넌트**:
  1. **개인화 환영 & 식당 현황 바**:
     - 사용자 환영 문구 ("안녕하세요, 설재웅님! 오늘 점심 뭐 드실래요? 🥗")
     - 캠퍼스 실시간 영업 뱃지 (학생식당 1식당 영업중 · 대기 5분 / 교직원 식당 영업중 · 쾌적)
  2. **한 끼 희망 예산 선택 그리드**:
     - 상단에 잔여 식비(14,000원) 카드 표시
     - 4분할 옵션: `5,000원 이하`, `7,000원(학생 추천, 기본 선택됨)`, `10,000원 이상`, `직접 입력`
  3. **오늘의 영양 목표 카드 (택 1 필수)**:
     - `단백질 충전 💪 (30g+ 헬창 맞춤)` - 선택 시 테두리 강조 및 `선택됨` 뱃지
     - `가성비 최고 💰 (최저 4,500원~ 지갑 수호)`
     - `탄단지 황금밸런스 ⚖️ (5:2:3 영양사 추천)`
  4. **고정 하단 CTA 버튼**:
     - `[ 학식 밸런스 추천받기 🚀 ]` (풀 위드 볼드 버튼 + "회원가입 없이 즉시 추천" 안심 문구)

---

### 4.2 맞춤 메뉴 추천 결과 화면 (`SCREEN_5`)
- **역할**: 입력 조건에 부합하는 가성비 & 고단백 메뉴 3종 비교 및 선택
- **주요 컴포넌트**:
  1. **조건 요약 헤더 칩**:
     - `설정 조건: 예산 7,000원 이내 · 단백질 충전` + `[조건 변경]` 버튼
  2. **AI 분석 멘트 배너**:
     - 로봇 아이콘과 함께 "재웅님의 목표에 맞춘 최적의 학식 3곳!"
  3. **메뉴 추천 카드 3종 (수직 피드)**:
     - **Card 1 (BEST 1위)**: 학생식당 1F 한식코너 - *매콤 직화 제육볶음정식 & 연두부* (6,000원, 1,000원 절약, 610 kcal, 단백질 38g)
     - **Card 2 (가성비 밸런스)**: 생활관 식당(기숙사) - *수제 닭가슴살 치킨마요덮밥* (5,500원, 식이섬유+)
     - **Card 3 (특식/국물)**: 교직원 식당 - *뚝배기 소불고기 & 달걀말이 반찬* (7,000원, 동물성 단백질)
     - 각 카드 하단에 삼색 영양 바 및 `영양 리포트 보기 >` 인터랙션 링크 배치
  4. **새로고침 CTA**:
     - `[ 🔄 다른 메뉴 보기 (새로고침) ]` 버튼

---

### 4.3 오늘의 밸런스 리포트 화면 (`SCREEN_3` / `SCREEN_7`)
- **역할**: 메뉴 확정 전 영양 비율 세부 점검 및 오늘 하루 잔여 식비 정밀 시뮬레이션
- **주요 컴포넌트**:
  1. **메인 메뉴 프리뷰 카드**:
     - 실제 학식 트레이 고화질 이미지
     - 위치 뱃지, 가격(6,000원), 절약 금액(+1,000원 절약!)
  2. **탄·단·지 영양 밸런스 카드 (식약처 권장 기준)**:
     - 610 kcal 링 차트 게이지
     - 영양 점수 뱃지 (`균형 점수 94점`)
     - 삼색 프로그레스 바: 탄수화물 49% (적정), 단백질 31% (우수! 🏆), 지방 20% (양호)
     - 각 성분별 그램수 및 재료 디테일 (백미밥 & 채소, 국내산 돼지전지 & 두부 등)
  3. **오늘의 식비 예산 계산 카드**:
     - 오늘 총 예산: `20,000원`
     - 이번 점심 식비: `-6,000원`
     - **남은 일일 잔여 예산: `14,000원`** (초기 예산의 70% 보존, "저녁도 넉넉하게 챙길 수 있어요!")
  4. **AI 영양 코칭 & 확정 CTA**:
     - "식후 캠퍼스 15분 가벼운 산책으로 활력을 유지하세요! 🚶🍃"
     - `[ ✓ 이 메뉴로 식단 확정하기 ]` (다크 그린 풀 와이드 버튼)

---

## 5. UI 상태 및 인터랙션 가이드 (Interaction Guidelines)

- **터치 영역 (Touch Target Accessibility)**:
  - 모든 클릭 가능 요소는 모바일 권장 최소 `44px × 44px` 이상 확보 (버튼 `54px`, 카드 최소 `68px~88px`)
- **선택 피드백 (Selection Feedback)**:
  - 예산 및 영양 목표 선택 시 `2px solid #10b981` 테두리와 민트색 배경 tint(`bg-emerald-50`), `scale(0.98)`의 즉각적인 탭 피드백 제공
- **데이터 로딩 없는 빠른 즉시성**:
  - 모바일 웹앱 특성을 고려해 부드러운 트랜지션(`transition: all 0.2s cubic-bezier(0.4, 0, 0.2, 1)`) 적용
- **정보 위계 (Hierarchy Focus)**:
  - 학생들에게 가장 중요한 **[가격(예산 절약액)]**과 **[단백질 함유량(g)]**을 최상위 폰트 웨이트(700~800)와 컬러 뱃지로 우선 배치

