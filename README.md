# 반응형 포트폴리오 웹사이트

외부 라이브러리 없이 HTML, CSS, JavaScript만으로 만든 포트폴리오입니다.

- 배포 URL: https://jongkyubae92.github.io/portfolio/

## 사용 기술
HTML5 시맨틱 태그, CSS3(변수·Flexbox·Grid·미디어 쿼리), JavaScript ES6+, GitHub REST API, GitHub Pages

## 기능
- 모바일 퍼스트 반응형 (768px, 1024px)
- 햄버거 메뉴, 부드러운 스크롤, 맨 위로 버튼
- 다크 모드 (localStorage 저장, 시스템 설정 감지)
- GitHub 저장소 목록 (로딩/성공/에러/빈 상태, 재시도, 언어 필터)
- 문의 폼 유효성 검사 (실제 전송은 하지 않음)
- 타이핑 효과, 스크롤 애니메이션

## 기준값
| 항목 | 값 |
|---|---|
| 맨 위로 버튼 표시 | 스크롤 300px 이상 |
| 네비게이션 배경 변경 | 스크롤 60px 이상 |
| Intersection Observer threshold | 0.2 |

## 상태 → 렌더링 흐름
| 이벤트 | 상태 | 화면 |
|---|---|---|
| 테마 버튼 클릭 | `theme` | `data-theme` 변경 → 전체 색상 |
| API 호출 | `projectState.status` | 로딩/카드/에러/빈 화면 |
| 필터 클릭 | `projectState.filter` | 카드 목록 |
| 폼 입력·제출 | 검사 결과 메시지 | 에러 표시/숨김 |

## 스크린샷
![데스크톱](images/screenshot-desktop.png)
![모바일 다크 모드](images/screenshot-mobile.png)
