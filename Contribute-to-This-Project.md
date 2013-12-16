<이 프로젝트에 코드 기여하기>

안드로이드용 시온고등학교 애플리케이션 오픈소스 프로젝트는 누그든지 개발에 참여 가능한 프로젝트 입니다.
참고로 여러분들이 기여해 주신 코드들은 모두 이 프로젝트에 적용된 라이센스인 GNU GPL v3 이 적용됩니다.

※프로젝트에 기여 하시기 전, 아래 문서를 읽어 보시는 것을 권장 합니다.
http://rogerdudler.github.io/git-guide/index.ko.html

***

### 이 저장소 포크 하기
1. 먼저 본인의 GitHub 계정으로 로그인 하세요.(없으면 만드세요)
2. 지금 보고 계시는 이 페이지 상단의 "Fork" 버튼을 누르세요. 자동으로 저장소가 포크 됩니다.

### 로컬로 저장소 복제하기
1. 먼저 Git 클라이언트를 설치하세요.(사이트에서 다운받아 설치하세요 : http://git-scm.com/)
2. 설치 후, Git 명령어를 사용 가능한 콘솔창을 열으세요.
3. Git 초기 설정을 하지 않은 경우, 먼저 설정하세요(https://help.github.com/articles/set-up-git)
4. 이제 저장소를 복제합니다. 아래 명령어를 실행하세요.  
<pre>
$ ls <Windows의 경우에는 dir - 현제 디렉토리 내 폴더 확인>
$ git clone https://github.com/<본인의 GitHub 계정이름>/zionhs.git
$ cd zionhs (복제한 저장소 폴더로 접근)
$ git remote add upstream https://github.com/sukso96100/zionhs.git (코드 갱신을 위해 원래의 저장소 "upstream"으로 리모트 추가)
$ git fetch upstream (원래의 저장소에서 변경된 것들 받기)</pre>

5. 이제 소스코드를 수정하세요

### 수정한 코드를 원래의 소스코드 저장소에 기여하기.(Pull Request)
1. 먼저, 본인이 원래 저장소에서 포크하여 로컬로 복제한 저장소에서 소스코드 수정이 끝났으면, 포크한 저장소로 먼저 코드를 넣으세요.
<pre>
$ git add -A (모든 변경 사항을 index 영역에 추가합니다)
$ git commit -m "확정된 변경사항에 대한 설명" (index 영역에 있는 변경사항들을 확정 시킵니다.)
$ git push (포크한 저장소로 변경사항을 업로드 합니다)
</pre>
2. 이 저장소 페이지 우측에서 "Pull Request"를 누르세요
3. "New Pull Request"버튼을 눌러 본본인이 기여할 코드를 선택하고, Pull Request 를 마치세요.
4. 이 저장소를 관리하는 사람이 요청하신 Pull Request를 확인하고, 문제 없는 코드인 경우 이를 승인하고, 원래 저장소에 기여해주신 코드를 병합 합니다.
5. 이로써 코드가 프로젝트에 기여 되었습니다. 기여해 주셔서 감사합니다!