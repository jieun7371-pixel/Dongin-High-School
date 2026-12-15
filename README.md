# 동인고등학교 바이브코딩 작품 전시관

## 폴더 구성
- `index.html`: 전시관 메인 화면
- `works.json`: 학생 번호별 작품 제목, 제작자, 소개, 실행 파일 경로
- `works/01` ~ `works/30`: 번호별 작품 파일을 넣는 폴더
- 각 폴더의 `.gitkeep`은 빈 폴더가 GitHub에 유지되도록 하는 파일입니다.

## 학생 작품 등록 방법
예를 들어 01번 학생의 작품을 등록할 때:

1. `works/01/` 폴더에 학생의 HTML 작품 파일을 올립니다.
2. 파일 이름을 `index.html`로 정하면 관리하기 쉽습니다.
3. 저장소의 `works.json` 파일에서 01번 항목을 찾아 아래처럼 수정합니다.

```json
{
  "number": "01",
  "title": "나의 첫 번째 작품",
  "creator": "홍길동",
  "description": "작품의 주제와 주요 기능을 소개합니다.",
  "file": "./works/01/index.html"
}
```

4. 저장(Commit)하면 GitHub Pages에 반영됩니다. 반영까지 잠시 시간이 걸릴 수 있습니다.

주의: `works.json`은 JSON 형식이므로 항목 사이의 쉼표와 큰따옴표를 지켜 주세요.
작품이 아직 없는 번호는 제목, 제작자, 소개, file 값을 모두 빈 문자열로 두면 메인 화면에 '작품 미등록'으로 표시됩니다.

## GitHub Pages 배포 방법
1. GitHub에서 새 저장소(repository)를 만듭니다.
2. 이 ZIP의 압축을 풀고 안에 있는 파일과 폴더를 저장소 최상위(root)에 업로드합니다.
3. 저장소의 **Settings → Pages**로 이동합니다.
4. **Build and deployment**에서 **Deploy from a branch**를 선택합니다.
5. Branch는 `main`, 폴더는 `/(root)`로 선택하고 **Save**를 누릅니다.
6. 잠시 후 Pages 화면에 표시되는 주소로 접속합니다.

## 중요한 점
- 이 프로젝트는 정적 웹사이트입니다. 별도 서버나 데이터베이스 없이 GitHub Pages에서 실행됩니다.
- HTML 작품 파일을 업로드한 뒤 `works.json`의 해당 번호 정보를 함께 수정해야 전시 카드에 작품 정보와 실행 링크가 나타납니다.
- 브라우저에서 `index.html` 파일을 직접 더블클릭해 열면 JSON 불러오기가 제한될 수 있습니다. GitHub Pages 주소에서 확인해 주세요.
