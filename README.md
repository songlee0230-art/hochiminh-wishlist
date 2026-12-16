# 12월 호치민 위시리스트

친구와 함께 보고, 추가·삭제하는 호치민 가게 목록 페이지.

- `public/index.html`: 페이지 전체 (Render 정적 사이트로 배포, 게시 폴더 `public`)
- `public/supabase.js`: Supabase 브라우저 라이브러리 (@supabase/supabase-js 2.120.0 UMD 빌드, 그대로 포함)
- 데이터: Supabase 프로젝트 `hochiminh-wishlist`의 `places` 테이블 (트레이딩봇 DB와 별개)

접근 방식: 기기마다 전용 링크(`#k=...`)를 받아요. 페이지는 그 키를 기기에 저장해 두고,
DB 함수(`wishlist_list`, `wishlist_add`, `wishlist_delete`)가 매번 키를 확인해요.
키는 Supabase의 `private.access_keys` 테이블에만 있고 이 저장소에는 없어요.
테이블 직접 접근은 막혀 있고, 키를 끄려면 `revoked = true`로 바꾸면 돼요 (최대 300개, 수정 기능 없음).

Supabase 무료 플랜은 1주일간 활동이 없으면 프로젝트를 일시정지해요.
목록이 안 뜨면 Supabase 대시보드에서 프로젝트를 열고 Resume project를 누르세요.
