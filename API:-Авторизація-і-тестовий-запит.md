Наразі Hryvna Today API використовує два рівні авторизації:

1. [Basic authentication](https://en.wikipedia.org/wiki/Basic_access_authentication), тобто ім'я користувача і пароль
2. Передавання параметру access_token у GET запит

Базовий запит, на якому можна протестувати доступ, виглядає так:

`http://[user]:[password]@api.hryvna.today/v1/actualdate?access_token=[token]`

Цей запит можна виконати у браузері, і якщо ви отримаєте у відповідь щось на кшталт такого, тоді авторизація пройдена успішно і ви можете почати працювати з API:

`{"status": "success", "data": "2015-10-20"}`