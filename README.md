# Website Scam Checker

An Agent Skill for checking the reputation of public websites and online stores with [Skam Proverka](https://skam-proverka.ru/). It gives the agent a way to distinguish a saved assessment from a fresh check, match the result to the right seller and explain uncertainty.

[Skill instructions](SKILL.md) · [Русская версия](#проверка-сайтов) · [API](https://skam-proverka.ru/developers) · [Privacy](https://skam-proverka.ru/privacy)

## Install

In a client that supports Agent Skills, place this repository in its skills directory under `website-scam-checker`. For Codex with the default user directory, run the following command once.

```sh
git clone https://github.com/adsotzyv-art/website-scam-checker.git ~/.codex/skills/website-scam-checker
```

Start a new session and try the skill with a public domain.

> Use $website-scam-checker to look up mainspy.ru. What did the service find and when was it checked?

Saved lookups require HTTPS access to `skam-proverka.ru`. No API key or local package installation is required. For fresh checks, connect the [remote MCP server](https://skam-proverka.ru/mcp-server) at `https://skam-proverka.ru/mcp` over Streamable HTTP and explicitly ask for a new check. The server may reuse a result less than an hour old.

The service receives the public domain or supported profile. A fresh check may contact the site and external data providers. Use a public storefront address and keep private links, order numbers and credentials out of prompts. A reputation assessment cannot guarantee payment safety.

## Проверка сайтов

Навык помогает ответить на вопросы «Можно ли доверять этому магазину?» и «Стоит ли оплачивать заказ?». Агент показывает дату проверки, предупреждения и ссылку на источник. Если сведений мало, он объясняет, чего не удалось установить.

Чтобы найти сохранённую оценку, достаточно доступа к открытому API. Для новой проверки подключите [MCP-сервер](https://skam-proverka.ru/mcp-server) и попросите агента проверить сайт заново.

> Используй $website-scam-checker для проверки mainspy.ru. Укажи дату оценки, предупреждения и источник.

Сервис принимает публичное имя сайта или адрес профиля на поддерживаемой площадке. Перед отправкой уберите из ссылки личные данные, номера заказов и коды доступа.
