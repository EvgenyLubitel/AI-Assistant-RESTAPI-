#  AI Workflow Assistant

AI-ассистент для n8n, который создаёт workflow по текстовым командам. Пользователь пишет *"создай парсинг сайта"* — и через 30 секунд готов workflow с нодами Schedule, HTTP Request и Code.
##  ПИТЧ
Я разработал AI Assistant для n8n, который создаёт workflow по текстовым командам. Система защищена от XSS и SQL инъекций, имеет rate limiting и логирует все действия в Google Sheets. Это решение позволяет бизнес-пользователям создавать автоматизацию **без участия разработчиков**.
Chat Trigger → Validator → AI Processor → HTTP Request → Format Response → Google Sheets → Respond
## Быстрый старт

```bash
curl -X POST https://n-wformatagent-evgenylubitel.amvera.io/webhook-test/senior-rag \
  -H "Content-Type: application/json" \
  -d '{"query": "создай парсинг сайта", "sessionId": "demo"}'
