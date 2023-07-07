### 개요

- git-flow는 개발자들의 표준에 가까운 **방법론**입니다.
- 즉, git-flow가 git의 기능은 아니라는 뜻입니다.

### git-flow의 5개 브랜치

- **master**: 실제 제품을 배포하는 브랜치입니다.
- **develop**: 개발 브랜치로 이곳에 feature 브랜치들을 Merge합니다.
- feature: 단위 기능을 개발하는 브랜치로 완성되면 develop에 합칩니다.
- release: 배포를 위해 master 브랜치로 보내기 전에 마지막 품질검사를 하기 위한 브랜치입니다.
- hotfix: master 브랜치에 배포를 했는데 문제가 생겼을 경우, 급하게 수정하는 브랜치입니다.

### Git-Flow 이미지로 이해하기

<img src="https://github.com/KEEPER31337/Homepage-Back-R2/assets/92802207/3ca9dcc0-0021-48c8-b49e-b8812df50889" alt="이미지" width="500" height="500">

- 일단 **master** 브랜치에서 시작을 합니다.
- 동일한 브랜치를 **develop**에도 생성을 합니다. 개발자들은 이 **develop** 브랜치에서 개발을 진행합니다.
- 개발을 진행하다가 회원가입, 장바구니 등의 기능 구현이 필요할 경우 A개발자는 **develop** 브랜치에서 feature 브랜치를 하나 생성해서 회원가입 기능을 구현하고 B개발자도 **develop** 브랜치에서 feature 브랜치를 하나 생성해서 장바구니 기능을 구현합니다.
- 완료된 feature 브랜치는 검토를 거쳐 다시 **develop** 브랜치에 합칩니다. (Merge 합니다.)
- 이제 모든 기능이 완료되면 **develop** 브랜치를 release 브랜치로 만듭니다. 그리고 QA(품질검사)를 하면서 보완점을 보완하고 버그를 픽스합니다.
- 모든 것이 완료되면 이제 release 브랜치를 **master** 브랜치와 **develop** 브랜치로 보냅니다. **master** 브랜치에서 버전추가를 위해 태그를 하나 생성하고 배포를 합니다.
- 배포를 했는데 미처 발견하지 못한 버그가 있을 경우 hotfixes 브랜치를 만들어 긴급 수정 후 태그를 생성하고 바로 수정 배포를 합니다.