## Branch 이름
- 기능구현: `main` 브랜치에서 `feature-jisu/request_delete`
- 버그수정: `main` 브랜치에서 `bugfix-jisu/request_add/button`

## Commit 컨벤션
- 기능단위로 커밋
- PR도 커밋 기준으로 올리기

![image](https://github.com/KiaraL2/GitTest/assets/127313503/02b141aa-b3e1-4a2b-90e3-292f6e4925e5)
```bash
feat: 로그인 기능 구현

# 선택사항
로그인 시 JWT 발급

# 선택사항
Resolves: #111
Ref: #122
related to: #30, #50
```
```text
# feat: 새로운 기능 추가
# fix: 버그 수정
# docs: 문서 수정
# style: 코드 포맷팅, 세미콜론 누락, 코드 변경이 없는 경우
# refactor: 코드 리팩토링
# test: 테스트 코드, 리팩토링 테스트 코드 추가
# chore: 빌드 업무 수정, 패키지 매니저 수정, production code와 무관한 부분들 (.gitignore, build.gradle 같은)
# comment: 주석 추가 및 변경
# remove: 파일, 폴더 삭제
# rename: 파일, 폴더명 수정
-------------------------------------------------------------------------------------------------------------
# 영어로 Subject 작성 시
# Add : 추가
# Remove : 삭제
# Simplify : 단순화
# Update : 보완
# Implement : 구현
# Prevent : 방지
# Move : 이동
# Rename : 이름 변경
```
> Commit 템플릿 설정 방법<br>
git bash 실행<br>
```bash
git config --global commit.template .gitmessage.txt
```
<br><br><br><br>
## Labels 양식
![image](https://github.com/KiaraL2/GitTest/assets/127313503/ccfe9eb5-266d-4d9e-877d-4b078ee3ee8e)
```json
[
    {
        "name": "⚙ Setting",
        "color": "e3dede",
        "description": "개발 환경 세팅"
    },
    {
        "name": "✨ Feature",
        "color": "a2eeef",
        "description": "기능 개발"
    },
    {
        "name": "🌏 Deploy",
        "color": "C2E0C6",
        "description": "배포 관련"
    },
    {
        "name": "🎨 Html&css",
        "color": "FEF2C0",
        "description": "마크업 & 스타일링"
    },
    {
        "name": "🐞 BugFix",
        "color": "d73a4a",
        "description": "Something isn't working"
    },
    {
        "name": "💻 CrossBrowsing",
        "color": "C5DEF5",
        "description": "브라우저 호환성"
    },
    {
        "name": "📃 Docs",
        "color": "1D76DB",
        "description": "문서 작성 및 수정 (README.md 등)"
    },
    {
        "name": "📬 API",
        "color": "D4C5F9",
        "description": "서버 API 통신"
    },
    {
        "name": "🔨 Refactor",
        "color": "f29a4e",
        "description": "코드 리팩토링"
    },
    {
        "name": "🙋‍♂️ Question",
        "color": "9ED447",
        "description": "Further information is requested"
    },
    {
        "name": "🥰 Accessibility",
        "color": "facfcf",
        "description": "웹접근성 관련"
    }
]
```
> labels.json 설정 방법<br>
```bash
npx github-label-sync --access-token [token] --labels labels.json KiaraL2/GitTest
```