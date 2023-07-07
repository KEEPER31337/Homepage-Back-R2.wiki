**주의) 해당 작업은 모두 Fork하지 않은 원본 repository에서 진행하였습니다!**
        
아래 이미지와 같이 기능 마무리를 local에서 진행할 수 있습니다.

<img src = "https://github.com/KEEPER31337/Homepage-Back-R2/assets/92802207/38f20c07-be84-4969-9905-ace762ef1677" width="50%" height="50%">

하지만 local에서 기능 마무리를 하고 `develop` 브랜치를 `push`하면,

<img src = "https://github.com/KEEPER31337/Homepage-Back-R2/assets/92802207/10a504eb-0d1f-400a-b743-b11826f4f7c5" width="50%" height="50%">

코드리뷰할 틈도 없이 `pull request`를 할 틈도 없이 `origin develop`에 코드가 merge 됩니다.

코드리뷰 후에, 코드에 문제가 없다면 `develop` 브랜치로 `merge` 하길 원합니다. 위와 같은 방식으론 `merge`후에 개발 내용에 문제가 있어도 되돌리기도 어렵습니다.