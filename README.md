# 12월 호치민 위시리스트

친구와 함께 보고, 추가·삭제하는 호치민 가게 목록 페이지.

- `public/index.html`: 페이지 전체 (Render 정적 사이트로 배포, 게시 폴더 `public`)
- `public/supabase.js`: Supabase 브라우저 라이브러리 (@supabase/supabase-js 2.120.0 UMD 빌드, 그대로 포함)
- 데이터: Supabase 프로젝트 `hochiminh-wishlist`의 `places` 테이블 (트레이딩봇 DB와 별개)

접근 방식: 공용 링크 하나(`#k=...`)를 같이 써요. 링크를 연 브라우저마다 무작위 기기 ID를 만들어 저장하고,
DB 함수(`wishlist_list`, `wishlist_add`, `wishlist_delete`)가 매번 링크 키와 기기 ID를 확인해요.
한 링크로 등록할 수 있는 브라우저는 `private.access_keys.max_devices`(기본 5개)까지예요.
등록된 기기는 `private.devices`에 있고, 지우면 그 칸이 비어요. 키는 저장소에 없어요.
테이블 직접 접근은 막혀 있어요 (최대 300개, 수정 기능 없음).

Supabase 무료 플랜은 1주일간 활동이 없으면 프로젝트를 일시정지해요.
목록이 안 뜨면 Supabase 대시보드에서 프로젝트를 열고 Resume project를 누르세요.
