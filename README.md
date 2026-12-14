# 베이스볼픽 (BaseballPick) — 파일럿 사이트

`centers_pilot.json`(원본 조사) + 추가 확인분(피트니스 교감, 야구 전문 병원·클리닉 6곳) + `centers_pilot_gangnam.json`(강남구 확장분)을 반영한 1단계 시안입니다.

## 구성
- `index.html` — 단일 파일. CSS·JS·데이터 인라인(외부 의존 없음, GitHub Pages 바로 배포 가능)
- `fonts/` — Pretendard woff2 (Regular/Medium/SemiBold/Bold/ExtraBold), 로컬 로드
- 탭 3개: 야구 레슨장 22 · 피지컬 콜라보 12 · 🏥 병원·클리닉 9 (총 43곳 / 병원 제외 센터 34곳)
- 지역 필터: 전체 · 하남 · 강동 · 송파 · **강남**
- 가격(비급여) 공개 8곳 / 비공개 35곳. 비공개는 전부 `가격 미공개 · 전화/DM 문의` 회색 배지(병원은 `비급여 미공개 · 병원 문의`)

## 데이터 원칙
- 금액은 공개된 값만. 기간 단위가 확인되지 않은 `105,000원`은 `(기간 단위 미표기)` 병기 — 월 회비로 환산하지 않음.
- 강남구 `강남 야구 아카데미 105,000원`은 학원정보 사이트가 **"한 달 학원비" 항목**으로 적은 값이라 그 표기를 그대로 함께 적었다(센터 자체 가격표 아님).
- `원베이스볼센터 1:1 10회 800,000원`은 `(회당 8만 원 · 3월 이벤트 기준)`으로 출처 시점 병기.
- 병원 비급여 금액은 병원 공개 자료·심평원 신고가 기준.
- 지도상 실체 미확인 1곳(3STEPS) 제외. 강남구는 운영이 확인되지 않은 양신스포츠아카데미·LBS·야바베이스볼도 제외(사유는 `centers_pilot_gangnam.json` meta.excluded).

## 캡처/검수 스크립트
```bash
TMPDIR=/workspace/.tmpdl \
LD_LIBRARY_PATH=/workspace/sysroot/usr/lib/x86_64-linux-gnu:/workspace/sysroot/usr/lib \
python3 downloads/baseball_pilot/capture.py

# 강남 필터의 콜라보·병원 카드 캡처
TMPDIR=/workspace/.tmpdl \
LD_LIBRARY_PATH=/workspace/sysroot/usr/lib/x86_64-linux-gnu:/workspace/sysroot/usr/lib \
python3 downloads/baseball_pilot/capture_gangnam_cards.py
```
모바일 390×844 / 데스크톱 1280×800 캡처 + 필터 동작 확인(지역·대상·가격공개 토글·검색·탭 전환·강남 필터)을 함께 실행합니다.
