## API
API шлюза Киберплат со списком изменений находится по постоянной ссылке:
http://www.cyberplat.ru/download/API_CyberPlat.pdf

Актуальная версия API на момент написания статьи: 1.6.30

Настройки боевых сервисов: https://service.cyberplat.ru/cgi-bin/view_stat.utf/help.cgi

Настройки тестовых сервисов: http://ru-demo.cyberplat.com/gateways_info/index.html

## Ключи для подключения к тестовому серверу:

**SD**:17031

**OP**:17034

**AP**:17032

**publicbankkey**: 64182

**password**: 1111111111

**public key**:
0000040801NS000001470000010000000125
api17032            00017033
api17032            00017033
BEGIN
mQBRAwAAQok95z4+AAABAgDrzoyI24MItz/UdYrV7as4xrjhjpYqBG3Owb7dP1pE
p6Dz4MLJkdWzm+ccjy3pTmjgvqfnaAnRyID4nrwQ9+p9AAURsAGHtAhhcGkxNzAz
MrABAw==
=5jFd
END
BEGIN SIGNATURE
iQBRAwkQAABCiT3nPj4BAaxXAgDT6bfpnp513156n2O4H5nyp7LyH6jaR6NrOi1/
x3Bm+/rzl0mfBFMC8LTVF2ukQ4gX6meCwK+ZaFFdT8UJXVVUsAHH
=fOzH
END SIGNATURE
0000040401NS000001430000009800000125
0J0005              00064182
api17032            00017033
BEGIN
mQBRAwAA+rY8quyyAAABAgDb8iYDU760T8phaS1KFW4wj0cSROQ2dJzkJN5X64y0
azNAmCCyM9KzGU3M400isSEU+LddQG+HE/hbRsntAURTAAURsAGHtAYwSjAwMDWw
AQM=
=HcgR
END
BEGIN SIGNATURE
iQBRAwkQAABCiT3nPnEBAeYFAgCJWP1AnPJ46UrJny81UCv5EVMyaocqBRCbQW9S
8bxvV/uixVcWwimyrGv8/aNc9bTeX9TacEELashrOTfXTUSIsAHH
=S9Y8
END SIGNATURE

**secret key**:
0000051701NM000003810000027300000000
api17032            00017033
                    00000000
BEGIN
lQEEAwAAQok95z4+AAABAgDrzoyI24MItz/UdYrV7as4xrjhjpYqBG3Owb7dP1pE
p6Dz4MLJkdWzm+ccjy3pTmjgvqfnaAnRyID4nrwQ9+p9AAURATXU8D817k6vAfqv
qaNX3nRlR6EMHSyDSoMzeMYZ64D5OgHqIt+rnqRLqApwk5tP5ewscxfr6coACuF5
qLJAKmAtwHRZnY8cWgKzAQBMyV0nshDFbN7+biMSPGobWjhhQ8GlVfi1636/FZqe
TQEApdjYa7cCBMKNdJojykQ977wVZpcYzDZ0zIWBRhfLez0BAPTvT/ipmFxcjtGG
z0sFSYk7QVaXIoCIdugQbd4Z+iq8TPK0CGFwaTE3MDMy
=Uxun
END
BEGIN SIGNATURE

END SIGNATURE

## Настройки шлюза
**sd**- код дилера в системе Киберплат

**ap**- код точки в системе Киберплат

**op** - код оператора в системе Киберплат

**password**- пароль от секретного ключа

**secret_key**- секретный ключ (текстовый файл загружается в БД)

**use_second_point** - использовать вторую точку в Киберплат для платежей без комиссии (1/0)

**ap2**- код второй точки в системе Киберплат

**op2**- код второго оператора в системе Киберплат

**password2**- пароль от секретного ключа второй точки

**secret_key2**- секретный ключ второй точки (текстовый файл загружается в БД)

**serial**- серийный номер ключа

**puplic_key**- открытый ключ сервера Киберплат (текстовый файл загружается в БД)

**server_url**- базовый URL сервера киберплат

**test_url**- URI сервиса для тестирования работы ключей (часть после базового URL)

**test_phone**- номер для тестирования работы ключей

**stat_password**- пароль секретного ключа для доступа к статистике платежей в системе Киберплат

**stat_secret_key**- секретный ключ для доступа к статистике платежей в системе Киберплат (текстовый файл загружается в БД)

**stat_url**- URL сервера статистики Киберплат

**show_amount_all**- отправлять в платежах информацию о дополнительной комиссии с клиента (1/0)

**skey_num**- серийный номер ключа, которым сервер Киберплат должен подписать ответ

## Сценарий работы
В сценарии используются типы запросов:
* Transit Check - онлайн проверка введенного номера на терминале. Вызывается "Получение разрешения на платеж" с параметром REQ_TYPE=1. Не обязательный.
* Check - проверка введенного номера после сохранения платежа на сервере. Вызывается "Получение разрешения на платеж".
* Payment - совершение платежа. Вызывается "Запрос на оплату".
* Status - получение статуса завершенного платежа. Вызывается "Проверка статуса платежа".
* RequestBalance - запрос баланса дилера. Вызывается "Запрос остатка на счете Контрагента и лимитов".
* GetStatistics - запрос списка успешных платежей в Киберплате. Не документированный в API вызов с сервера статистики, используются ключи оператора дилера с правом просмотра платежей.

Все запросы и ответы общения с сервером Киберплат выписываются в детальный лог шлюза.

## Параметры, передаваемые в запросах
### Получение разрешения на платеж
* SD - код дилера используемой точки Киберлпат.
* AP - код используемой точки Киберплат.
* OP - код оператора используемой точки Киберплат.
* DATE - DD.MM.YYYY HH:MM:SS. Текущее время совершения запроса по UTC (часовой пояс - Лондон).
* SESSION - уникальный номер сессии (см. api)
* NUMBER/ACCOUNT/etc - параметра ввода платежа (Params).
* AMOUNT - сумма платежа без учета комиссии с клиента (к зачислению).
* AMOUNT_ALL - сумма платежа с учетом комиссии с клиента. Если show_amount_all=0, передается равным AMOUNT. Не передается для Transit Check.
* REQ_TYPE - передается только для запроса TransitCheck. Значение "1".
* PAY_TOOL - всегда значение "0" (наличные).
* TERM_ID - передается код точки TerminalID.
* COMMENT - передаются через дефис номер InitialSessionNumber платежа и код точки TerminalID. Не передается для Transit Check.
* ACCEPT_KEYS - передается значение skey_num из конфига шлюза.

### Запрос на оплату
* SD - код дилера используемой точки Киберлпат.
* AP - код используемой точки Киберплат.
* OP - код оператора используемой точки Киберплат.
* DATE - DD.MM.YYYY HH:MM:SS. Время сохранения платежа на сервере InitializeDateTime по UTC (часовой пояс - Лондон).
* SESSION - уникальный номер сессии (см. api). Тот же номер, по которому проводилась проверка номера после сохранения на сервере.
* NUMBER/ACCOUNT/etc - параметра ввода платежа (Params).
* AMOUNT - сумма платежа без учета комиссии с клиента (к зачислению).
* AMOUNT_ALL - сумма платежа с учетом комиссии с клиента. Если show_amount_all=0, передается равным AMOUNT.
* PAY_TOOL - всегда значение "0" (наличные).
* TERM_ID - передается код точки TerminalID.
* ACCEPT_KEYS - передается значение skey_num из конфига шлюза.

### Проверка статуса платежа
* SESSION - уникальный номер сессии (см. api). Тот же номер, по которому проводилась проверка номера после сохранения на сервере и оплата.
* ACCEPT_KEYS - передается значение skey_num из конфига шлюза.