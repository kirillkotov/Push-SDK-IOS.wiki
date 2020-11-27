Create your new App ID of your application:

* On page «Certificates, Identifiers & Profiles» (https://developer.apple.com/account/ios/certificate/)  press the button «Identifiers».

![Рис. 32. Page «Certificates, Identifiers & Profiles» «Identifiers».](https://user-images.githubusercontent.com/73233921/100165745-15454780-2ecc-11eb-8674-2230a07089d7.png)

* Select App IDs and press «Continue».
* Put platform data, description and Bundle ID.  Then press the button «Continue».

![Рис. 34. Ввод данных для регистрации нового App ID](https://user-images.githubusercontent.com/73233921/100166027-c946d280-2ecc-11eb-8bc8-2510df224dd3.png)

* Add permissions for push notifications and press the button «Continue».
![Рис. 35. Включение разрешения на отправку push-сообщений.](https://user-images.githubusercontent.com/73233921/100166165-1aef5d00-2ecd-11eb-9ad9-2a359f713c5e.png)

* Press the button «Register».


Register your new key:
* In apple developer console on the button «Certificates, Identifiers & Profiles» (https://developer.apple.com/account/ios/certificate/)  go to the «Key» section.
![](https://user-images.githubusercontent.com/73233921/100166394-b7196400-2ecd-11eb-8634-b5b564575d52.png)

* Put your new key name, select «Apple Push Notifications service (APNs)» and press «Continue».
* Press the button «Register».
* Download your key file, copy key id and your developer account id.
![](https://user-images.githubusercontent.com/73233921/100166502-ed56e380-2ecd-11eb-9587-57b67bfae8c8.png)

In Firebase console, (https://console.firebase.google.com), go to your project settings.
On tab «Cloud Messaging» in section «iOS app configuration», «APNs Authentication Key» press the butto «Upload» and upload your apple key for APNs.
![](https://user-images.githubusercontent.com/73233921/100166673-4d4d8a00-2ece-11eb-9bab-e887863e79ae.png)

![](https://user-images.githubusercontent.com/73233921/100166727-6ce4b280-2ece-11eb-824b-48805aa75da8.png)

![](https://user-images.githubusercontent.com/73233921/100166747-7cfc9200-2ece-11eb-9f26-b85dfa2e668e.png)