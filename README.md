# 갱신노트 (RenewalNote)

기업 총무·경영지원 담당자를 위한 **계약·보험·리스·법정점검 갱신 관리** 데모 및 무료 베타 체험단 신청 페이지입니다.

- **소개·베타 신청**: [`index.html`](index.html)
- **라이브 데모**: [`demo.html`](demo.html) — 엑셀(.xlsx)/CSV 일괄 이관, 1클릭 A4 인수인계 리포트(인쇄/PDF·HTML·CSV)

## 구성

- 순수 정적 HTML 2개 파일(외부 CDN·폰트·스크립트 의존 없음). GitHub Pages 등 정적 호스팅에 그대로 올릴 수 있습니다.
- 서버 저장이 없으므로 베타 신청은 확인 화면에서 메일(`kgnetworks@naver.com`)로 보내는 방식입니다. 입력값은 브라우저 `localStorage`에만 임시 저장됩니다.

## 로컬 미리보기

```bash
python3 -m http.server 8000
# http://localhost:8000/index.html
```

## 베타 안내

- 10곳 한정 · 첫 달 무료 · 엑셀 이관 대행 무료 · 베타 기간 결제 없음
- 요금(참고): Team 99,000원/월 · Business 199,000원/월 · Enterprise 390,000원/월 (VAT 별도)

*갱신노트는 가칭이며 베타 단계입니다.*
