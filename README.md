# 그림데이 홈페이지 (Cloudflare 배포용)

## 들어 있는 것
- public/index.html : 홈페이지 한 장 (시안을 일반 HTML로 바꾼 것)
- public/images/ : 사진 24장 (그림데이 폴더, 네이버 플레이스 업체 사진, 재료 사진, 대표 사진)
- public/grimday-profile.pdf : 강사 프로필 PDF
- public/_headers : 사진 캐시 설정
- wrangler.jsonc : Cloudflare Workers 설정

## 가장 쉬운 방법 (코드 없이, Cloudflare Pages 직접 업로드)
1. dash.cloudflare.com 로그인 → 왼쪽 메뉴 Workers & Pages
2. Create application(애플리케이션 만들기) → Pages 탭 → Use direct upload(직접 업로드)
3. 프로젝트 이름 grimday 입력 → Create project
4. grimday-upload.zip 을 끌어다 놓기 (또는 public 폴더를 통째로)
5. Deploy site → 주소 grimday.pages.dev 로 열림
수정본을 올릴 때는 같은 프로젝트 → Create deployment(새 배포) → 새 파일 끌어다 놓기

## 명령어로 올리는 방법
이 폴더에서:
    npx wrangler login
    npx wrangler deploy

## 내 도메인 연결
Pages로 올렸다면: 프로젝트 → Custom domains → Set up a domain → 도메인 입력 → Continue
(명령어로 Worker로 올렸다면: Worker → Settings → Domains & Routes → Add → Custom Domain)

## 참고
- 강사 프로필 PDF는 public/grimday-profile.pdf 입니다. 새 버전이 생기면 같은 이름으로 바꿔 넣으세요.

## 재료 사진 출처 (Unsplash 무료 라이선스, 출처 표기 의무 없음)
- 연필: Paolo Gregotti — https://unsplash.com/photos/ySc9kFw3uAk
- 색연필: Kelli Tungay — https://unsplash.com/photos/2LJ4rqK2qfU
- 아크릴: Matthias Heyde — https://unsplash.com/photos/DVv2SCjkr-s
- 수채화: Kseniya Lapteva — https://unsplash.com/photos/jQcR8gEbgvg
- 펜화: tofayel ahmed — https://unsplash.com/photos/2j8nnYUttmw
- 오일파스텔: Marina Yalanska — https://unsplash.com/photos/lnZnOqW6a_I
대표 사진은 coherence-p.com 프로필 사진입니다.
화실에서 직접 찍은 재료 사진이 생기면 public/images/mat_*.jpg 를 같은 이름으로 바꿔 넣으면 됩니다.

## 자동 배포

이 저장소의 main 브랜치에 올리면 Cloudflare Worker `grimday`에 자동으로 배포됩니다.
