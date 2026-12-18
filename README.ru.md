[![Asadbek Azimov — Фулстек-разработчик](./assets/header.svg)](https://asadbekazimov.uz/ru)

**[Portfolio](https://asadbekazimov.uz/ru)** · [Резюме (PDF)](https://asadbekazimov.uz/Asadbek-Azimov-CV-ru.pdf) · [LinkedIn](https://www.linkedin.com/in/asadbek-azimov/) &emsp; [English](https://github.com/AzimovAsadbek) · [O‘zbekcha](https://github.com/AzimovAsadbek/AzimovAsadbek/blob/main/README.uz.md) · **Русский**

Я фулстек-разработчик в **AbexLab**. Живу в Намангане, Узбекистан. В учебном центре **Robbit** преподаю веб-разработку и робототехнику.

## Запущенные проекты

**Фронтенд, бэкенд и развёртывание**<br>
Самостоятельно разработал и запустил [TERAN Trade](https://terantrade.uz/) и [районный портал образования Yangiqo‘rg‘on](https://yangiqorgon-mmtb.uz/). В TERAN реализовал трёхъязычную витрину на Next.js и API каталога на NestJS, подключил PostgreSQL через Prisma. Настроил сервер и развернул приложение в Docker.

**Фронтенд**<br>
Полностью разработал фронтенд для [Makro](https://makromarket.uz/), [FixLeo](https://fixleo.com/), [OilaGo](https://oilago.uz/) и [ComicCon Uzbekistan](https://comiccon.uz/). Среди задач были интерактивная карта магазинов Makro, форма вызова мастера в FixLeo и многоязычный интерфейс OilaGo. Для ComicCon также спроектировал интерфейс. На всех шести проектах занимался производительностью и техническим SEO.

## Примеры кода

- **TERAN Trade** · Ассистент рекомендует только товары, которые [нашлись в каталоге](https://github.com/AzimovAsadbek/teran/blob/42488b7946baf05fc290e517be2bc7534cc57d85/apps/api/src/assistant/assistant.service.ts#L629-L659). [Интеграционные тесты](https://github.com/AzimovAsadbek/teran/blob/42488b7946baf05fc290e517be2bc7534cc57d85/apps/api/test/assistant.int-spec.ts#L337-L427) проверяют, как система обрабатывает ошибочные рекомендации и недоступность модели.
- **Интерфейс TERAN** · Браузер [подбирает размер файла](https://github.com/AzimovAsadbek/teran/blob/42488b7946baf05fc290e517be2bc7534cc57d85/apps/web/src/components/catalog/product-image.tsx#L5-L35) с учётом ширины самой фотографии внутри карточки. На экране шириной 412 пикселей объём загрузки первого фото сократился со 175 до 108 КБ.
- **EduTech** · За смену статуса заявки из Telegram и админ-панели отвечает [общий обработчик](https://github.com/AzimovAsadbek/eduTech/blob/d40c909815b963d710dd63a91856d23d96c8a85d/src/server/modules/leads/service.ts#L140-L170). Он фиксирует время первого контакта и записывает, кто изменил статус.
- **CareBridge AI** · В прототипе для хакатона [тесты](https://github.com/AzimovAsadbek/careBridge/blob/b026c1cb97c950f378d0c4131ed1973db569ca87/apps/api/src/ai/feedback-analysis.service.spec.ts#L21-L41) проверяют, как определяется приоритет обращения, если модель не ответила вовремя или вернула некорректные данные.
- **archAi** · [Модуль планировки](https://github.com/AzimovAsadbek/archAi/blob/dce45dd6122b5b7e8f5dacd553fd77e9f039bfa0/packages/floor-plan-engine/src/layout.ts#L304-L398) сначала отводит место под лестницу и коридор, а затем размещает комнаты на оставшейся площади.
