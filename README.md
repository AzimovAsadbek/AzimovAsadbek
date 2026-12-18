[![Asadbek Azimov — Full-Stack Developer](./assets/header.svg)](https://asadbekazimov.uz/)

**[Portfolio](https://asadbekazimov.uz/)** · [Résumé (PDF)](https://asadbekazimov.uz/Asadbek-Azimov-CV-en.pdf) · [LinkedIn](https://www.linkedin.com/in/asadbek-azimov/) &emsp; **English** · [O‘zbekcha](https://github.com/AzimovAsadbek/AzimovAsadbek/blob/main/README.uz.md) · [Русский](https://github.com/AzimovAsadbek/AzimovAsadbek/blob/main/README.ru.md)

I build web applications at **AbexLab** and teach web development and robotics at **Robbit**.

## Production work

**Full-stack and deployment**<br>
I built and deployed [TERAN Trade](https://terantrade.uz/) and the [Yangiqo‘rg‘on district education portal](https://yangiqorgon-mmtb.uz/) independently. For TERAN, I wrote the trilingual Next.js storefront and the NestJS catalog API, connected Prisma to PostgreSQL, and set up the server and Docker deployment.

**Frontend**<br>
I built the entire frontend for [Makro](https://makromarket.uz/), [FixLeo](https://fixleo.com/), [OilaGo](https://oilago.uz/) and [ComicCon Uzbekistan](https://comiccon.uz/). I also designed the ComicCon site. I handled performance and technical SEO across all six sites.

## Code samples

- **TERAN Trade** · The API [checks AI recommendations](https://github.com/AzimovAsadbek/teran/blob/42488b7946baf05fc290e517be2bc7534cc57d85/apps/api/src/assistant/assistant.service.ts#L629-L659) against catalog search results. [Integration tests](https://github.com/AzimovAsadbek/teran/blob/42488b7946baf05fc290e517be2bc7534cc57d85/apps/api/test/assistant.int-spec.ts#L337-L427) cover invalid suggestions and the fallback when the AI provider is down.
- **TERAN frontend** · I [matched image sizes](https://github.com/AzimovAsadbek/teran/blob/42488b7946baf05fc290e517be2bc7534cc57d85/apps/web/src/components/catalog/product-image.tsx#L5-L35) to the space each product occupies on screen. On a 412 px phone, the first photo went from 175 KB to 108 KB.
- **EduTech** · A [shared workflow](https://github.com/AzimovAsadbek/eduTech/blob/d40c909815b963d710dd63a91856d23d96c8a85d/src/server/modules/leads/service.ts#L140-L170) records when a lead was first contacted and who changed its status, whether they used Telegram or the admin panel.
- **CareBridge AI** · In this hackathon prototype, [fallback tests](https://github.com/AzimovAsadbek/careBridge/blob/b026c1cb97c950f378d0c4131ed1973db569ca87/apps/api/src/ai/feedback-analysis.service.spec.ts#L21-L41) check how feedback is prioritized when the model times out or returns invalid data.
- **archAi** · The [floor plan engine](https://github.com/AzimovAsadbek/archAi/blob/dce45dd6122b5b7e8f5dacd553fd77e9f039bfa0/packages/floor-plan-engine/src/layout.ts#L304-L398) reserves space for stairs and corridors before fitting rooms into the remaining area.
