> 아래 내용은 예시입니다. 조에서 토의해 팀 규칙으로 고쳐 쓰세요. 
표기법은 무엇을 고르든 괜찮지만, 조 안에서는 하나로 통일합니다.
다 작성 후에는 CONTRIBUTING.md 파일로 만들어 github에 올립니다.
> 

<aside>
<img src="/icons/following_gray.svg" alt="/icons/following_gray.svg" width="40px" />

**PR 규칙**

> 저장소의 `.github/pull_request_template.md`에 넣어두면 PR을 열 때 자동으로 채워집니다.
> 
1. 본문 템플릿의 항목을 채웁니다
2. 관련 이슈가 있으면 본문에 Closes #<번호> 를 기재합니다
3. 병합 전에 조원 1명 이상의 리뷰를 받습니다
    - [ ]  리뷰어 수 :
    - [ ]  리뷰 응답 기한 :
4. 본인이 올린 PR을 본인이 병합하지 않습니다
5. 리뷰 요청을 받으면 정해진 시간 안에 확인합니다
6. 병합 방식은 Merge / Squash / Rebase 중 하나로 통일합니다
    - [ ]  Merge
    - [ ]  Squash
    - [ ]  Rebase
7. 병합이 끝나면 작업 브랜치를 삭제합니다

> pull_request_template.md 예시
> 
> 
> ```markdown
> ## 작업 내용
> 
> ## 관련 이슈
> Closes #
> 
> ## 확인 사항
> - [ ] 로컬에서 실행을 확인했습니다
> - [ ] 올리면 안 되는 파일이 포함되지 않았습니다
> 
> ## 리뷰 요청 사항
> 
> ```
> 
</aside>

<aside>
<img src="/icons/drafts_gray.svg" alt="/icons/drafts_gray.svg" width="40px" />

**이슈 규칙**

- 이슈 제목
    
    ```yaml
    <타입> <작업 내용>
    ```
    
- 예시
    
    ```yaml
    feat 로그인 폼 추가
    ```
    
- 작성 규칙
    
    
    | 선행 | 새 작업은 이슈를 먼저 만들고, 그 이슈 번호로 브랜치를 만든다. |
    | --- | --- |
    | 단위 | 하나의 이슈에는 하나의 작업만 담는다. |
    | 분류 | 라벨과 담당자를 지정하고 Projects 보드에 올린다. |
    | 종료 | 이슈는 직접 닫지 않고 PR 병합으로 닫는다. |
    | … |  |

> task.md 예시
> 
> 
> ```markdown
> ---
> name: 'New Feature or Request '
> about: 새 기능 또는 요구사항 추가 시 작성
> title: "[F/R]"
> labels: enhancement
> assignees: ''
> 
> ---
> 
> ### 작성자
> 
> ### 새 기능(or 요구사항)
> 
> ### 기능(or 요구사항) 설명
> 
> ### 필요한 이유
> ```
> 
</aside>

<aside>
<img src="/icons/branch-create_gray.svg" alt="/icons/branch-create_gray.svg" width="40px" />

**브랜치 규칙**

- 브랜치 이름
    
    ```yaml
    <Prefix>/<작업내용>
    ```
    
- 예시
    
    ```yaml
    feat/12-login-form
    ```
    
- Prefix
    
    
    | feat/ | 새로운 기능에 대한 브랜치 |
    | --- | --- |
    | fix/ | 버그 수정에 대한 브랜치 |
    | docs/ | 문서 수정에 대한 브랜치 |
    | chore/ | 설정 / 정리에 대한 브랜치 |
    | ... |  |
- 작업 내용
    
    
    | number- | 이슈에서 시작하는 작업은 브랜치 이름 앞에 이슈 번호를 넣는다. 브랜치 이름에는 #를 쓰지 않는다. |
    | --- | --- |
    | 명사-동사 | 기능을 작성할 때에는 명사와 동사를 -로 연결한다. |
    | 소문자 | 영문 소문자와 - 만 쓴다. 공백, 한글, 대괄호는 쓰지 않는다. |
    | … |  |
- 기준 브랜치
    - 작업 브랜치는 `main`에서 분기하고, 병합이 끝나면 삭제합니다
- 브랜치 보호 규칙
    
    > 저장소 Settings의 Branch protection에서 설정합니다.
    > 
    - `main`에 직접 push하지 않고 PR로만 병합합니다
    - 병합에 필요한 승인 수를 정합니다
    - 리뷰 후 새 커밋이 올라오면 승인을 초기화할지 정합니다
</aside>

<aside>
<img src="/icons/drafts_gray.svg" alt="/icons/drafts_gray.svg" width="40px" />

**커밋 규칙**

- 커밋 메시지
    
    ```yaml
    <타입>: <작업 내용>
    ```
    
- 예시
    
    ```yaml
    feat: 로그인 폼 추가
    ```
    
- 타입
    
    타입 표기는 `feat:` / `[Feat]` / `feat -` 처럼 여러 방식이 있습니다. 
    하나를 골라 조 전체가 같은 표기를 씁니다
    
    | feat | 새로운 기능에 대한 커밋 |
    | --- | --- |
    | fix | 버그 수정에 대한 커밋 |
    | docs | 문서 수정에 대한 커밋 |
    | chore | 설정 / 정리에 대한 커밋 |
    | refactor | 기능 변화 없는 코드 구조 개선에 대한 커밋 |
    | ... |  |
- 작업 내용
    
    
    | 길이 | 제목은 50자 이내로 쓰고 끝에 마침표를 붙이지 않는다. |
    | --- | --- |
    | 단위 | 하나의 커밋에는 하나의 작업만 담는다. |
    | 이슈 | 관련 이슈가 있으면 본문에 #번호를 적는다. |
    | 언어 | 한글과 영어 중 하나로 통일한다. |
    | … |  |
</aside>

<aside>
<img src="/icons/cloud-no_gray.svg" alt="/icons/cloud-no_gray.svg" width="40px" />

**`gitignore` 에 넣을 항목**

> 이 검사는 예시이며, 실제로는 자격증명이 담긴 설정 파일이 대상입니다
> 
- 자격증명 : 비밀번호, 토큰, 키 파일, `.env`
- 빌드 결과물 : `build/`, `out/`, `target/`
- IDE 개인 설정 : `.idea/`, `.vscode/`
- 로컬 로그, 임시 파일, 대용량 데이터

위 항목은 첫 커밋 전에 `.gitignore`에 등록합니다.

이미 push한 자격증명은 파일을 지워도 커밋 기록에 남습니다. 해당 키를 폐기하고 새로 발급한 뒤, 조원과 강사에게 바로 알립니다.

</aside>
