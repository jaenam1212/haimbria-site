# 하임브리아 (HAIMBRIA) 공식 브랜드 사이트

뉴트리브리아가 운영하는 브랜드 **하임브리아(HAIMBRIA)** 의 한국어 공식 브랜드 웹사이트입니다.
주력 제품 **하임브리아 파워 매스틱 골드(HAIMBRIA Power Mastic Gold)** 를 소개합니다.

- 라이브: https://haimbria-site.vercel.app
- 저장소: https://github.com/jaenam1212/haimbria-site
- 호스팅: Vercel (정적 사이트 · 빌드 명령 없음 · 출력 디렉터리 `.`)
- 배포 방식: `main` 브랜치에 푸시하면 Vercel Production에 자동 배포 (2026-12-28 최초 배포 · `48dfe5f` 후 Ready 확인)

## 구성

- `index.html`: 브랜드 도입, 원료 구성, 제품 정보, FAQ, 구매 링크
- `styles.css`: 아이보리·포레스트 컬러, 에디토리얼 타이포그래피, 반응형 레이아웃
- `script.js`: 접근 가능한 모바일 메뉴
- `assets/mastic-editorial.webp`: 매스틱 모티프의 새 브랜드 연출 이미지 (AI 생성)
- `assets/ingredients-still.webp`, `assets/routine-lifestyle.webp`: 기존 연출 이미지의 최적화 버전
- `assets/mark.svg`: 새 브랜드 모노그램
- `vercel.json`, `robots.txt`, `sitemap.xml`: 기존 배포 및 검색 설정

## 콘텐츠 원칙

- 일반식품(고형차) 안내 페이지. 건강기능식품이나 의약품으로 표시하지 않습니다.
- 기존 제품 정보의 원재료명 전문, 알레르기 표시, 주의사항 및 사업자 정보를 유지합니다. 실제 상품 포장 확인을 권장합니다.
- 2026-12-30 사용자가 공유한 쿠팡 상세페이지 이미지 CDN 8개를 열어 상품 패키지와 고시정보를 확인했습니다. 제품 병은 상세페이지 원본 이미지에서 SVG 클리핑하여 표시하며 라벨의 글자나 색상을 재생성하지 않았습니다. 가격, 소비기한, 개별 판매 옵션은 고정하지 않습니다. 제조원은 상세페이지 표기대로 제품 내 표기를 안내합니다. HACCP 인증서 이미지와 품목보고번호는 판매 상세페이지 기준이며 별도 기관 조회를 통한 인증 검증은 하지 않았습니다.
- `assets/ingredients/*-hd.webp`: 원료 안내를 위한 고해상도 AI 생성 연출 이미지 7종(가로 880px). 원료별 기존 저해상도 상세페이지 이미지를 대체하며 실제 원료의 사진임을 주장하지 않습니다.
- `assets/listing-product-source-v2.jpg`: 사용자 제공 공개 상품 상세 이미지 중 실제 병의 원본(표시 영역은 SVG 클립).
- 구매 버튼은 제공받은 쿠팡 상품 공유 링크를 열며, 결제는 사이트에서 처리하지 않습니다.

## 로컬 미리보기

```bash
python3 -m http.server 8080
# http://localhost:8080
```
