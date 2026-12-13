# 배종규 (Jongkyu Bae) Portfolio

코디세이(Codyssey) AI 올인원 과정에서 학습한 내용을 바탕으로, <br>
외부 프레임워크 없이 <strong>순수 HTML, CSS, JavaScript(Vanilla JS)</strong>만으로 처음부터 설계하고 구현한 반응형 웹 포트폴리오입니다.  
"사용자 이벤트 → 상태 변경 → 화면 업데이트"의 기본 동작 원리를 직접 코드로 구현하고, <br>
배포 및 트러블슈팅 전 과정을 기록하는 데 집중했습니다.<br><br><br>


## 바로가기

| 항목 | 주소 |
|:---:|:---:|
| 배포 사이트 | https://jongkyubae92.github.io/portfolio/ |
| GitHub 저장소 | https://github.com/jongkyubae92/portfolio | 


<br><br><br>

## ※ 미션 요구사항 체크리스트

### (1) 필수 구현 항목

| 요구사항 | &nbsp;&nbsp;상태&nbsp;&nbsp; | 구현 위치 및 설명 | 
|:---:|:---:|---|
| Hero, It's ME, Skills, Projects, Contact, Footer 구성 | 완료 | `index.html` |
| 시맨틱 HTML 태그 활용 | 완료 | `header`, `nav`, `main`, `section`, `article`, `footer` |
| CSS 변수 및 다크 모드 테마(`[data-theme="dark"]`) | 완료 | `css/style.css` (`:root` 및 테마 변수 재정의) |
| Flexbox 기반 내비게이션 바 | 완료 | `css/style.css` (`.nav`) |
| CSS Grid 반응형 카드 레이아웃 | 완료 | `css/style.css` (`repeat(auto-fit, minmax(...))`) |
| 모바일 우선 설계 및 반응형 브레이크포인트 | 완료 | `css/style.css` (`768px` 태블릿, `1024px` 데스크톱) |
| 모바일 햄버거 메뉴 토글 | 완료 | `js/main.js`, `css/style.css` (`.nav__menu.active`) |
| 부드러운 스크롤 및 맨 위로 가기 버튼 | 완료 | `css/style.css`, `js/main.js` (`.scroll-top`) |
| 스크롤에 따른 헤더 스타일 변경 | 완료 | `css/style.css`, `js/main.js` (`.header.scrolled`) |
| 다크 모드 상태 저장 (`localStorage`) | 완료 | `js/main.js` |
| 스크롤 등장 애니메이션 (`IntersectionObserver`) | 완료 | `css/style.css`, `js/main.js` (`.reveal.visible`) |
| GitHub API 연동 프로젝트 목록 (로딩/성공/에러) | 완료 | `js/main.js` (스피너, 에러 재시도 UI 포함) |
| 문의 폼 유효성 검사 및 피드백 | 완료 | `js/main.js` (`.invalid`, `.form__error`) |
| GitHub Pages 정적 웹 배포 | 완료 | `https://jongkyubae92.github.io/portfolio/` |


<br>

### (2) 추가 개선 및 디자인 커스터마이징

| 항목 | 설명 | 구현 위치 |
|:---:|---|---|
| **배경 가독성<br>오버레이** | 작업실 배경 이미지(`hero-bg.webp`) 위에 `--color-bg-overlay` 그라데이션과<br>`backdrop-filter: blur()`를 적용해 라이트·다크 모드 모두 선명한 가독성 구현 | `css/style.css` |
| **이미지 포맷<br>최적화** | 프로필(`profile.webp`)과 배경(`hero-bg.webp`)을<br>차세대 이미지 포맷인 `.webp`로 적용해 초기 로딩 속도 개선 | `index.html`,<br>`css/style.css` |
| **타이포그래피<br>연출** | Hero 메인 헤딩에 `<span>`과 `.accent` 클래스를 조합해<br>핵심 이니셜(**안·종·잘·부**) 강조 및 좌측 기준선 정렬 적용 | `index.html`,<br>`css/style.css` |


<br><br><br>

## 1. 폴더 구조

```text
portfolio/
├── index.html                # 시맨틱 마크업 기반 전체 페이지 구조
├── README.md                 # 프로젝트 설명 및 구현 명세서
├── css/
│   └── style.css             # CSS 변수, 다크 모드, 오버레이, 반응형 레이아웃, 애니메이션
├── js/
│   └── main.js               # 내비게이션, 다크 모드, 타이핑 효과, GitHub API, 폼 검증 로직
└── images/
    ├── hero-bg.webp          # 전체 배경 작업실 일러스트 (WebP)
    ├── profile.webp          # It's ME 섹션 프로필 이미지 (WebP)
    ├── desktop.png           # README 데스크톱 라이트 모드 스크린샷
    ├── darkmode.png          # README 데스크톱 다크 모드 스크린샷
    ├── mobile.png            # README 모바일 기본 화면 스크린샷
    └── hamburgermenu.png     # README 모바일 햄버거 메뉴 열림 스크린샷
```


<br><br><br>

## 2. 시맨틱 태그 사용 의도

### (1) 사용 이유
    - 나(개발자)와 동료가 코드를 한눈에 알아보기 쉬워서
    - 시각장애인용 화면 낭독기(스크린 리더)가 길을 잘 찾게 하려고
    - 구글·네이버 같은 검색엔진이 내 페이지를 잘 이해하게 하려고

<br>

### (2) 포트폴리오에 적용
| 태그 | 적용 영역 | 사용 이유 |
|:---:|:---:|---|
| `header` | 최상단 고정 바 | 사이트 로고와 전역 메뉴, 테마 전환 버튼을 담는 머리말 영역을 명시합니다. |
| `nav` | 상단 내비게이션 | 페이지 내부 섹션으로 이동하는 주요 링크 모음임을 `aria-label="주 메뉴"`와 함께 구조화합니다. |
| `main` | 핵심 본문 전체 | 중심 콘텐츠 영역을 감싸 스크린 리더와 검색 엔진이 본문을 즉시 식별합니다. |
| `section` | Hero, It's ME,<br>Skills, Projects, Contact | 독립된 주제를 가진 구획을 나누고,<br>내비게이션 앵커(`#about`, `#skills` 등)의 이동 목적지 역할을 합니다. |
| `article` | 자기소개 본문,<br>스킬/프로젝트 카드 | 개별적으로 분리해도 하나의 완성된 의미를 갖는 독립 콘텐츠 단위를 표현합니다. |
| `footer` | 최하단 영역 | 저작권 정보와 GitHub 등 외부 링크를 담은 맺음말 영역을 구분합니다. |


<br><br><br>

## 3. CSS에서 Flexbox와 Grid

| 구분 | Flexbox (플렉스박스) | Grid (그리드) |
|:---:|:---:|:---:|
|배치 차원|	1차원<br>(가로 줄 1줄, 또는 세로 줄 1줄)|2차원<br>(가로 행 + 세로 열 동시 제어)|
|기준 중심|콘텐츠(내용물) 크기 중심글자나 버튼 길이에 따라<br>칸 너비가 유동적으로 변함|레이아웃(전체 틀) 중심<br>부모가 정해둔 격자 칸에 자식 요소를 끼워 넣음|
|주된 용도|내비게이션 메뉴 바, 버튼 묶음,<br>아이콘+텍스트 정렬, 카드 내부 세로 정렬|전체 페이지 큰 골격,<br>3×2·2×2 카드 갤러리 게시판|
|적용 예시|상단 메뉴 바<br>(.nav)카드 내부 제목·본문 배치|Skills 및 Project 카드 격자|


<br><br><br>

## 4. querySelector로 DOM을 선택하고, addEventListener로 이벤트를 연결(3단계)
| 단계 | 동작 | 설명 |
|:---:|:---:|---|
| 1단계 | 대상 찾기(querySelector) | HTML 요소(DOM)을 찾아 변수에 담음 |
| 2단계 | 감시 장치 달기(addEventListener) | 사용자 행동(클릭, 입력, 스크롤) 및 실행할 동작(함수) 연결 |
| 3단계 | 동작 실행(콜백 함수) | 연결된 함수 자동 실행 |


<br><br><br>

## 5. 화살표 함수, 구조분해 할당, 배열 메서드
| 구분 | 기호 | 설명 |
|:---:|:---:|---|
| 화살표 함수 | => | function 키워드와 중괄호·return을 줄여 콜백 함수를 간결하게 쓰고,<br>바깥쪽 this 문맥을 그대로 유지하기 위해 사용합니다. |
| 구조분해 할당 | { }, [ ] | 객체나 배열 안에서 필요한 속성(이름, 설명, 언어 등)만 한 줄로 깔끔하게 꺼내<br>변수로 쓰기 위해 사용합니다. |
| 배열 메서드 | filter / map | for 반복문을 직접 돌리지 않고도, 조건에 맞는 데이터만 골라내고(filter)<br>그 데이터를 HTML 카드 목록으로 일괄 변환(map)하기 위해 사용합니다. |


<br><br><br>

## 3. 평가자 빠른 확인 가이드

배포 사이트에 접속한 뒤 아래 순서대로 확인하면 핵심 기능을 약 3분 안에 점검할 수 있습니다.

|  | 확인 방법 | 기대 결과 |
|---|---|---|
| 1 | 페이지 첫 접속 또는 새로고침 | Hero 영역의 타이핑 애니메이션 문구가 한 글자씩 순차 출력 |
| 2 | 아래로 스크롤 | 각 섹션이 부드럽게 나타나며(`reveal`),<br>스크롤 시 헤더 스타일 변경 및 우측 하단 맨 위로 가기 버튼 |
| 3 | `It's ME`, `Skills`, `Projects`, `Contact` 클릭 | 해당 위치로 부드럽게 스크롤 이동 (`scroll-margin-top`) |
| 4 | 우측 상단 다크 모드 버튼(`🌙`) 클릭 | 전체 색상 테마 및 오버레이 투명도가 다크 모드로 전환되고, <br>새로고침 후에도 유지됨 |
| 5 | `Projects` 섹션의 필터 버튼 클릭 | 선택한 기술에 해당하는 프로젝트 카드만 필터링되어 표시 |
| 6 | 창 너비를 768px 미만으로 축소 후 `☰` 클릭 | 모바일 내비게이션 메뉴가 열리고 다시 클릭하면 닫힘 |
| 7 | `Contact` 폼을 빈 상태로 제출 | 각 입력칸 하단에 유효성 검사 에러 메시지 표시 |
| 8 | `Contact` 폼에 올바른 값 입력 후 제출 | 전송 상태 피드백 후 완료 메시지 표시 및 입력칸 초기화 |


<br><br><br>

## 4. 스크린샷

### (1) 전체 화면 (데스크톱 & 다크 모드)

- **라이트 / 다크 모드 전환** <br>작업실 일러스트 배경(`hero-bg.webp`) 위에 `--color-bg-overlay` 그라데이션 오버레이와 `backdrop-filter`를 적용하여 두 테마 모두에서 텍스트가 선명하게 읽히도록 구성했습니다.

| 데스크톱 (라이트 모드) | 데스크톱 (다크 모드) |
|---|---|
| ![데스크톱 라이트 모드 화면](images/desktop.png) | ![데스크톱 다크 모드 화면](images/darkmode.png) |

<br>

### (2) 모바일(반응형 및 동작 확인 화면)

- **모바일 뷰 (768px 미만)** <br>상단 내비게이션 링크가 햄버거 버튼(`☰`)으로 전환되며,<br>해당 버튼을 클릭하면 드롭다운 메뉴가 펼쳐지고 닫기 버튼(`✕`)으로 바뀝니다.

| 모바일 기본 화면 | 모바일 햄버거 메뉴 열림 |
|---|---|
| ![모바일 기본 화면](images/mobile.png) | ![햄버거 메뉴 열림 화면](images/hamburgermenu.png) |
