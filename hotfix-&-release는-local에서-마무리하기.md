**hotfix, release는 local에서 마무리 후 바로 push 한다.**

레포지토리의 `Settings`에 아래 체크박스가 있습니다. 체크해 주시면, 모든 `pull request merge`에 대해 자동으로 브랜치가 삭제됩니다. 

<img src="https://github.com/KEEPER31337/Homepage-Back-R2/assets/92802207/7bbed79b-fab1-46d0-b19c-09be2628881d" alt="이미지" style="max-width: 500px; max-height: 500px;">


**따라서 현재 프로젝트는 `pull request`를 `merge`하면 자동으로 브랜치가 삭제되고 있습니다.**

위에서 `pull request`를 할 때 자동으로 branch가 지워지게 설정을 해 두었습니다. 따라서 `hotfix`나 `release`같은 경우 반드시 `pull request` 방식이 아닌 `local`에서 `merge` 후 `push` 하는 방식을 사용하셔야 합니다.