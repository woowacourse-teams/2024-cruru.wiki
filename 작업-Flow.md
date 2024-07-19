## Issue 생성

1. Github Issue에서 Task를 생성한다.
2. Template을 선택한다.
    1. 원하는 label에 해당하는 template이 없을 경우, settings에서 template을 생성한다.
    2. **label을 필수로 붙인다.**
3. Github Issue의 내용을 채우고, **요구사항 ID, 마일스톤과 project를 추가**하고, project 단계를 `할 일`로 설정한다.

### 작업 시작

1. Issue의 담당자를 지정한다.
2. 진행중으로 변경한다.
3. branch를 생성한다.
    1. branch 네임 컨벤션: 이슈 번호-요구사항 ID
4. 작업하고 커밋을 작성하고 push한다.

### 작업 완료 - PR

1. 생성된 Draft PR에 ready for review를 클릭한다.
    1. 이슈에 추가적인 작업이 필요한 경우, 작성 내용에 **이슈번호를 포함**한다.
    2. ex) close #12
2. 리뷰어를 지정한다.
3. 리뷰어가 Approve하면 PR작성자가 squash & merge한다.

---