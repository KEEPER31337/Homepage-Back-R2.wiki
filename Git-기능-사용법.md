터미널 & 인텔리제이 & 소스트리 3가지 방법을 모두 설명드리겠습니다. 각자 편하신 방법을 선택하시면 됩니다. (소스트리 같은 GUI를 사용하시는 것을 권장드립니다.)

## branch 생성하기

### 1. 터미널로 생성하기

```
git branch 브랜치이름
```

<img src = "https://github.com/KEEPER31337/Homepage-Back-R2/assets/92802207/6ebcbdaa-038e-483f-ad88-ab86278dfd7b" width="50%" height="50%">

인텔리제이 왼쪽 하단을 보시면 Terminal 칸이 있습니다. 터미널을 열 수 있고 명령어를 칠 수 있습니다!

```
git branch
```

<img src = "https://github.com/KEEPER31337/Homepage-Back-R2/assets/92802207/152c723b-16d3-4c34-8914-5a12271c03d8" width="50%" height="50%">

위 명령어를 입력하면, 현재 존재하는 branch 목록을 볼 수 있습니다. main과 방금 만든 mybranch 브랜치 두 개가 있습니다.

```
git checkout 브랜치이름
```

위 명령어를 치면, `브랜치이름` 으로 이동할 수 있습니다.

### 2. 인텔리제이로 생성하기

<img src = "https://github.com/KEEPER31337/Homepage-Back-R2/assets/92802207/205f36d5-77a1-48c6-9918-7f07dea9360f" width="50%" height="50%">

인텔리제이 오른쪽 하단을 보시면 브랜치 아이콘이 있고, 현재 브랜치(main) 이름이 보입니다.

<img src = "https://github.com/KEEPER31337/Homepage-Back-R2/assets/92802207/ab59bb00-9b4e-4bce-89da-94f4fe35813e" width="50%" height="50%">

<img src = "https://github.com/KEEPER31337/Homepage-Back-R2/assets/92802207/89792158-cfef-41b8-a929-c105640aeab5" width="50%" height="50%">

다시 브랜치 아이콘을 눌러보면, 브랜치 목록을 확인할 수 있고, 눌러서 checkout도 가능합니다.

<img src = "https://github.com/KEEPER31337/Homepage-Back-R2/assets/92802207/8e2ebda0-b477-423f-90e0-f5e103c1939b" width="50%" height="50%">

### 3. 소스트리로 생성하기

우선 소스트리를 설치하시고, 로그인 등 가입 절차를 진행해주세요!

<img src = "https://github.com/KEEPER31337/Homepage-Back-R2/assets/92802207/3738ffc9-0393-472d-8626-33fcdbd935ef" width="50%" height="50%">

왼쪽의 브랜치에서 우클릭하여 New Branch를 해줍니다.

<img src = "https://github.com/KEEPER31337/Homepage-Back-R2/assets/92802207/cece0765-a4e0-4508-b41b-93eaac18e73d" width="50%" height="50%">

Create Branch 해주면 끝!

<img src = "https://github.com/KEEPER31337/Homepage-Back-R2/assets/92802207/d64abb96-24a8-446c-bc96-76bc950bcb1f" width="50%" height="50%">

생성된 브랜치 목록을 볼 수 있고, 더블클릭하면 checkout이 가능합니다.

---

## commit & push 하기

우선! 작업할 `branch`로 `checkout` 합니다.

### 1. 터미널로 하기

아래의 명령어를 순차적으로 입력해주세요.

```
git add .
```

현재 작업한 것들을 statge에 올립니다.

```
git commit -m "커밋메세지"
```

git commit 만 해도 (뒤에 -m “커밋메세지”를 붙이지 않아도) default 커밋 메세지가 적용되는 것으로 알고 있습니다. 하지만 유의미한 커밋 메시지를 남기는 연습은 중요하다고 생각합니다!

```
git push
```

커밋 내역을 원격으로 push 합니다.

### 2. 인텔리제이로 하기

<img src = "https://github.com/KEEPER31337/Homepage-Back-R2/assets/92802207/b5e4e75d-9bce-45d8-860f-efc16722f9f0" width="50%" height="50%">

상단의 Git → Commit을 눌러줍니다.

<img src = "https://github.com/KEEPER31337/Homepage-Back-R2/assets/92802207/ba451830-4d03-488c-becd-9865035ec398" width="50%" height="50%">

체크해서 stage에 올릴 수 있습니다. (git add .)에 해당하는 부분입니다.

<img src = "https://github.com/KEEPER31337/Homepage-Back-R2/assets/92802207/1289c6d2-7d98-43d7-a29a-4649cecbe8b8" width="50%" height="50%">

바로 아래에서 커밋메세지를 정리하여 `Commit` 할 수 있고, `Commit and Push` 하면 바로 push도 됩니다.

### 3. 소스트리로 하기

<img src = "https://github.com/KEEPER31337/Homepage-Back-R2/assets/92802207/659bb119-b12e-4a61-9cd0-f1cc3115e4c1" width="50%" height="50%">

왼쪽 상단을 보시면 Commit 버튼이 있고, 변경된 파일의 개수가 표시되어 있습니다.

<img src = "https://github.com/KEEPER31337/Homepage-Back-R2/assets/92802207/6bb9f836-1ab7-41d8-93e4-1fc09c791717" width="50%" height="50%">

눌러주시면 Commit 창으로 이동할 수 있고, Unstaged files들을 체크하여 stage에 올릴 수 있습니다.

<img src = "https://github.com/KEEPER31337/Homepage-Back-R2/assets/92802207/da14c71a-e322-4cbc-ac6f-dfa1cd56de30" width="50%" height="50%">

아래에서 커밋 메시지를 작성할 수 있고, `Commit`을 할 수 있습니다.

아래의 push changes immediately to origin/main을 체크하시면 `Commit` 과 동시에 `push`를 할 수 있습니다.

<img src = "https://github.com/KEEPER31337/Homepage-Back-R2/assets/92802207/10453bc0-2e98-468c-88ac-53f66f210bb3" width="50%" height="50%">

`push`를 하지 않았다면 `push` 되지 않은 커밋 내역들이 표시되며, `push` 버튼을 눌러서 `push` 할 수 있습니다.

---

## Github에서 PR 작성하기

위의 방법으로 원격으로 `push` 하셨다면, `push`한 깃허브의 원격 레포로 이동합니다.

<img src = "https://github.com/KEEPER31337/Homepage-Back-R2/assets/92802207/c247f226-0fde-4d85-aba9-974978507bbf" width="50%" height="50%">

그럼 `Pull Request`을 날릴 거냐고 묻는 창이 나오며, `Compare & pull request`를 눌러서 `PR`을 작성하시면 됩니다.

<img src = "https://github.com/KEEPER31337/Homepage-Back-R2/assets/92802207/e12a81e1-a3b4-4a6b-a4cc-8496ffcfe4c3" width="50%" height="50%">

---

### 커밋 취소하기

```
git reset HEAD~1
```

1 : 1개의 커밋 취소

2 : 2개의 커밋 취소

n : n개의 커밋 취소