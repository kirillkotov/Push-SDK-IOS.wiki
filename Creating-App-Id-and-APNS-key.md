Создаём новый App ID приложения:


* В консоли разработчика на странице «Certificates, Identifiers & Profiles» (https://developer.apple.com/account/ios/certificate/)  нажать   во вкладке «Identifiers» (рис. 36).

![Рис. 32. Страница «Certificates, Identifiers & Profiles» вкладка «Identifiers».](https://user-images.githubusercontent.com/73233921/100165745-15454780-2ecc-11eb-8674-2230a07089d7.png)

* Выбрать App IDs и нажать кнопку «Continue» (рис. 37).
* Ввести данные о платформе, описание и Bundle ID и нажать кнопку «Continue» (рис. 38).

![Рис. 34. Ввод данных для регистрации нового App ID](https://user-images.githubusercontent.com/73233921/100166027-c946d280-2ecc-11eb-8bc8-2510df224dd3.png)

* Выдать разрешение на отправку push-сообщений и нажать кнопку «Continue» (рис. 39).
![Рис. 35. Включение разрешения на отправку push-сообщений.](https://user-images.githubusercontent.com/73233921/100166165-1aef5d00-2ecd-11eb-9ad9-2a359f713c5e.png)

* Нажать кнопку «Register» (рис. 40).


Регистрируем новый ключ:
* В консоли разработчика на странице «Certificates, Identifiers & Profiles» (https://developer.apple.com/account/ios/certificate/)  нажать   во вкладке «Key».
![](https://user-images.githubusercontent.com/73233921/100166394-b7196400-2ecd-11eb-8634-b5b564575d52.png)

* Ввести название нового ключа и выбрать «Apple Push Notifications servise (APNs)» и нажать кнопку «Continue» (рис. 41).
* Нажать кнопку «Register» (рис. 42).
* Загружаем себе файл с ключом через кнопку «Download», копируем key id и id аккаунта разработчика (рис. 43).
![](https://user-images.githubusercontent.com/73233921/100166502-ed56e380-2ecd-11eb-9587-57b67bfae8c8.png)

В консоли Firebase, расположенной по адресу https://console.firebase.google.com, перейти в настройки проекта.
Во вкладке «Cloud Messaging» в разделе «iOS app configuration», «APNs Authentication Key» нажать кнопку «Upload».
![](https://user-images.githubusercontent.com/73233921/100166673-4d4d8a00-2ece-11eb-9bab-e887863e79ae.png)

![](https://user-images.githubusercontent.com/73233921/100166727-6ce4b280-2ece-11eb-824b-48805aa75da8.png)

![](https://user-images.githubusercontent.com/73233921/100166747-7cfc9200-2ece-11eb-9f26-b85dfa2e668e.png)