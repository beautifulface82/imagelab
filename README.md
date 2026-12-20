# 이미지랩 IMAGE LAB — 파주 운정 눈썹문신 · SMP 소개 원페이지

파주 운정 산내마을 반영구·SMP 스튜디오 '이미지랩(IMAGE LAB)'의 구글·Bing·ChatGPT(AI 검색) 노출(GEO/SEO)용 정적 소개 사이트입니다.

## 구성
```
work/imagelab-site/
├── index.html              # 원페이지 (BeautySalon + FAQPage JSON-LD 포함)
├── favicon.svg
├── robots.txt
├── sitemap.xml
├── llms.txt                # AI 검색용 요약 (GEO)
├── README.md
└── assets/
    ├── og-image.jpg        # 1200×630 Open Graph 이미지
    ├── css/style.css
    ├── js/main.js
    ├── fonts/pretendard/   # Pretendard Variable (동적 서브셋, 자체 호스팅)
    └── img/                # 실제 시술 사진(얼굴 비노출 크롭) + 아이콘
```

## 배포
- 공개 URL: https://beautifulface82.github.io/imagelab/ (GitHub Pages, `beautifulface82/imagelab` 저장소 `main` 브랜치 루트)
- `index.html`, `robots.txt`, `sitemap.xml`, `llms.txt` 의 도메인은 위 URL로 치환되어 있습니다.

## 배포 후 할 일
1. **검색엔진 등록**: Google Search Console·Bing Webmaster Tools·네이버 서치어드바이저에 sitemap.xml 제출.
2. **네이버 블로그·인스타그램** 프로필에 사이트 주소 추가하면 백링크(GEO 신뢰 신호)가 됩니다.

## 금지 사항 (수정 시 지켜 주세요)
- 사업자등록번호 기재 금지 (3월까지 보류)
- `100%` 효과, `영구적`, `부작용 0`, `무통`, `자연눈썹`, `보색 중화`, `제거` 등 과장·위험 표현 금지
- 카톡 링크는 `https://pf.kakao.com/_cuxhxnX` 만 사용 (`/chat`, `http://` 금지)
- 얼굴이 드러나는 원본 사진 사용 금지 (눈썹 위·두피·입술 크롭만)

## 이미지 출처
- `brow-before.jpg`, `brow-after.jpg`, `hero-brow.jpg` ← `downloads/before_eyebrow_clean.jpg`, `downloads/after_eyebrow_clean.jpg`
- `smp-hairline-1.jpg` ← `downloads/imagelab_m_smp_compare_left.jpg`
- `smp-hairline-2.jpg` ← `downloads/imagelab_m_smp_compare_right.jpg`
- `smp-front.jpg` ← `downloads/imagelab_m_smp_after_front.jpg` (사진 영역만 크롭)
- `lip-ba.jpg` ← `downloads/imagelab_lip_before_after_v1.jpg` (하단 문구 크롭)
- `brow-recovery.jpg` ← 어머님 복구눈썹(잔흔 교정) 전후 사진 (1639×2048)
- `smp-hairline-ba.jpg` ← `downloads/imagelab_m_smp_front_ba.jpg` (남자 헤어라인 SMP 정면 전후, 1080×1350)
