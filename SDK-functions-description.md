All this functions are available from PushSDK class
For using it, create this class new instance first

***
* New device registration. Register your device on push server
```swift
pushRegisterNew(user_phone: String, user_password: String, x_push_sesion_id: String, x_push_ios_bundle_id: String, X_Push_Client_API_Key: String)->PushKFunAnswerRegister

pushRegisterNew(user_phone: String, user_password: String, x_push_ios_bundle_id: String, X_Push_Client_API_Key: String)->PushKFunAnswerRegister
```
***

* Clear local device on server. This function clear on push server only locally saved device id
```swift
pushClearCurrentDevice()->PushKGeneralAnswerStruct
```
***

* get message history
```swift
public func pushGetMessageHistory(period_in_seconds: Int) -> PushKFunAnswerGetMessageHistory
```
***

* Get all devices from server
```swift
pushGetDeviceAllFromServer() -> PushKFunAnswerGetDeviceList
```
***

* update firebase token on push server. Update your token on firebase platform first
```swift
pushUpdateRegistration() -> PushKGeneralAnswerStruct
```
***

* message callback
```swift
pushSendMessageCallback(message_id: String, message_text: String) -> PushKGeneralAnswerStruct
```
***

* Send delivery report to server
```swift
pushMessageDeliveryReport(message_id: String) -> PushKGeneralAnswerStruct
```
***

* Clear all devices registered with current msisdn
```swift
pushClearAllDevice()->PushKGeneralAnswerStruct
```
***