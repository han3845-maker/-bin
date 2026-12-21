# 굿 Bin — 생활·금융 웹앱 모음

설치도 회원가입도 없이 브라우저에서 바로 쓰는 생활·금융·글쓰기 웹앱 9종입니다.
모든 앱은 각 폴더의 `index.html` 한 파일로 동작하며, 외부 라이브러리 없이 돌아갑니다.

**바로 열기 → https://han3845-maker.github.io/-bin/**

## 앱 목록

| # | 앱 | 하는 일 | 경로 |
|---|----|---------|------|
| 1 | 🔎 **어? 내돈!** | 결제·이체 내역에서 까먹은 숨은 돈·환급금을 찾고 청구 순서를 안내 | [`/donchajum/`](https://han3845-maker.github.io/-bin/donchajum/) |
| 2 | 📅 **월급날 기준 예산 계산기** | 월급일 기준으로 다음 월급날까지 쓸 돈·하루 허용액·1년 저축 예상액 계산 | [`/paycheck-budget/`](https://han3845-maker.github.io/-bin/paycheck-budget/) |
| 3 | 🚨 **조심!** | 이상한 문자·링크·전화번호의 사기 위험도를 1초 만에 판별 | [`/josim/`](https://han3845-maker.github.io/-bin/josim/) |
| 4 | 🧮 **스마트 금융 계산기** | 대출 이자·예적금 만기·할부 수수료 계산 | [`/calculator/`](https://han3845-maker.github.io/-bin/calculator/) |
| 5 | 🧾 **13월의 월급** | 연말정산 예상 환급액 + 지난 5년 월세 세액공제 경정청구액 계산 | [`/tax-refund/`](https://han3845-maker.github.io/-bin/tax-refund/) |
| 6 | 🏪 **지원금 10초 매칭기** | 사업자 조건 5가지만으로 소상공인·1인사업자 지원금 매칭 | [`/biz-grant/`](https://han3845-maker.github.io/-bin/biz-grant/) |
| 7 | 💳 **월급날까지 쓸 돈** | 잔액·고정지출로 오늘 안전하게 써도 되는 금액 계산 | [`/safe-to-spend/`](https://han3845-maker.github.io/-bin/safe-to-spend/) |
| 8 | ✍️ **글 1개 → 5종 변환기** | 글 하나를 네이버·티스토리·인스타·스레드·페이스북 초안으로 재배치 | [`/multi-post/`](https://han3845-maker.github.io/-bin/multi-post/) |
| 9 | 📆 **1월 절약 챌린지 계산기** | 술·배달·카페·쇼핑 지출로 1월 무지출·금주 절약액 계산 + 31일 체크 달력 | [`/january-savings/`](https://han3845-maker.github.io/-bin/january-savings/) |

## 특징

- **모바일 우선** — 390px 폭부터 편하게 쓰도록 만들었습니다.
- **입력값은 기기 안에서만** — 계산에 넣은 값은 서버로 보내지 않고 브라우저 저장소에만 남습니다.
- **단일 파일** — 앱마다 `index.html` 하나. 내려받아 로컬에서 열어도 그대로 동작합니다.

## 폴더 구조

```
/
├── index.html            # 앱 모음 랜딩 페이지
├── donchajum/index.html  # 어? 내돈!
├── josim/index.html      # 조심!
├── calculator/index.html # 스마트 금융 계산기
├── paycheck-budget/index.html # 월급날 기준 예산 계산기
├── tax-refund/index.html # 13월의 월급
├── biz-grant/index.html  # 지원금 10초 매칭기
├── safe-to-spend/index.html # 월급날까지 쓸 돈
├── multi-post/index.html # 글 1개 → 5종 변환기
└── january-savings/index.html # 1월 절약 챌린지 계산기
```

## 안내

계산 결과는 참고용 추정치입니다. 실제 환급액·지원금·이자 금액은 기관 심사와 개인 조건에 따라 달라질 수 있습니다.
