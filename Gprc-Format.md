## Текущая версия proto
```
message LoginRequest {
  string login = 1;
  string password = 2;
}

message LoginResponse {
  string token = 1;
}

message ClientRequest {
  string request = 1;
}

message ClientResponse {
  string message = 1;
}
```

## Авторизация

* _registry(LoginRequest)_ возвращает _LoginResponse_ - регистрация нового пользователя в системе и сразу возвращает токен. 

       ALREADY_EXISTS в случае, если такой логин уже есть 

       UNKNOWN в случае, если проблемы с записью в дб. 

* _login(LoginRequest)_ возвращает _LoginResponse_ - авторизация пользователя, возвращает токен. 

       PERMISSION_DENIED в случаях, если такой логин не найден в дб, пароль не совпадает или был пойман exception при работе с базой.

* _proRequest(ClientRequest)_ возвращает _ClientResponse_ - запрос клиента на какие-то действия от сервера. В данный момент мы рассчитываем, что будет приходить json. Сообщите серверу, когда будет известен его формат или если нужно поменять прото для этого. Доступен только авторизованным пользователям. В текущей версии возвращает: _"id: " + auth.userId + ". jwt: " + auth.jwt_

       UNAUTHENTICATED в случае, если не может достать токен   

**Токен должен храниться с ключем context_data.**

P.S. Не совсем понятно, как это реализовано в grpc, возможно надо будет добавить в прото. Если что пингуйте @nbiryulin