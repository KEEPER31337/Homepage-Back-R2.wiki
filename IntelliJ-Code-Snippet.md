IntelliJ Code Snippet을 사용하면 편리하고 빠르게 코드를 작성할 수 있습니다. 

이번 글에서는 저희 프로젝트에서 사용하면 편할 코드 스니펫을 소개하겠습니다.

## IntelliJ Code Snippet 등록 방법

![image](https://github.com/KEEPER31337/Homepage-Back-R2/assets/92802207/eaab060e-c3d1-4ddd-b516-652024f83216)

setting -> live template -> Java로 이동해서 Live Template을 추가합니다.

## Test

테스트 코드를 작성할 때 사용하는 템플릿 입니다.

<img width="707" alt="image" src="https://github.com/KEEPER31337/Homepage-Back-R2/assets/92802207/acd21cdf-00f7-4ccb-9307-c163f304614a">

+) 언어 설정을 Java로 맞춰줘야 합니다. 아래의 Change 칸에서 설정이 가능합니다.

Template text에는 아래 내용을 입력해주세요.

```java
@org.junit.jupiter.api.Test
@org.junit.jupiter.api.DisplayName("$TEST_NAME$")
public void $METHOD_NAME$() throws Exception {
  //given
  $END$
  //when
  
  //then
  org.assertj.core.api.Assertions.assertThat(true);
}
```

Edit variable을 눌러서 변수를 설정해줍니다.

<img width="625" alt="image" src="https://github.com/KEEPER31337/Homepage-Back-R2/assets/92802207/9aa81fe1-dc54-4788-9934-c3e1246a50ce">

| Name        | Expression                                                               | Default value |
|-------------|--------------------------------------------------------------------------|---------------|
| TEST_NAME   |                                                                          | "test"        |
| METHOD_NAME | regularExpression(spacesToUnderscores(TEST_NAME), "[.\|,\|(\|)\|?]", "") | "methodName"  |

```java
@Test
@DisplayName("유효한 요청일 경우 게시글 생성은 성공한다.")
public void 유효한_요청일_경우_게시글_생성은_성공한다() throws Exception {
  //given
        
  //when
        
  //then
   assertThat(true);
}
```

## Rest Docs

### api 문서 (adoc)

<img width="621" alt="image" src="https://github.com/KEEPER31337/Homepage-Back-R2/assets/92802207/7825ad53-94ad-4cdf-80cc-3970e294154a">

<img width="627" alt="image" src="https://github.com/KEEPER31337/Homepage-Back-R2/assets/92802207/3f8c539d-dc4d-4586-8a4b-9f894f5fb57f">

이번에는 언어 설정을 AsciiDoc file로 설정합니다.

Template text에는 아래 내용을 입력해주세요.

```
== *api 이름*

=== 요청

==== Request

include::{snippets}/$API_NAME$/http-request.adoc[]

==== Request Cookies

include::{snippets}/$API_NAME$/request-cookies.adoc[]

==== Path Parameters

include::{snippets}/$API_NAME$/path-parameters.adoc[]

==== Query Parameters

include::{snippets}/$API_NAME$/query-parameters.adoc[]

==== Request Fields

include::{snippets}/$API_NAME$/request-fields.adoc[]

==== Request Parts

include::{snippets}/$API_NAME$/request-parts.adoc[]

=== 응답

==== Response

include::{snippets}/$API_NAME$/http-response.adoc[]

==== Response Fields

include::{snippets}/$API_NAME$/response-fields.adoc[]
```

<img width="749" alt="image" src="https://github.com/KEEPER31337/Homepage-Back-R2/assets/92802207/8c9959db-724d-4fed-a2c0-e10b2447f075">

환경 변수 설정도 위 처럼 해줍니다.

<img width="788" alt="image" src="https://github.com/KEEPER31337/Homepage-Back-R2/assets/92802207/ad6ef7d6-b255-4847-b993-ee914ead3590">

스니펫으로 생성된 템플릿에 rest docs에서 설정했던 docs 이름을 입력합니다. 그리고 api의 스펙에 맞게 필요없는 명세는 지우면 됩니다.

### controller test (rest docs)

작성중...
