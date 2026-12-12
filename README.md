# 과천시 생활정보 — `gwacheon`

경기도 과천시(중앙동·갈현동·별양동·부림동·원문동·과천동·문원동·주암동·막계동·관문동) 생활정보를 한 장에 모은 정적 사이트입니다.
`seosan-info` 지역 생활정보 사이트 공통 구조(9개 탭 · 2026-12-12 슬림화 UI)를 그대로 따릅니다.

- 주소(개통 후): `https://seosan-info.github.io/gwacheon/`
- 상단 허브: `/gyeonggi/?me=1` (경기도 통합생활정보)
- 맨 위 띠배너: `https://seosan-info.github.io/hotdeal/` (`data-hotdeal-topbar="1"`, 모바일 41px · PC 40px)

## 탭과 수록량 (2026-12-13 기준)

| 탭 | 수량 | 출처 |
|---|---|---|
| 🏥 병의원·약국 | 168곳 (약국 40 · 치과 32 · 한의원·한방 27 · 내과·가정의학과 14 · 피부과·비뇨기과·신경과 14 · 정형외과·외과 12 · 이비인후과 8 · 일반의원 5 · 안과·기타 4 · 산부인과 4 · 소아청소년과 4 · 병원·요양병원 3 · 보건기관 1 / 🌙야간진료 8 · 🗓일·공휴일 25) | 카카오맵 과천시 전수(170 수집) + 건강보험심사평가원·E-Gen·카카오 진료시간 교차 |
| 🛒 마트·편의 | 113곳 (편의점 89 · 동네마트·식자재 16 · 대형마트·슈퍼 4 · 생활·편의 2 · 전통시장 2) | 카카오맵 + 과천시 조례(매월 둘째·넷째 수요일 의무휴업) + 이마트 과천점 공식 휴점일 |
| 💪 운동·체육 | 122곳 (요가·필라테스 37 · 헬스·PT 35 · 골프 20 · 태권도·무예 19 · 공공체육·수영 11) | 카카오맵 |
| 🛝 놀이터·키즈 | 31곳 (근린공원·놀이터 26 · 키즈카페 5) | 카카오맵 |
| 🚗 나들이 | 1,008곳 (1시간 726 · 1~2시간 263 · 2~3시간 19) | 카카오맵 여행 카테고리 + OSRM 실제 도로 소요시간(과천시청 출발) + 대표 명소 22곳 직접 정리(서울대공원·서울랜드·국립현대미술관 과천·국립과천과학관·렛츠런파크 서울·과천관악산 등) |
| 🎉 축제·공연 | 17건 (공연 7 · 축제·행사 6 · 전시 4) | 과천문화재단(과천시민회관) 공식 일정 + 국립현대미술관 과천관 + 국립과천과학관(겨울 프로그램·천체투영관) + 서울랜드 + 호반아트리움 |
| 🎁 내주변할인 | 33개 브랜드 · 73개 지점 | 브랜드 공식 2026년 12월 이벤트 + 카카오맵 과천 매장 |
| 🚌 버스노선표 | 15개 노선 · 1,192개 정류장 | 경기버스정보 공개자료(GGD_RouteStationInfo/StationInfo, 2026-12-12) — TAGO 노선목록 API 일 한도(30/30) 소진으로 정류장 순서·좌표로 구성 |
| 🔥 실시간핫딜 | 12카드 | `hotdeal/deals.json` 실시간 연동 |

## 파일

- `index.html` — 빌드 산출물(데이터 내장, 1.24MB)
- `index.template.html` — 템플릿(`const DATA = __DATA__;` 자리 표시자)
- `data-clinic.js` — 병의원·약국 분리 데이터(`window.GWACHEON_CLINIC`)
- `routes.json` — 노선·정류장(노선도 모달)
- `guide/` — 탭별·동별 정적 SEO 페이지 20쪽(동 10곳), `sitemap.xml`(21 URL: 루트+20), `robots.txt`
- `banner.jpg` · `og.jpg` — 서울대공원 호수·서울랜드·국립현대미술관·관악산 수채화풍 일러스트(생성 이미지)
- `sw.js` · `manifest.json` · 아이콘 — 홈 화면 추가용
- `tools/gen_guide.py` — `index.html`의 `DATA`를 읽어 `guide/`와 `sitemap.xml`을 다시 만든다

## 빌드 (로컬 작업 폴더 `/workspace/gcw`)

```bash
python3 build/fork_gcw.py                     # 성남 템플릿 → 과천 포크
python3 build/clinic_harvest.py 0 28 20       # 병의원·약국 수집(카카오 검색)
python3 build/panel_fetch.py                  # 진료시간 패널(심평원·E-Gen)
python3 build/clinic_build.py                 # → gwacheon/data-clinic.js
python3 build/cat_harvest.py mart big,small,market,cvs,life all
python3 build/cat_harvest.py fit public,gym,yoga,golf,martial all
python3 build/cat_harvest.py park play,kids all
python3 build/kids_build.py                   # OSRM 3시간 이내 선별(기존 지역 수집 풀 재사용)
python3 build/kids_curate_gcw.py              # 대표 명소 보강
python3 build/events_build_gcw.py             # → raw/events_final.json
python3 build/deals_harvest.py 0 40           # 할인 브랜드 매장
python3 build/routes_gbis_gcw.py              # → gwacheon/routes.json
python3 build/data_build.py                   # → gwacheon/index.html
cd gwacheon && python3 tools/gen_guide.py     # → guide/ · sitemap.xml
cd .. && LD_LIBRARY_PATH=/workspace/gy/syslibs/usr/lib/x86_64-linux-gnu python3 build/verify_gcw.py
```

## 원칙

- 개인 휴대전화(010)·개인 이메일·API 키는 페이지에 넣지 않는다(빌드 단계에서 제거).
- 나들이 탭에는 `무료주차` 필터·태그·문구를 넣지 않는다(확인되지 않은 정보 금지).
- 대형마트 의무휴업은 과천시 조례(매월 둘째·넷째 수요일) 기준. 이마트 과천점은 공식 점포 안내의 휴점일(2026-12-23 · 2027-01-13 · 01-27)을 함께 적었다.
- 지난 일정은 자동으로 숨긴다(종료일 < 오늘). 3개월 창(2026-12-13 ~ 2027-02-28)을 벗어나는 일정(2027-03-01 이후 시작·종료)은 싣지 않는다.
- 과천시는 자치구가 없어 동네 필터를 법정동(중앙·갈현·별양·부림·원문·과천·문원·주암·막계·관문동)으로 둔다.
- 버스는 TAGO 노선목록 API 한도 소진으로 첫차·막차 시각을 싣지 않았다. 사이트에는 노선·정류장 순서만 두고 그 사실을 카드와 `guide/bus`에 함께 적었다.
