**ДЛЯ ВЫПОЛНЕНИЯ ВСЕХ МЕТОДОВ НИЖЕ НУЖЕН ТОКЕН**

ОШИБКИ: 

```
Во всех методах: 

INVALID_ARGUMENT - если хотя бы один из аргументов null

CANCELLED - если такой id не найден ( для теста отправляйте id="error" )

PERMISSION_DENIED - если у вас нет прав для этого протеза ( для теста отправляйте id="norights" )

UNAVAILABLE - пока что ее нет, но будет в будущем, если MQTT запрос не выполнился

Там где используется gestureId (uuid жеста): 

NOT_FOUND - если такой gestureId не найден ( для теста отправляйте uuid="error" ) 
```

1. Получить список онлайн протезов 

```
rpc getOnline(getOnlineRequest) returns (getOnlineResponse);

message getOnlineRequest {
}

message getOnlineResponse {
  string list = 1;
}
```

2. Указать, что протез по заданному ид теперь оффлайн
```
rpc setOffline(setOfflineRequest) returns (setOfflineResponse);

message setOfflineRequest {
  string id = 1;
}

message setOfflineResponse {
}
```

3. Получить settings по ид
```
rpc getSettings(getSettingsRequest) returns (getSettingsResponse);

message getSettingsRequest {
  string id = 1;
}

message getSettingsResponse {
  com.handcontrol.server.protobuf.GetSettings settings = 1;
}

где GetSettings 

message GetSettings {
  com.handcontrol.server.protobuf.ModeType type_work = 1;
  bool enable_emg = 2;
  bool enable_display = 3;
  bool enable_gyro = 4;
  bool enable_driver = 5;
}

и ModeType 

enum ModeType {
  MODE_MIO = 0;
  MODE_COMMANDS = 1;
  MODE_AUTO = 2;
}
```

4. Указать settings по ид
```
rpc setSettings(setSettingsRequest) returns (setSettingsResponse);

message setSettingsRequest {
  string id = 1;
  com.handcontrol.server.protobuf.SetSettings settings = 2;
}

message setSettingsResponse {
  com.handcontrol.server.protobuf.GetSettings settings = 1;
}

где 

message GetSettings {
  com.handcontrol.server.protobuf.ModeType type_work = 1;
  bool enable_emg = 2;
  bool enable_display = 3;
  bool enable_gyro = 4;
  bool enable_driver = 5;
}

и

message SetSettings {
  com.handcontrol.server.protobuf.ModeType type_work = 1;
  int32 telemetry_frequency = 2;
  bool enable_emg = 3;
  bool enable_display = 4;
  bool enable_gyro = 5;
  bool enable_driver = 6;
}
```
5. Получить список Gestures по ид
```
rpc getGestures(getGesturesRequest) returns (getGesturesResponse);

message getGesturesRequest {
  string id = 1;
}

message getGesturesResponse {
  com.handcontrol.server.protobuf.GetGestures gestures = 1;
}

где 

message GetGestures {
  int64 last_time_sync = 1;
  repeated Gesture gestures = 2;
}

и 

message Gesture {
  com.handcontrol.server.protobuf.UUID id = 1;
  string name = 2;
  int64 last_time_sync = 3;
  bool iterable = 4;
  int32 repetitions = 5;
  repeated GestureAction actions = 6;
}

message GestureAction {
  int32 pointer_finger_position = 1;
  int32 middle_finger_position = 2;
  int32 ring_finger_position = 3;
  int32 little_finger_position = 4;
  int32 thumb_finger_position = 5;
  int32 delay = 6;
}

message UUID {
  string value = 1;
}
```
6. Добавить gesture для заданного протеза
```
rpc saveGesture(saveGestureRequest) returns (saveGestureResponse);

message saveGestureRequest {
  string id = 1;
  com.handcontrol.server.protobuf.Gesture gesture = 2;
  int64 time_sync = 3;
}

message saveGestureResponse {
}

Описание Gesture см. пункт 5
```
7.  Удалить Gesture для заданного протеза
```
rpc deleteGesture(deleteGestureRequest) returns (deleteGestureResponse);

message deleteGestureRequest {
  string id = 1;
  com.handcontrol.server.protobuf.UUID gesture_id = 2;
  int64 time_sync = 3;
}

message deleteGestureResponse {
}


message UUID {
  string value = 1;
}
```
8. Осуществить Gesture по ид для заданного протеза
```
rpc performGestureId(performGestureIdRequest) returns (performGestureIdResponse);

message performGestureIdRequest {
  string id = 1;
  com.handcontrol.server.protobuf.UUID gesture_id = 2;
}

message performGestureIdResponse {
}

message UUID {
  string value = 1;
}
```
9.   Осуществить Gesture напрямую для заданного протеза
```
rpc performGestureRaw(performGestureRawRequest) returns (performGestureRawResponse);

message performGestureRawRequest {
  string id = 1;
  com.handcontrol.server.protobuf.Gesture gesture = 2;
}

message performGestureRawResponse {
}

Описание Gesture см. пункт 5
```
10. Установить позиции пальцев на протезе
```
rpc setPositions(setPositionsRequest) returns (setPositionsResponse);

message setPositionsRequest {
  string id = 1;
  int32 pointer_finger_position = 2;
  int32 middle_finger_position = 3;
  int32 ring_finger_position = 4;
  int32 little_finger_position = 5;
  int32 thumb_finger_position = 6;
}

message setPositionsResponse {
}
```