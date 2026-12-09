# BALENCIAGA 웹사이트 리뉴얼

> HTML·CSS·JavaScript로 제작한 반응형 브랜드 웹사이트입니다. 메인에서 신제품을 발견하고 상품 목록과 캠페인을 탐색하며, 상품 상세·계정·장바구니 화면까지 살펴볼 수 있도록 구성했습니다.

[배포 사이트](https://pagliaccoi.github.io/balenciaga/) · [GitHub 저장소](https://github.com/pagliaccoi/balenciaga) · [팀 발표 자료 (Figma Slides)](https://www.figma.com/slides/njcPaywL8Ti9Q8KxJnDkA2/1%EC%A1%B0-%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8-%EC%9E%90%EB%A3%8C%EC%A0%95%EB%A6%AC?fuid=1573283250390822498)

- **프로젝트 기간:** 2026.06–2026.08
- **프로젝트 유형:** 4인 팀 · 반응형 웹 퍼블리싱 · 비공식 리뉴얼
- **주요 기술:** HTML5, CSS3, JavaScript, Swiper, Figma, GitHub Pages

## 프로젝트 소개

브랜드의 이미지와 영상은 크게 보여주면서도, 사용자가 신제품이나 원하는 상품군을 찾기 어렵지 않도록 구성했습니다. 공통 헤더에서 **신제품·상품 카테고리·브랜드 스토리**를 구분하고, 메인에서는 신제품과 베스트셀러를 먼저 볼 수 있게 배치했습니다. 상품을 중심으로 둘러보는 경로와 캠페인을 감상하는 경로를 같은 사이트 안에 구성했습니다.

## 화면과 구현 범위

| 구분 | 화면 | 구현 내용 |
| --- | --- | --- |
| 홈 | [메인](https://pagliaccoi.github.io/balenciaga/) | 메인 히어로·신제품 가방 슬라이드, 베스트셀러, 서비스 소개, 공통 헤더·푸터 |
| 상품 탐색 | [여성 신제품](https://pagliaccoi.github.io/balenciaga/sub-pages/W-new-goods.html) | 신제품 목록과 화보 슬라이드, 드래그와 키보드로 조작할 수 있는 카테고리 가로 스크롤 |
| 상품 탐색 | [가방 신제품](https://pagliaccoi.github.io/balenciaga/sub-pages/sub_newbag.html) | 가방 배너·상품 목록, 카테고리 스크롤, 필터·정렬 패널 UI. 패널에서 항목을 선택할 수 있지만 상품 목록에는 적용되지 않습니다. |
| 상품 탐색 | [여성 상의](https://pagliaccoi.github.io/balenciaga/sub-pages/index-shop-women.html) | 가격대 필터, 가격 오름차순·내림차순과 가나다순 정렬, 결과 개수 표시, 조건 초기화 |
| 브랜드 콘텐츠 | [New York Minute 캠페인](https://pagliaccoi.github.io/balenciaga/sub-pages/index-campaign-newyork.html) | 캠페인 이미지·소개·상품 셀렉션, 스크롤 진행률, 넓은 화면에서의 섹션 등장 효과와 히어로 패럴랙스 |
| 상품 상세 | [베이비돌 스트랩 드레스](https://pagliaccoi.github.io/balenciaga/sub-pages/pay.html) | 대표 상품의 이미지, 상품 정보, 사이즈 선택 영역 |
| 구매 화면 | [장바구니·결제 화면](https://pagliaccoi.github.io/balenciaga/sub-pages/payment.html) | 예시 상품의 수량 변경과 삭제, 개별 금액·전체 수량·합계 갱신 |
| 계정 | [로그인](https://pagliaccoi.github.io/balenciaga/sub-pages/login.html) · [마이페이지](https://pagliaccoi.github.io/balenciaga/sub-pages/mypage.html) | 로그인·비밀번호 재설정 폼, 주문·배송 내역 화면. 실제 계정 인증이나 주문 데이터 조회는 제공하지 않습니다. |

## 구현 포인트

### 반응형 탐색과 레이아웃

화면 너비에 따라 공통 헤더의 메뉴 접근 방식을 바꿨습니다. 데스크톱은 상단 메뉴에 마우스를 올려 하위 메뉴를 확인하고, 좁은 화면에서는 햄버거 메뉴에서 카테고리를 펼칩니다. 여성 상의 목록은 CSS Grid를 활용해 넓은 화면에서 4열, 789px 이하에서는 2열로 배치했습니다.

### 화면 데이터에 맞춘 필터와 합계 계산

여성 상의 페이지는 HTML에서 상품명과 가격을 읽어 목록을 다시 구성합니다. 기본 보기에는 상품과 화보 배너를 함께 보여주고, 필터나 정렬을 적용하면 배너를 제외해 상품만 비교할 수 있도록 했습니다. 장바구니·결제 화면에서는 상품 목록에 하나의 클릭 이벤트를 연결해 수량 변경과 삭제를 처리하고, 변경할 때마다 합계를 다시 계산합니다.

### 키보드 조작과 스크롤 효과

여성 신제품의 가로 스크롤은 포인터 드래그와 방향키로 이동할 수 있습니다. 가방 신제품의 필터 패널은 `Esc`로 닫을 수 있고, 닫으면 초점이 필터 버튼으로 돌아갑니다. 캠페인 페이지는 `IntersectionObserver`로 섹션이 화면에 처음 들어올 때 등장 효과를 실행합니다. 789px 이하에서는 등장 효과와 패럴랙스를 적용하지 않습니다.

## 폴더 구조

```text
balenciaga/
├── index.html                             # 메인
├── css/                                   # 공통·헤더·메인·페이지별 스타일
├── js/                                    # 공통 메뉴, 슬라이드, 목록·캠페인 동작
├── images/                                # 메인 및 공통 이미지
└── sub-pages/
    ├── W-new-goods.html                   # 여성 신제품
    ├── sub_newbag.html                     # 가방 신제품
    ├── index-shop-women.html               # 여성 상의
    ├── index-campaign-newyork.html         # 캠페인
    ├── pay.html                            # 상품 상세 화면
    ├── payment.html                        # 장바구니·결제 화면
    ├── login.html                          # 로그인
    └── mypage.html                         # 마이페이지
```

## 로컬 실행

별도의 패키지 설치나 빌드가 필요하지 않습니다. VS Code Live Server에서 `index.html`을 열거나, Python이 설치되어 있다면 아래처럼 정적 서버를 실행합니다.

```bash
git clone https://github.com/pagliaccoi/balenciaga.git
cd balenciaga
python -m http.server 8000
```

브라우저에서 `http://localhost:8000`에 접속합니다. Swiper를 CDN에서 불러오므로 슬라이드 기능을 보려면 인터넷 연결이 필요합니다.

## 데모 안내

이 사이트는 교육·포트폴리오용으로 만든 비공식 리뉴얼입니다. 실제 회원 인증, 주문 처리, 결제는 제공하지 않습니다. 일부 메뉴와 버튼은 화면 예시이며 페이지 이동이나 데이터 저장이 연결되지 않습니다.
