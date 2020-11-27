* New device registration
```
pushRegisterNew(user_phone: String, user_password: String, x_push_sesion_id: String, x_push_ios_bundle_id: String, X_Push_Client_API_Key: String)->PushKFunAnswerRegister

pushRegisterNew(user_phone: String, user_password: String, x_push_ios_bundle_id: String, X_Push_Client_API_Key: String)->PushKFunAnswerRegister
```

* Clear local device on server
```
pushClearCurrentDevice()->PushKGeneralAnswerStruct
```

* get message history
```
public func pushGetMessageHistory(period_in_seconds: Int) -> PushKFunAnswerGetMessageHistory
```

* Get all devices from server
```
pushGetDeviceAllFromServer() -> PushKFunAnswerGetDeviceList
```

* update firebase token on push server
```
pushUpdateRegistration() -> PushKGeneralAnswerStruct
```

* message callback
```
pushSendMessageCallback(message_id: String, message_text: String) -> PushKGeneralAnswerStruct
```

* Send delivery report to server
```
pushMessageDeliveryReport(message_id: String) -> PushKGeneralAnswerStruct
```

* Clear all devices registered with current msisdn
```
pushClearAllDevice()->PushKGeneralAnswerStruct
```
