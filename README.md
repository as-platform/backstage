# backstage

[Русская версия](README_RUS.md)

Developer portal of as-platform built on [Backstage](https://backstage.io). It shows the service catalog and creates new services from templates.

## Quickstart

You need Node.js 22 or 24. For guest sign-in create `app-config.local.yaml`:

```yaml
auth:
  providers:
    guest: {}
```

Then run:

```bash
yarn install
yarn start
```

## Features

- **Catalog:** discovers services on GitHub.
- **Scaffolder:** creates repositories from [templates](https://github.com/as-platform/backstage-templates).
- **Delivery:** a push to main builds the image, Argo CD rolls it out.

## Usage

The cluster config is in `app-config.production.yaml`. It takes secrets from environment variables: `POSTGRES_*` and `GITHUB_APP_*`.

## Structure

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

## License

[MIT](LICENSE)
