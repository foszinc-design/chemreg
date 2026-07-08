# 공개 페이지 게시 절차 (KIM 실행 — 대외 게시)

목표: `https://foszinc-design.github.io/chemreg/` 실 URL 확보 → data.go.kr 운영계정 폼의
서비스 URL·대표이미지·서비스 개시일을 채운다.

## 1) 새 PUBLIC repo 생성 + 페이지 push (PowerShell, 이 폴더에서)
```powershell
cd F:\About_AI\40_pipelines\ChemReg\07_Scripts\p2_kosha\public_page
gh repo create foszinc-design/chemreg --public --source . --remote origin --push `
  --description "화학물질 수입규제 자동판정 엔진 (KOSHA MSDS·GHS 교차조회)"
```
(위 한 줄이 repo 생성 + 현재 폴더 커밋 + push 를 모두 처리합니다. 최초 1회 `git init`이 필요하면
`git init; git add .; git commit -m "chemreg intro page"` 후 다시 실행.)

## 2) GitHub Pages 켜기
```powershell
gh api -X POST repos/foszinc-design/chemreg/pages -f "source[branch]=main" -f "source[path]=/"
```
1~2분 뒤 `https://foszinc-design.github.io/chemreg/` 접속 확인.

## 3) data.go.kr 운영계정 폼에 기재
- 서비스 URL: `https://foszinc-design.github.io/chemreg/`
- 대표 이미지(썸네일): 이 폴더의 `thumbnail.png` (248×93, PNG) 업로드
- 서비스 개시일: Pages 켠 날짜(오늘)
- 나머지 필드: `활용사례_draft_15157612.md` 값 그대로

⚠️ TG repo는 쓰지 마세요(private + ulam 내부로그). 반드시 위 새 public repo를 사용하세요.
