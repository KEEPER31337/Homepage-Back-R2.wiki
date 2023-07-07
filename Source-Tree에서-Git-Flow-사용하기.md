## 1. 계정 인증

<img src = "https://github.com/KEEPER31337/Homepage-Back-R2/assets/92802207/4aad59ea-64ad-45dc-a3c7-c20b0f17d997" width="50%" height="50%">

상단의 도구→옵션→인증으로 들어가 계정 추가 합니다.

## 2. clone받기

<img src = "https://github.com/KEEPER31337/Homepage-Back-R2/assets/92802207/6fed9183-0219-40d9-98b2-a4242ab8749a" width="50%" height="50%">

깃헙 레포에서 code 버튼을 눌러 링크 복사하고 git clone 받아줍니다.

## 3. source tree 열기

1. 왼쪽상단 **[Sourcetree]** → **[설정]**에 들어갑니다.

   <img src = "https://github.com/KEEPER31337/Homepage-Back-R2/assets/92802207/4fa4aa49-3252-4e7f-b6b9-fefe4725a55f" width="50%" height="50%">
    
2. **[추가...]**를 클릭하고 아래 그림과같이 설정해주면 됩니다.

   <img src = "https://github.com/KEEPER31337/Homepage-Back-R2/assets/92802207/72b483cc-f42e-4df8-8c89-0f8abb1899aa" width="50%" height="50%">
    
3. 왼쪽 상단에 **[창]** → **[원격 제공 저장소 보기]** → **[본인이 설정한 repository]**를 눌러줍니다.

   <img src = "https://github.com/KEEPER31337/Homepage-Back-R2/assets/92802207/2f2471da-b1d2-4630-8c14-20124da60dad" width="50%" height="50%">
   
## 4. sourcetree에서 git-flow 열기

### Feature

1. 먼저 클론 후 뜨는 창에서 git flow를 초기화 합니다.

- mac :  `cmd` + `option` + `F` 

- window : `alt` + `shift` + `f` 를 누르면 git-flow를 열 수 있습니다.

  <img src = "https://github.com/KEEPER31337/Homepage-Back-R2/assets/92802207/1a1deafd-d6e1-4e9a-be58-31a7cbf72ee1" width="50%" height="50%">

- 만약 제품 브랜치의 이름이 다른 이름이라면(ex. main) 이름을 main으로 바꿔야 합니다.

- 만약 clone 받은 후 master(혹은 main) 브랜치에 checkout 한 적 없다면, checkout 해야 오류가 안뜹니다.

2. feature 브랜치를 만들어보겠습니다. 똑같이 위 단축키를 누르면 새 기능 시작을 만들 수 있습니다. 원하는 기능 이름을 넣고 **[확인]**을 눌러줍시다.

   <img src = "https://github.com/KEEPER31337/Homepage-Back-R2/assets/92802207/fa0b9f1b-2e2b-4d4c-b748-78ddba90fd08" width="50%" height="50%">

   <img src = "https://github.com/KEEPER31337/Homepage-Back-R2/assets/92802207/594f61d4-d406-4d88-a38c-a5348bd3e268" width="50%" height="50%">
    
3. 기능을 시작하고 README.md 파일을 수정해서 커밋해보겠습니다.
다음과 같이 변경되었습니다.

   <img src = "https://github.com/KEEPER31337/Homepage-Back-R2/assets/92802207/2ef543f9-3a73-474e-9806-5cfe12c04159" width="50%" height="50%">
    
4. 기능 마무리를 할 수 있지만, 저희 프로젝트에서 기능 마무리는 local에서 하지 않습니다.

- [feature 기능 마무리를 local에서 하지 않아야 하는 이유](https://github.com/KEEPER31337/Homepage-Back-R2/wiki/feature-%EA%B8%B0%EB%8A%A5-%EB%A7%88%EB%AC%B4%EB%A6%AC%EB%A5%BC-local%EC%97%90%EC%84%9C-%ED%95%98%EC%A7%80-%EC%95%8A%EC%95%84%EC%95%BC-%ED%95%98%EB%8A%94-%EC%9D%B4%EC%9C%A0) 참고해주세요.

5. 따라서 그 다음 절차로 개발이 끝난 feature branch를 push 합니다.

   <img src = "https://github.com/KEEPER31337/Homepage-Back-R2/assets/92802207/2eae41ff-baf9-4a24-9396-0ceb84df4285" width="50%" height="50%">
    
   `push` 후에 레포지토리의 `Pull Requests`에 들어가서 확인을 해보면

   <img src = "https://github.com/KEEPER31337/Homepage-Back-R2/assets/92802207/dda7b8d9-66dc-4ab3-ac51-ba7a647f7862" width="50%" height="50%">
    
   위와 같이 작성한 기능이 `Pull Request` 할 수 있는 창에 뜨는 것을 확인 할 수 있습니다.
    
   그럼 `feature`를 아래와 같이 `develop`브랜치에 `merge`하기 위해 `pull request`를 생성합니다.
    
- **주의) base는 develop으로 바꿔주셔야 합니다!**

  <img src = "https://github.com/KEEPER31337/Homepage-Back-R2/assets/92802207/0c671b3f-8804-4035-9122-d049d7c511f2" width="50%" height="50%">
    
   그럼 정상적으로 `pull request`가 등록되고 아래와 같이 코드리뷰를 진행할 수 있습니다.

   <img src = "https://github.com/KEEPER31337/Homepage-Back-R2/assets/92802207/7df671c0-07c5-49c1-8f6c-bfbe61d6b8e5" width="50%" height="50%">
    
   또한, 코드 리뷰 과정에서 문제가 생겼을 경우 `merge`하지 않고 `pull request`를 `close`한 다음에 자연스럽게 다시 `local`에서 수정 후에 `pull request`를 하면 됩니다.

   <img src = "https://github.com/KEEPER31337/Homepage-Back-R2/assets/92802207/25716ca6-a0d2-473d-a337-273c66914d50" width="50%" height="50%">

### Release

1. Feature와 같은 방식으로 **`cmd` + `option` + `F`** 를 눌러서 새 릴리즈 시작을 해줍시다.

2. 버전을 설정하면 다음과 같이 `release` 브랜치가 생기게 됩니다.

   <img src = "https://github.com/KEEPER31337/Homepage-Back-R2/assets/92802207/b1810034-b7a9-46fd-9462-1e6948486b94" width="50%" height="50%">

3. **`cmd` + `option` + `F`** 를 눌러서 현재작업을 완료해보겠습니다.

   <img src = "https://github.com/KEEPER31337/Homepage-Back-R2/assets/92802207/1ddf335a-04ce-49dd-a2df-092955ef488c" width="50%" height="50%">
    
4. 버전이 태그로 생기고, master 브랜치가 올라온 것을 볼 수 있습니다. 또한 develop 브랜치 역시 새로 생겨났음을 확인할 수 있습니다.

[출처]: https://uxgjs.tistory.com/183