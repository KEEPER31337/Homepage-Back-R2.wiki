> 개인 레포지토리로 가져와서 작업 다 한다음에 `develop` 브랜치를 **Organization**에 `pull request` 하면 되는거 아닌가?
> 

하지만 `git-flow` 방법론을 사용하기 때문에 두번의 `merge`가 일어날 수 있습니다. 또한, 위에서 말씀드린 대로 한번 `develop`브랜치에 `merge`시켜 버리면 코드 리뷰 후에 수정이 번거로워 질 수 있습니다.

<details>
<summary>예시</summary>
<div markdown="1">

아래는 어떤 레포지토리에서 가져온 여러번의 `merge`가 일어난 경우 commit 내역입니다.
    
굉장히 커밋 내역이 길어진다는 것을 볼 수 있습니다. 직접 시행해보겠습니다.

<img src="https://github.com/KEEPER31337/Homepage-Back-R2/assets/92802207/0de9956d-90bc-4526-824d-d6233cb142d0" alt="이미지" width="500" height="500">

하나의 기능 마무리에 대해 `merge`가 두번 일어났습니다. 위 예시에선 한번만 일어났음에도 저정도인데, 모든 기능들이 `merge commit 내역`을 두번 씩 낸다면 보기 힘들 수 있습니다.
    
![image](https://github.com/KEEPER31337/Homepage-Back-R2/assets/92802207/8152bc19-6435-4dde-a453-086395fa1385)

</div>
</details>

따라서, **레포지토리를 `fork`하지 않고 `Organization Repository`를 바로 `clone` 받아서 쓰는 방법을 채택하고 있습니다.**