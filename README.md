# 기업 부채 마지노선 - 빌려서 산 건물, 어디까지 버티나

본업에서 버는 현금을 믿고 돈을 빌려 부동산(사옥·임대용 건물)을 산 회사가 **어디까지 버틸 수 있는지** 숫자로 보는 웹 계산기입니다.
판단(위험·안전)은 하지 않고, 원리금을 못 갚게 되는 선을 세 가지 숫자로 보여 줍니다.

> 📝 소개 글: [네이버 블로그](https://blog.naver.com/henmoogi/224499473302) · 문의·후기는 블로그 댓글로

## 👉 바로 쓰기

**https://henmoogi.github.io/debt-maginot/**

설치도 가입도 없이 주소만 열면 됩니다. 처음 숫자는 가상 회사의 예시입니다.

## 무엇을 보여 주나

| | 질문 |
|---|---|
| ① 본업 현금 | 본업에서 남기는 현금이 몇 % 줄면 그해 번 돈과 갚을 돈(이자 + 원금 상환)이 같아지나 |
| ② 금리 | 모든 빚의 금리가 몇 %p 오르면 같은 선에 닿나 |
| ③ 만기 때 부동산 값 | 새 대출 만기에 부동산 값이 몇 % 넘게 떨어지면, 그때까지 모은 현금으로도 다시 빌리기(차환) 부족분을 못 채우나 |

- **앞으로 N년 현금흐름**: 영업현금흐름, 부동산 수입, 이자, 원금 상환, 남는 현금, 쌓인 현금을 연도별로
- **두 가지가 함께 오면**: 금리 +0~+4%p × 본업 현금 0~-50% 격자. 칸마다 원리금 감당 배수(번 돈 ÷ 이자와 원금), 기준 배수 아래 칸을 진하게
- **만기 때 부동산 값에 따라**: 값이 0~50% 떨어질 때 그때 빌릴 수 있는 돈과 회사가 채울 돈
- 기준 배수(기본 1.0배)는 은행 약정 배수 등으로 바꿔 볼 수 있습니다.

## 입력

- 기본 7칸: 회사가 1년에 남기는 현금(이자 내기 전), 지금 빚과 금리, 부동산 값, 대출 비율, 새 대출 금리, 부동산이 벌어 주는 돈
- 자세히 6칸: 새 대출 만기(기본 5년), 원금 나눠 갚는 기간(기본 0 = 만기에 한 번에), 지금 빚의 1년 원금 상환, 만기 때 인정 대출 비율, 부동산 사고 남은 회사 현금, 기준 배수
- 금액은 억 원 단위입니다. 화면의 '숫자 넣는 법'에 재무제표 어디를 보면 되는지 적어 두었습니다.

## 계산 가정

- 1년 단위로 새 대출 만기까지 계산합니다. 만기에 한 번에 갚는 원금은 그해 갚을 돈에 넣지 않고 다시 빌린다고 보며, 다시 빌릴 수 있는지는 ③에서 따로 봅니다.
- ②는 모든 빚이 변동금리라고 봅니다. 고정금리 빚이 있으면 실제 선은 이보다 넓습니다.
- ③의 모은 현금은 본업 현금·금리가 그대로이고 배당·투자 없이 모두 쌓아 둔다고 본 값이라 넉넉하게 나옵니다. 만기 전에 쌓인 현금이 0 아래로 내려가는 해가 있으면 ③은 선을 내지 않습니다.
- ①의 %는 매출이 아니라 남기는 현금 기준입니다.
- 이자에 따른 법인세 절감, 취득세 같은 부대비용은 넣지 않았습니다.
- 금리 처음 값 4.6%는 예금은행 신규취급액 기준 대출금리 연 4.64%(가계·기업 대출 합계, 2026년 10월, 한국은행 2026-11-26 발표)입니다. 실제 금리는 회사 신용도에 따라 크게 다릅니다.

## 서버로 보내는 것이 없습니다

- 페이지는 HTML 파일 하나(`index.html`)입니다. 계산은 브라우저 안에서만 하고, 넣은 값은 그 기기 브라우저에만 저장됩니다.
- 외부에서 불러오는 것은 글꼴(Google Fonts)뿐입니다.

## 한계

- 개인이 만든 비공식 학습용 계산 도구입니다. 투자·대출·신용 판단이 아니며, 실제 대출 조건은 금융회사와 약정서마다 다릅니다.

---

## English

**Debt Maginot Line (corporate)** is a Korean-language calculator for a company that borrows to buy real estate, counting on its operating cash flow. It shows three breaking points where yearly cash no longer covers interest and principal: how far operating cash can fall, how far interest rates can rise, and how far the property value can drop at loan maturity before refinancing leaves a gap the company cannot fill. It also shows a year-by-year cash flow table and a rate × cash-fall grid.
**https://henmoogi.github.io/debt-maginot/** - everything runs in the browser; nothing is sent to a server. Educational use only; not investment, lending or credit advice.

## 라이선스 License

[MIT](LICENSE). 무보증입니다. No warranty.
