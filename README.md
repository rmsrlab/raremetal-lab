# 희소금속 정·제련 연구실 홈페이지

GitHub Pages로 공개하는 정적 웹사이트입니다. 별도 프로그램 설치 없이 GitHub 웹 화면에서 바로 고칠 수 있습니다.

## 파일 구성

| 파일 | 메뉴 |
|---|---|
| `index.html` | Home (첫 화면, 학생 모집, 연락처) |
| `research.html` | Research (연구분야, 대표 연구 성과) |
| `member.html` | Member (PI, Members, Alumni) |
| `publication.html` | Publication (논문, 특허) |
| `project.html` | Project (수행 과제, 완료 과제, 기술이전) |
| `board.html` | Board (Notice, Gallery) |
| `images/` | 사진·그림 파일 |

상단 메뉴는 6개 파일에 똑같이 들어 있습니다. 메뉴를 바꾸면 6개 파일 모두 고쳐야 합니다.

## 내용 고치는 법 (웹 브라우저에서)

1. GitHub 저장소에서 고칠 파일(예: `publication.html`)을 누릅니다.
2. 오른쪽 위 연필 아이콘(Edit)을 누릅니다.
3. `Ctrl + F`로 고칠 문구를 찾아 수정합니다.
4. 오른쪽 위 **Commit changes** → 다시 **Commit changes**를 누릅니다.
5. 1~2분 뒤 홈페이지에 반영됩니다. (안 보이면 새로고침: `Ctrl + F5`)

### 자주 하는 작업

- **논문 추가:** `publication.html`에서 같은 연도의 `<li ...> ... </li>` 한 덩어리를 복사해 바로 아래에 붙여넣고 제목·저자·저널만 바꿉니다. PI 이름은 `<strong style="color: #1B1F24">J. H. Shin</strong>`처럼 감싸면 굵게 나옵니다.
- **공지 추가:** `board.html`의 Notice 표에서 `<tr ...> ... </tr>` 한 줄을 복사해 붙여넣고 제목·날짜를 바꿉니다.
- **사진 넣기:**
  1. 저장소의 `images` 폴더 → **Add file → Upload files**로 사진을 올립니다. (파일 이름은 영문·숫자로, 예: `pi-park.jpg`)
  2. 해당 HTML 파일에서 `class="photo-slot"`이 붙은 회색 칸 `<div ...>사진</div>`을 찾아 아래처럼 바꿉니다.

     ```html
     <img src="images/pi-park.jpg" alt="박경태" style="width: 100%; aspect-ratio: 3 / 4; object-fit: cover; display: block">
     ```

수정이 어렵거나 많을 때는 바꿀 내용을 Claude에게 말하면, 고친 파일을 만들어 받을 수 있습니다. 그 파일을 저장소에 다시 올리면(같은 이름으로 Upload files) 됩니다.
