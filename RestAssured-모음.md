## 메서드 활용 간 겪은 문제

- .extracting().contains(...) 활용

``` java
assertThat(pageResponse).extracting("pictureGenerateRequestId")
.contains(savedPictureGenerateRequest.getId());
```
위와 같이 assert 구문을 작성하면 savedPictureGenerateRequest.getId() 의 형식이 Long 이라는 이유로 문자 그대로 1L이 된다 (contains 구현이 신기하게 되어있더라고요)

값 자체를 검증하고싶다면 아래와 같이 Long.intValue() 활용
``` java
assertThat(pageResponse).extracting("pictureGenerateRequestId")
.contains(savedPictureGenerateRequest.getId().intValue());
```

+++ float 형식 등에도 비슷하게 적용될 것으로 보임