[Русский](README.md) | [English](README.en.md)

# anywhere-ru-rules

Наборы правил маршрутизации (`.arrs`) для прямого доступа (`Direct`) к российским банкам, госсервисам, маркетплейсам, транспорту, операторам связи и медиасервисам в клиенте Anywhere.

## Состав

- `ru-bundle-direct.arrs` — объединённый набор всех правил из пяти тематических файлов (176 правил; при его подключении отдельные наборы добавлять не нужно).
- `ru-banks-direct.arrs` — Сбербанк, СБП, НСПК, ЦБ РФ, основные российские банки, брокеры и авторизация Яндекс ID (61 правило).
- `ru-gov-tax-direct.arrs` — Госуслуги, ФНС, СФР, ФССП, Росреестр, МВД, ГИБДД и `mos.ru` (14 правил).
- `ru-marketplaces-delivery-direct.arrs` — Ozon, Wildberries, Яндекс Маркет/Еда/Лавка/Доставка, авторизация Яндекс ID, Мегамаркет, Купер, Самокат, Авито, ритейл и службы доставки (36 правил).
- `ru-navigation-travel-direct.arrs` — 2ГИС, карты, такси, каршеринг, парковки, РЖД, авиакомпании и сервисы бронирования (35 правил).
- `ru-telecom-media-direct.arrs` — операторы связи, VK, Одноклассники, Mail.ru, Дзен и видео-/аудиосервисы (35 правил).

## Быстрый импорт

Откройте нужную ссылку на устройстве с установленным Anywhere:

- Все сервисы одним файлом: `anywhere://add-rule-set?link=https://raw.githubusercontent.com/ilSanych/anywhere-ru-rules/main/ru-bundle-direct.arrs`
- Банки и СБП: `anywhere://add-rule-set?link=https://raw.githubusercontent.com/ilSanych/anywhere-ru-rules/main/ru-banks-direct.arrs`
- Госсервисы и ФНС: `anywhere://add-rule-set?link=https://raw.githubusercontent.com/ilSanych/anywhere-ru-rules/main/ru-gov-tax-direct.arrs`
- Маркетплейсы и доставка: `anywhere://add-rule-set?link=https://raw.githubusercontent.com/ilSanych/anywhere-ru-rules/main/ru-marketplaces-delivery-direct.arrs`
- Навигация, транспорт и билеты: `anywhere://add-rule-set?link=https://raw.githubusercontent.com/ilSanych/anywhere-ru-rules/main/ru-navigation-travel-direct.arrs`
- Операторы связи, соцсети и медиа: `anywhere://add-rule-set?link=https://raw.githubusercontent.com/ilSanych/anywhere-ru-rules/main/ru-telecom-media-direct.arrs`

## Примечания

- После импорта назначьте каждому набору политику `Direct` и разместите его выше общих прокси-правил.
- Если подключаете объединённый файл `ru-bundle-direct.arrs`, отдельные наборы `ru-*-direct.arrs` добавлять не нужно.
- Все правила используют формат `DOMAIN-SUFFIX` и автоматически покрывают основные домены и поддомены.
- Поддомены `finance.ozon.ru`, `maps.yandex.net` и `parking.mos.ru` намеренно оставлены в профильных файлах, чтобы каждый набор работал автономно при раздельном подключении (в объединённом наборе они уже покрыты родительскими доменами `ozon.ru`, `yandex.net` и `mos.ru`).
- Домены авторизации `passport.yandex.ru` и `sso.yandex.ru` добавлены в профильные наборы банков и маркетплейсов (для автономной работы при раздельном импорте) и в едином экземпляре присутствуют в `ru-bundle-direct.arrs`.

## Обновления и обратная связь

- Ссылки быстрого импорта указывают на ветку `main`, поэтому списки обновляются без смены ссылки в клиенте.
- Новые домены добавляются по мере необходимости.
- Если нужный российский сервис идёт через прокси, откройте [Issue](https://github.com) в репозитории и укажите название сервиса, домен (если известен) и подходящий файл набора правил.

## Лицензия

Проект распространяется под лицензией [BSD 2-Clause License](LICENSE). Copyright (c) 2026, ilSanych.
