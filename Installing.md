## Установка 

### Получение Token'a Discord'a
* Пройдите на [портал разработчиков](https://discordapp.com/developers/applications/) Discord'a
* Создайте новое приложение (`Create an application`) и перейдите во вкладку *Bot*, нажмите `Add bot`
* Нажмите кнопку `Copy` - вы получили token :tada:

Чтобы добавить бота на свой сервер, вам нужно перейти по ссылке вида `https://discordapp.com/api/oauth2/authorize?client_id=CLIENT_ID&scope=bot&permissions=26688`, где `CLIENT_ID` - Client ID вашего приложения (скопируйте его во вкладке *General Information*).  
Затем выберите сервер, куда вы хотите его добавить и - готово!


### Получение Token'a LoL'a
* Пройдите на сайт [Клубов](https://clubs.ru.leagueoflegends.com) и авторизируйтесь на сайте
* Откройте консоль разработчика (в браузере), нажав `Ctrl+Shift+I` или `F12`
* Далее по браузерам:
  * Chrome
    * Перейдите во вкладку `Application`
    * Откройте в левой панельке вкладку `Cookies`
  * Firefox
    * Перейдите во вкладку `Хранилище`
    * Откройте в левой панельке вкладку `Cookies` / `Куки`
  * Chrome
    * Перейдите во вкладку `Отладчик`
    * Откройте в левой панельке вкладку `Файлы cookie`
* Выберите сайт клубов `https://clubs.ru.leagueoflegends.com`
* Найдите в списке `PVPNET_TOKEN_RU` и скопируйте значение справа от него
* :tada:  
*Примечание: Переодически процедуру получения токена нужно повторять, так как авторизация сбрасывается через некоторое время (неделю-две)*

### Загрузка бота на Heroku
* Зарегистрируйтесь на [Heroku](https://id.heroku.com/login) и авторизируйтесь
* Нажмите на кнопку ниже ↓  
[![Deploy](https://www.herokucdn.com/deploy/button.svg)](https://heroku.com/deploy?template=https://github.com/Antosik/lemi)
* Введите название приложения, введите данные, полученные ранее (token'ы Discord'a и LoL'a), а также префикс для команд 
* Нажмите на кнопку `Deploy app`
* :tada: