# RemindMe

A reminder and habit tracker with a Telegram bot and a web dashboard. The FastAPI service handles user requests, while Temporal workers run scheduled jobs and send notifications.

| Component | Role |
| --- | --- |
| [Control plane](backend/control_plane/) | FastAPI endpoints for reminders, habits, tags, and users. See the [OpenAPI spec](backend/control_plane/openapi.yaml). |
| [Data plane](backend/data_plane/) | Temporal workflows for reminders, habit tracking, and calendar sync. |
| [Telegram bot](backend/bot/) | Reminder and habit management in Telegram. |
| [Web frontend](frontend/) | Express server and browser dashboard. |

Database models and Alembic migrations live in [backend](backend/). Tests cover the [API](backend/control_plane/tests/) and [worker workflows and activities](backend/data_plane/tests/).

## Development

See the [backend environment example](backend/.env.example) for configuration. The full stack uses PostgreSQL and Temporal, and Telegram delivery needs a bot token. The frontend setup is in its [README](frontend/README.md).
