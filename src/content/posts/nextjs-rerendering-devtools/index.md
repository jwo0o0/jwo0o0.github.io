---
title: "Next.js 개발자 도구로 리렌더링 요소 쉽게 감지하기"
description: "크롬 개발자 도구의 Rendering 패널로 리렌더링을 확인하는 방법"
pubDatetime: 2024-11-28T14:22:27+09:00
tags:
  - "Next.js 개발 도구"
  - "Next.js 리렌더링"
  - "next.js"
---

프론트엔드를 개발하면서 컴포넌트 리렌더링이 촉발되어 브라우저가 요소를 repaint하는 것을 확인해야 할 때가 있다.

React의 경우 [React Developer Tools](https://chromewebstore.google.com/detail/react-developer-tools/fmkadmapgofadopljbjfkapdkoienihi?hl=en)를 사용하면 쉽게 확인할 수 있다.

Next.js를 사용하는 경우 크롬 개발자 도구를 사용해서 아래와 같은 방식으로 간편하게 리렌더링을 확인할 수 있다.

1. 크롬 개발자 도구 열기 (_ctrl + shift + I_ on Linux/Window, _cmd + shift + I_ on Mac)

2. 오른쪽 상단의 점 세개 클릭 → **More tools** - **Rendering** 클릭

3. 원하는 항목을 선택하고 렌더링 확인

![](https://velog.velcdn.com/images/jwo0o0/post/3d065926-4992-414d-9144-48963ac675a7/image.png)

![](https://velog.velcdn.com/images/jwo0o0/post/ee42c70a-f770-4e22-8acd-4edc8b6f20c8/image.png)

![](https://velog.velcdn.com/images/jwo0o0/post/70297def-02ed-46e6-bb07-75deaa0e37cc/image.png)

![](https://velog.velcdn.com/images/jwo0o0/post/33afa206-f666-4a2b-b3ed-ebabf86aee58/image.gif)

크롬 개발자 도구가 생각보다 무궁무진한 기능을 지원하는 것 같아서 필요할 때마다 하나씩 익혀가며 사용해봐야겠다.

참고 출처: [How to easily detect which component is re-rendering too often (without installing additional tools)](https://dev.to/domizajac/how-to-easily-detect-which-component-is-re-rendering-too-often-without-installing-additional-tools-b93)
