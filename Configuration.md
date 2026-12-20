
| Setting | Purpose |
|---|---|
| `SESSION_SECRET` | Signs the login cookie |
| Password hash | bcrypt hash of the login password (escape `$` as `$$`) |
| `WIDGET_API_KEY` | Key for the Brain Dump and Due Today iOS widgets |
| `DAILY_PLANNER_API_URL` | Planner address on the shared network, for example `http://daily-planner:3000` (container name and internal port) |
| `DAILY_PLANNER_API_KEY` | Must match `DASHBOARD_API_KEY` in the planner's own `.env` |
| `BUDGET_API_URL` | Budget app address on the shared network, for example `http://budget-dashboard:3000` |
| `BUDGET_API_KEY` | Must match `WIDGET_API_KEY` in the budget app's own `.env` (the key its iOS widget already uses) |

If the budget URL or key is missing, the Budget Snapshot returns a 503 with a message saying so.
