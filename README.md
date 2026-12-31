# jwo0o0.log

[AstroPaper](https://github.com/satnaing/astro-paper) 테마로 만든 블로그입니다.

## 글쓰기

- 브라우저: https://jwo0o0.github.io/admin/ (GitHub 토큰으로 로그인. 이 저장소의 Contents, Pull requests 읽기·쓰기 권한)
- 로컬: `src/content/posts/<영문-주소>/index.md`

## 로컬 실행

```sh
pnpm install
pnpm dev
pnpm build
```

## 배포

`main`에 push하면 GitHub Actions가 배포합니다. Settings → Pages → Source를 **GitHub Actions**로 설정해야 합니다.

## 설정

- 사이트 정보: `astro-paper.config.ts`
- 색상: `src/styles/theme.css`
