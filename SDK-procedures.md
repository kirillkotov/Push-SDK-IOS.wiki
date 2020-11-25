Для использования процедур SDK импортируем класс (все процедуры доступны из этого единого класса):
`import HyberSDK`

Для использования, необходимо создать экземпляр этого класса, проинициализировать его и передать ему два входных параметра. 
`let hyber_adapter = PushSDK.init(basePushURL: "https://example.com/api/")`

Пример использования:

`let pushAdapterSdk = PushSDK.init(basePushURL: "https://example.com/api/")`
`pushAdapterSdk.push_register_new(user_phone: txt1fiIn.text ?? "375291234567", user_password: "1", x_push_sesion_id: PushKConstants.firebase_registration_token ?? "", x_push_ios_bundle_id: "12345678", X_Push_Client_API_Key: "test")`

`pushAdapterSdk.hyber_clear_all_device()`

Коды ответов процедур
* 200	Ok
* answers from remote server
* 401 HTTP code	(Client error) authentication error, probably errors
* 400 HTTP code	(Client error) request validation error, probably errors
* 500 HTTP code	(Server error)
* sdk errors
* 700	internal SDK error
* 701	already exists
* 704	not registered
* 705	network error
* 710	unknown error


Формат ответа процедур
Определены специальные типы данных для ответов процедур. Эти типы доступны из SDK:
Тип данных общего ответа для всех процедур:

`struct HyberFunAnswerGeneral(`
    `var code: Int,`
    `var result: String,`
    `var description: String,`
    `var body: String`
`)`

Тип данных для ответа процедуры регистрации:

`struct HyberFunAnswerRegister(`
    `var code: Int,`
    `var result: String,`
    `var description: String,`
    `var deviceId: String,`
    `var token: String,`
    `var userId: String,`
    `var userPhone: String,`
    `var createdAt: String`
`)`


Приём сообщений
Поддерживается приём сообщений в нужную часть кода приложения с помощью NotificationCenter.
Пример регистрации и использования:

`    override func viewDidLoad() {`
        `super.viewDidLoad()`
        `//register in notification center`
        `NotificationCenter.default.addObserver(self, selector: #selector(onReceiveFromPushServer(_:)), name: .receivePushKData, object: nil)`
        `UNUserNotificationCenter.current().delegate = self`
    
    `}`
    
    `//processing incoming data message`
    `@objc func onReceiveFromPushServer(_ notification: Notification) {`
        `// Do something now`
        `let incomMessage = PushSDK.parseIncomingPush(message: notification).messageFir`
        `print(incomMessage.message.toString())`
        `textOutput.text = textOutput.text + "\n" + incomMessage.message.toString()`
    `}`
    