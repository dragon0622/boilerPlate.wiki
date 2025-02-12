<details>
  <summary>403 forbidden 발생</summary>

  <br>

  **문제사항** <br>
  1. 회원가입 로직을 간단히 구현 후 테스트를 위해 postman으로 json 값을 post 요청<br>
  2. 비밀번호를 encode 하는 부분에서 raw password가 null 이라는 에러메시지와 함께 postman 응답 쪽에서 403 발생 <br>

  <br>

  **해결** <br>
  실수로 dto를 넘겨주는 파라미터에 @RequestBody를 붙여주지 않아 생긴 오류 <br>
  Spring의 경우 @RequestBody를 통해 HttpMessageConverter로 json 형식의 데이터를 java 객체로 변환해서 넘겨줌 <br>

  <br>

  추가로 경로별 인가 작업 시 엔드포인트 명시 <br>

  ```
http.authorizeHttpRequests((auth) -> auth <br>
                        .requestMatchers("api/login", "/","/api/signUp").permitAll()
```

</details>

<details>
 <summary>userdetails가 null을 return 하는 문제 발생</summary>

<br>

  **문제사항** <br>
 회원가입을 구현 후 로그인 구현을 했는데 테스트 시 userdetails가 null을 return하면서 로그인에 실패하는 상황이 발생
 ```
obtainUsername(request)와 obtainPassword(request)
```
<br>

  **해결** <br>
obtain으로 아이디, 비밀번호 값을 받아서 json을 못넘기는 것으로 확인

json을 java 객체로 바꾸기 위해서 dto 형식으로 데이터를 받기로 판단 -> logindto 생성 후 처리

```
try {
    ObjectMapper objectMapper = new ObjectMapper();
    ServletInputStream inputStream = request.getInputStream();
    String messageBody = StreamUtils.copyToString(inputStream, StandardCharsets.UTF_8);
    loginDTO = objectMapper.readValue(messageBody, LoginDTO.class);

} catch (IOException e) {
    throw new RuntimeException(e);
}

System.out.println(loginDTO.getUsername());

String username = loginDTO.getUsername();
String password = loginDTO.getPassword();
```
opjectmapper를 활용해 dto형태로 매핑
</details>
