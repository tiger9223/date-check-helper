# 날짜·기한 검산 도우미 (Date Check Helper)

`표 검산 도우미`의 자매 확장. 웹페이지에서 날짜를 선택하거나 직접 입력해 D-day, 영업일, 개월/일 더하기(말일 보정), 기한 만료일(초일 불산입, 주말·공휴일이면 다음 영업일)을 로컬에서 검산하는 브라우저 확장(Manifest V3)입니다.

- **개인정보처리방침**: https://tiger9223.github.io/date-check-helper/privacy.html
- **PRO ($5, Gumroad)**: https://clscjr.gumroad.com/l/date-check-helper-pro
- **지원 브라우저**: Microsoft Edge Add-ons(정식 게시, v1.2.2 — https://microsoftedge.microsoft.com/addons/detail/dnnmmbpnlmnlpdphioglifhgoejhmaab ) · Firefox Add-ons (AMO) — 심사 중(v1.2.3)
- **무료 체험 zip(v1.2.3)**: https://github.com/tiger9223/date-check-helper/releases/tag/v1.2.3 (Edge 수동 설치 · Firefox는 임시 설치만 가능)

## 주요 기능

- 기준일 → 대상일: D-day/경과·남은 일수, 영업일 수(주말·법정 공휴일·회사 휴무일 제외)
- 페이지에서 선택한 날짜 가져오기 (2026-12-24 / 2026.12.24 / 2026년 12월 24일)
- 개월·일 더하기/빼기 (1/31 + 1개월 → 2/28·윤년 2/29 말일 보정)
- 기한 만료일: 초일 불산입, 만료일이 주말·법정 공휴일이면 다음 영업일 (법적 효력 없는 참고용). 회사 휴무일(사용자 추가·삭제분)은 영업일 계산에만 적용(민법 제161조)
- 2026~2027 확정 공휴일 46건 기본 내장 (법정·대체공휴일·노동절·제헌절·2026 지방선거일)
- 2028년 이후 확정 공휴일은 아직 내장되지 않아 직접 추가해 영업일 계산에 반영(추후 업데이트로 내장 확장 예정)
- 무료: D-day, 개월/일 더하기·빼기, 공휴일 반영, 일반 텍스트 결과 복사 무제한
- 무료 체험: 영업일·기한 만료일 계산은 3회 체험 후 PRO (계산하기를 누를 때마다 체험 1회 차감)
- PRO: 무제한 계산, 여러 날짜 만료일 일괄 계산 + 표 서식(TSV/마크다운) 복사, 회사 휴무일(추가·삭제분) 영구 저장

## 개인정보

- 날짜·페이지 텍스트는 로컬 처리하며 외부로 전송하지 않습니다.
- 외부 전송은 Gumroad 라이선스 검증뿐입니다(활성화 시와 24시간 재확인 시 라이선스 키만 전송).
- 자세한 내용은 [개인정보처리방침](https://tiger9223.github.io/date-check-helper/privacy.html)을 참고하세요.
