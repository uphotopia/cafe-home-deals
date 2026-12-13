# ☕🏠🎒🧥🛒🎧 사장님·우리집·자취방·학부모 필수템·겨울옷·식료품·디지털가전 쿠팡 실시간 최저가

카페 사장님이 매주 사는 물품과 가정 생필품, 자취·살림꿀템, 가성비 겨울옷·식료품,
호신용 경보기·학용품·도시락 같은 **학부모 필수템**,
그리고 무선·유선 이어폰·AI 회의 녹음기·보조배터리·고속충전기·홈캠 CCTV·블랙박스·액션캠까지
**쿠팡 파트너스 Open API**로 매시간 수집해 최저가·특가로 보여주는 정적 웹사이트입니다.
GitHub Pages에서 무료로 호스팅되고, GitHub Actions가 `data/deals.json`을 자동으로 갱신합니다.

> 은닉형 촬영·도청 장비(초소형 카메라·바디캠·단추/볼펜 녹음기)와 금속탐지기는
> 2026-12-12 민희 님 지시로 검색어·상품 모두에서 뺐습니다(`GLOBAL_BLOCK_PATTERNS`).

- 라이브 사이트: `https://uphotopia.github.io/cafe-home-deals/`
- 저장소: `https://github.com/uphotopia/cafe-home-deals`

---

## 1. 무엇을 보여주나

| 섹션 | 수집 방법 | 소분류 |
| --- | --- | --- |
| ☕ 카페 사장님 필수템 | `GET /products/search` (키워드 13개) | 컵·뚜껑·홀더 / 빨대·냅킨·소모품 / 원두·우유·시럽 |
| 🏠 가정 생필품 | `GET /products/search` (키워드 24개) + `GET /products/bestcategories/{1014,1013}` | 휴지·물티슈 / 세제·청소 / 생리대·마스크 / 욕실·세면 / 주방 소모품 / 생활 소모품 / 카테고리 베스트 |
| 🧺 자취·살림꿀템 | `GET /products/search` (키워드 10개) | 수납·정리 / 주방·살림 / 자취·생활꿀템 |
| 🧥 가성비 겨울옷 | `GET /products/search` (키워드 9개) | 패딩·아우터 / 이너웨어·상의 / 홈웨어·방한용품 |
| 🛒 가성비 식료품 | `GET /products/search` (키워드 13개) + `GET /products/bestcategories/1012` | 즉석밥·면류 / 쌀·잡곡 / 생수·음료 / 간편식·밀키트 / 냉동식품·만두 / 견과류·간식 / 카테고리 베스트 |
| 🎒 학부모 필수템 | `GET /products/search` (키워드 12개) | 호신용 경보기 / 학용품·준비물 / 도시락·물통 / 어린이 안전용품 / 키즈 시계·문구 |
| 🎧 디지털·가전 | `GET /products/search` (키워드 16개) | AI 회의 녹음기 / 무선 이어폰 / 유선 이어폰 / 보조배터리·충전기 / 홈캠·CCTV / 블랙박스 / 액션캠 |
| ⚡ 오늘의 골드박스 | `GET /products/goldbox` | 오늘의 특가 |
| 🔥 쿠팡 PL 특가 | `GET /products/coupangPL?limit=30` | 쿠팡 PL 브랜드 |

각 상품에는 `productId`, `productName`, `productPrice`, `productImage`, `productUrl`(파트너스
추적 URL 그대로), `isRocket`, `isFreeShipping`, `section`, `subCategory`, `keyword`, `rank`,
`unitHint`(상품명에서 읽은 용량·수량 표기)가 담깁니다.

### 로켓와우 표시 (2026-12-13 확인)

쿠팡 파트너스 Open API(`/products/search` · `bestcategories` · `goldbox` · `coupangPL`)는
**로켓와우 회원 전용 할인가(`wowPrice`·`couponPrice`)를 내려주지 않습니다.** 응답 필드는
`productId`·`productName`·`productPrice`·`productImage`·`productUrl`·`isRocket`·
`isFreeShipping`·`categoryName`·`keyword`·`rank` 뿐입니다. 그래서 할인율을 계산해 만들지 않고,
`isRocket`(로켓와우 무료배송 대상)만 카드 가격 줄 안의 아주 작은 `로켓와우` 칩으로 표시합니다.
숫자(와우가)는 API에서 실제로 받을 수 있게 되기 전까지 표시하지 않습니다.

## 2. 파일 구성

```
coupang-deals-site/
├── index.html                 # 사이트 마크업
├── styles.css                 # 반응형 스타일 (모바일 2열 ~ 데스크톱 5열)
├── app.js                     # 데이터 로딩 · 탭/칩/검색/정렬/필터 렌더링
├── data/deals.json            # 수집 결과 (자동 갱신, 커밋 대상)
├── scripts/fetch_deals.py     # 쿠팡 파트너스 API 수집기 (HMAC-SHA256 서명)
├── .github/workflow-template/update-deals.yml   # 매시간 자동 수집·커밋 워크플로(아래 5-B 참고)
├── .gitignore                 # .config/ 등 비밀 정보 제외
└── README.md
```

## 3. 로컬에서 실행

```bash
# 1) 인증 정보 (택 1)
export COUPANG_ACCESS_KEY="발급받은 액세스 키"
export COUPANG_SECRET_KEY="발급받은 시크릿 키"
#    또는 저장소 밖(상위 폴더)에 .config/coupang_partners.json 을 둔다
#    { "access_key": "...", "secret_key": "..." }

# 2) 데이터 수집
python3 scripts/fetch_deals.py

# 3) 미리보기 (file:// 로 열면 fetch 가 막히므로 로컬 서버 사용)
python3 -m http.server 8000
# 브라우저에서 http://localhost:8000 접속
```

수집기 동작 메모

- 요청 간 기본 1.4초 대기(`--delay`로 조절) — 전체 요청 83회, `/products/search` 분당 50회 제한 준수
- 검색 결과가 키워드와 무관한 인기 상품(화장지·건전지·숙박권 등)만 오면 그 키워드는 버립니다
  (`keyword_matches()` — 키워드에 맞는 상품이 없을 때 쿠팡이 다른 상품을 대신 주는 경우 차단)
- `🎧 디지털·가전`은 회의·강의 녹음과 이동형 가전 위주로 모읍니다.
  `AI 회의 녹음기`·`AI 녹음기`·`AI 보이스레코더`는 일반 녹음기 검색과 섞이지 않도록 먼저 수집하고,
  이어폰(무선·오픈형·C타입 유선), `보조배터리`·`PD 고속충전기`·`C타입 고속충전기`,
  `홈캠 CCTV`·`무선 홈캠`, `차량용 블랙박스`·`2채널 블랙박스`, `액션캠`으로 채웁니다.
- `🎒 학부모 필수템`은 호신용 경보기, 초등 준비물(`초등학생 실내화`·`네임스티커`·`학용품 세트`),
  도시락·물통, 어린이 안전우산·책가방, 키즈워치폰·문구세트로 모읍니다.
- `GLOBAL_BLOCK_PATTERNS`(전 섹션 공통 금지어): 은닉형 촬영·도청 장비와 금속탐지기는
  검색어뿐 아니라 상품명에서도 한 번 더 걸러 어느 섹션에도 남지 않게 합니다
  (초소형 카메라·바디캠·웨어러블 카메라·단추형/볼펜/펜 녹음기·촬영 안경·금속탐지기·몰카·도청 등).
- `EXCLUDE_PATTERNS`(섹션별 금지어): 검색어가 함께 주는 무관 상품을 상품명으로 걸러냅니다.
  `🎒 학부모 필수템`에서는 차량용 녹음기, 장난감·카세트 키링, 사원증 카메라, 골프·메뉴용 네임스티커,
  단체 답례품, 호신용 무기류(너클·스프레이·충격기), 가정용 방범용품(창문·도어·낙상·자전거·비상구),
  성인용 스마트워치·여성 가방이 제외됩니다.
  `🎧 디지털·가전`에서는 스마트워치·스트랩·지지대·거치대·삼각대·케이스·필름·웹캠,
  마이크, 테이프·양면, 카플레이·안드로이드 오토, 녹음벨·훈련벨·버튼벨과 DIY 녹음 모듈이 제외됩니다.
- 429/5xx 응답은 지수 백오프로 최대 3회 재시도
- `productId` 기준 중복 제거, 파트너스 태그(`lptag=AF9362379`)가 없는 링크는 제외
- 수집 결과가 30건 미만이면 기존 `data/deals.json`을 덮어쓰지 않고 실패로 종료

## 4. GitHub Pages 배포

1. 저장소 **Settings → Pages → Build and deployment**
   - Source: `Deploy from a branch`
   - Branch: `main` / 폴더: `/ (root)`
2. 1~2분 뒤 `https://<계정>.github.io/<저장소>/` 로 접속되는지 확인
   - 이 저장소: <https://uphotopia.github.io/cafe-home-deals/>
3. `.nojekyll` 파일이 루트에 있으므로 Jekyll 처리 없이 정적 파일이 그대로 배포됩니다.
4. 데이터를 갱신한 뒤 Pages가 늦게 반영되면 **Actions → pages build and deployment → Re-run**

## 5. 자동 갱신

### 5-A. 현재 운영 방식 (설정 필요 없음)

지금은 사이트 주인의 어시스턴트 스케줄러가 **매시간** `scripts/fetch_deals.py`를 실행해
`data/deals.json`을 갱신하고 `main`에 커밋·푸시합니다. GitHub Actions 설정이 없어도
가격이 계속 최신으로 유지됩니다. (마지막 갱신 시각은 사이트 상단에 표시됩니다.)

### 5-B. GitHub Actions로 옮기려면 (선택)

워크플로 파일은 `.github/workflow-template/update-deals.yml`에 들어 있습니다.
GitHub의 저장소 설정 화면에서 ① Secrets 두 개를 등록하고 ② 템플릿 내용을
`.github/workflows/update-deals.yml`로 추가하면 Actions가 매시간 갱신을 맡습니다.
(Pickle의 GitHub 연결은 App 설치 토큰이라 워크플로 파일 푸시·Secrets 등록 권한이 없어
이 두 단계는 저장소 주인이 직접 해야 합니다.)

1. **Settings → Secrets and variables → Actions → New repository secret**

   | 이름 | 값 |
   | --- | --- |
   | `COUPANG_ACCESS_KEY` | 쿠팡 파트너스 액세스 키 |
   | `COUPANG_SECRET_KEY` | 쿠팡 파트너스 시크릿 키 |

   CLI로 등록할 때 (값이 셸 히스토리에 남지 않도록 파일에서 읽어 파이프):

   ```bash
   jq -r .access_key ~/.config/coupang_partners.json | gh secret set COUPANG_ACCESS_KEY
   jq -r .secret_key ~/.config/coupang_partners.json | gh secret set COUPANG_SECRET_KEY
   ```

2. **워크플로 추가** — `https://github.com/uphotopia/cafe-home-deals/new/main/.github/workflows`
   에서 파일 이름 `update-deals.yml`을 만들고 `.github/workflow-template/update-deals.yml`
   내용을 그대로 붙여 넣은 뒤 Commit.

3. **동작**
   - **스케줄**: `cron: "35 * * * *"` (UTC 기준 매시간 35분 = KST 매시간 35분)
     → 골드박스가 갱신되는 매일 07:30 KST 직후인 **07:35 KST**에 하루의 첫 갱신이 돕니다.
   - **수동 실행**: **Actions → Update deals data → Run workflow**
   - **흐름**: API 수집 → `data/deals.json` 검증(건수·파트너스 태그·키 미노출) → 변경 시에만 자동 커밋·푸시
   - GitHub의 스케줄은 혼잡하면 수 분~수십 분 늦게 시작될 수 있습니다.

## 6. 보안 수칙

- `access_key` / `secret_key`는 **저장소에 커밋하지 않습니다.** `.gitignore`에 `.config/`,
  `coupang_partners.json`, `.env`가 등록되어 있습니다.
- 프론트엔드(`index.html`, `app.js`, `styles.css`)와 `data/deals.json`에는 키가 들어가지
  않습니다. Actions 워크플로가 배포 전에 `data/deals.json` 안에 키 문자열이 없는지 검사합니다.
- 키가 노출되었다고 판단되면 쿠팡 파트너스에서 키를 재발급하고 Secrets를 교체하세요.

```bash
# 프론트엔드 파일에 키가 없는지 확인
grep -rEi "access_key|secret_key|COUPANG_" index.html app.js styles.css data/deals.json || echo "키 노출 없음"
```

## 7. 고지

> 이 사이트는 쿠팡 파트너스 활동의 일환으로, 이에 따른 일정액의 수수료를 제공받습니다.
> 표시된 가격은 마지막 API 갱신 시점 기준이며, 쿠팡 사이트의 실시간 변동에 따라 차이가 있을 수 있습니다.

가격·재고·배송 조건의 최종 확인은 쿠팡 상품 페이지에서 이루어집니다.
상품 이미지와 가격 정보의 저작권은 각 권리자(쿠팡 및 판매자)에게 있습니다.
