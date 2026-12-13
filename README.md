# 12월 호치민 위시리스트

친구와 함께 보고, 추가·삭제하는 호치민 가게 목록 페이지.

- `public/index.html`: 페이지 전체 (Render 정적 사이트로 배포, 게시 폴더 `public`)
- `public/supabase.js`: Supabase 브라우저 라이브러리 (@supabase/supabase-js 2.120.0 UMD 빌드, 그대로 포함)
- 데이터: Supabase 프로젝트 `hochiminh-wishlist`의 `places` 테이블 (트레이딩봇 DB와 별개)

페이지에 들어 있는 키는 공개용(publishable) 키라 노출돼도 괜찮고,
테이블 권한은 읽기·추가·삭제만 열려 있어요 (수정 불가, 최대 300개).

Supabase 무료 플랜은 1주일간 활동이 없으면 프로젝트를 일시정지해요.
목록이 안 뜨면 Supabase 대시보드에서 프로젝트를 열고 Resume project를 누르세요.
