## Текущая версия proto
```
message LoginRequest {
  string login = 1;
  string password = 2;
}

message LoginResponse {
  string token = 1;
}
```

## Авторизация

* _registry(LoginRequest)_ возвращает _LoginResponse_ - регистрация нового пользователя в системе и сразу возвращает токен. 

       ALREADY_EXISTS в случае, если такой логин уже есть 

       UNKNOWN в случае, если проблемы с записью в дб. 

* _login(LoginRequest)_ возвращает _LoginResponse_ - авторизация пользователя, возвращает токен. 

       PERMISSION_DENIED в случаях, если такой логин не найден в дб, пароль не совпадает или был пойман exception при работе с базой.

