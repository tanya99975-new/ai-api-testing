# ai-api-testing

Автоматична API-регресія для [Swagger Petstore v3](https://petstore3.swagger.io/) на Postman + Newman + GitHub Actions.

## Що всередині

| Файл | Призначення |
|---|---|
| `postman/petstore-crud.postman_collection.json` | CRUD-сценарій: Create → Get → Update → Get → Delete → Verify deletion (25 assertions) |
| `postman/petstore.postman_environment.json` | `baseUrl` публічного Petstore |
| `.github/workflows/api-regression.yml` | Newman-прогін, підсумок assertions у Summary, HTML-звіт на GitHub Pages |
| `.github/workflows/weekly-jira-gate.yml` | Щопонеділка 07:00 UTC перевіряє Jira; регресія стартує лише якщо є тікети `labels = "api-testing" AND status = "Ready for QA"` |

## HTML-звіт

- Останній прогін (постійне посилання): `https://<github-user>.github.io/ai-api-testing/`
- Конкретний прогін: `https://<github-user>.github.io/ai-api-testing/runs/<run_number>/`

## Секрети (Settings → Secrets and variables → Actions)

| Secret | Приклад |
|---|---|
| `JIRA_BASE_URL` | `https://your-site.atlassian.net` |
| `JIRA_EMAIL` | email акаунта Atlassian |
| `JIRA_API_TOKEN` | токен з https://id.atlassian.com/manage-profile/security/api-tokens |

## Локальний запуск

```bash
npm i -g newman newman-reporter-htmlextra
newman run postman/petstore-crud.postman_collection.json \
  -e postman/petstore.postman_environment.json \
  -r cli,htmlextra --reporter-htmlextra-export reports/index.html
```
