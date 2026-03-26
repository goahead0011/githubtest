# Simple Intro Webpage

간단한 자기소개 웹페이지입니다.

## 로컬에서 보기

브라우저로 `index.html`을 열면 됩니다.

## GitHub Pages 배포

1. GitHub에 빈 저장소를 생성합니다.
2. 아래 명령으로 코드 업로드:

```bash
git init
git add .
git commit -m "feat: add intro webpage"
git branch -M main
git remote add origin https://github.com/<your-id>/<repo>.git
git push -u origin main
```

3. GitHub 저장소 `Settings > Pages`에서:
- `Source`: Deploy from a branch
- `Branch`: `main` / `/ (root)`

저장 후 잠시 기다리면 `https://<your-id>.github.io/<repo>/`에서 확인할 수 있습니다.
