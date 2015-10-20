## Авторизація

Наразі Hryvna Today API використовує два рівні авторизації:

1. [Basic authentication](https://en.wikipedia.org/wiki/Basic_access_authentication), тобто ім'я користувача і пароль
2. Передавання параметру access_token у GET запит

Базовий запит, на якому можна протестувати доступ, виглядає так:

`http://[user]:[password]@api.hryvna.today/v1/actualdate?access_token=[token]`

Цей запит можна виконати у браузері, і якщо ви отримаєте у відповідь щось на кшталт такого, тоді авторизація пройдена успішно і ви можете почати працювати з API:

`{"status": "success", "data": "2015-10-20"}`

## Модло запиту

Зараз всі запити до Hryvna Today API це запити типу **GET**, що показують інформацію, яка використовується чи зберігається на сайті. Модло запиту виглядає так:

`http://[user]:[password]@api.hryvna.today/[version]/[action]?access_token=[token]&param1=value1`

Він включає у себе:

* user, password, token: [параметри авторизації](https://github.com/dontgiveafish/hryvna-today/wiki/API:-Авторизація-і-тестовий-запит)
* version: версія API, наразі єдине можливе значення цього параметру це **v1**
* action: можливі дії
* params and values: параметри і значення у канонічному вигляді

Підтримувані дії і параметри ви можете переглянути у наступному розділі.