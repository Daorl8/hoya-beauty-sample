# STRUCTURE · hoya-beauty-sample (v0.1 · 원페이지 · Neon Noir)

```
hoya-beauty-sample/
├─ index.html                       단일 파일(CSS · JS 인라인) · lang="ko"
├─ wrangler.toml                    name = hoya-beauty-sample → hoya-beauty-sample.lgt3232.workers.dev
├─ .assetsignore                    img/ · _old/ · 문서 · _deploy 배포 제외 (레포에 꼭 있어야 함 · R-86)
├─ hb-bodoni-v01.woff2              영문 제목(Bodoni Moda 400–700 · opsz 11–96 · 라틴만)
├─ hb-bodoni-italic-v01.woff2       영문 이탤릭(같은 범위)
├─ hb-pretendard-v01.woff2          본문 · 한글(Pretendard 300–700)
├─ og-hb-v01.jpg · favicon-v01.png  네온 간판 og · 네온 「H」 파비콘
├─ img/                             인스타 원본 110장 + _원문.md (배포 제외)
└─ CHANGELOG.md / STRUCTURE.md (레포에 안 올림 · R-38)
```

## 섹션 순서 (스탠다드형 · 사진 없음)
헤더(HOYA BEAUTY · About · Bridal · Menu · Visit · 카카오톡 문의 · `.snav`에 Booking 추가) → 히어로(네온 간판 `.sign` · 슬로건 · 버튼 2) → `#about`(이런 분들 5 · 700↑ 2열 + 마지막 전폭) → `#why`(패널 · 선택 이유 4 / 운영 시스템 5) → `#bridal`(문장 / 형광 선 카드) → `#menu`(패널 · 가격+대표 시술 / 윤곽 · 바디+피부) → `#booking`(확인 2 카드 · 짧은 안내 3 · 버튼 3) → `#visit`(패널 · 정보 5줄 + 버튼 3 / 지도) → 마무리(네온 워드마크 · 원문 문장 · 버튼 2) → 푸터 + `.quick`(카카오톡 문의 · 전화 · 길찾기).

## 규칙
- 색: 검정 #0A0A0A · 패널 #121212 · 선 #2A2A2A · 흰 #F3F3F0 · 보조 #A9A9A4 · 형광 #62FC03(글자 · 선 · 버튼 · `.neon` 글로).
- 모서리 2px(R-20). 포커스 링 기본 형광 · 하단 바 첫 칸(형광 바탕)은 검정 링.
- 글꼴: 제목 Bodoni Moda 500(이탤릭 400 강조) · 한글 Pretendard. 번호 `lining-nums`(R-87).
- 히어로 h1 nowrap · 9.6vw(320에서 넘침 방지) · `.sign` max-width 100%.
- 메뉴 이름 「+」 뒤 `<wbr>`(좁은 폭 넘침 방지).
- 템플릿 기본 `figure{margin:0}`(R-84) · 인쇄 리빌 `transition:none`(R-85) · `p:not([class])`(R-62/64) · 헤더 불투명(R-61) · 앵커 112/80(R-60) · `.snav`(R-59) · `is-in`(R-57) · R-25 앵커(R-68) · 899.98(R-70) · @핸들 nw(R-82).

## 링크
- 카카오톡 채널 pf.kakao.com/_rItkxb(메인) · 전화/문자 0507-1332-6381 · 네이버 지도 place 1455353482 · 블로그 no2658 · 인스타 @hoya_beauty_
