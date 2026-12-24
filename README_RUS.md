# backstage

[English version](README.md)

Developer-портал as-platform на базе [Backstage](https://backstage.io). Показывает каталог сервисов и создаёт новые из шаблонов.

## Быстрый старт

Нужен Node.js 22 или 24. Для гостевого входа создайте `app-config.local.yaml`:

```yaml
auth:
  providers:
    guest: {}
```

Затем запустите:

```bash
yarn install
yarn start
```

## Возможности

- **Каталог:** находит сервисы на GitHub.
- **Scaffolder:** создаёт репозитории из [шаблонов](https://github.com/as-platform/backstage-templates).
- **Доставка:** push в main собирает образ, Argo CD его выкатывает.

## Использование

Конфигурация кластера лежит в `app-config.production.yaml`. Секреты она берёт из переменных `POSTGRES_*` и `GITHUB_APP_*`.

## Структура

```text
.
├── .github
│   └── workflows
└── packages
    ├── app
    │   ├── public
    │   └── src
    └── backend
        └── src
```

## Лицензия

[MIT](LICENSE)
