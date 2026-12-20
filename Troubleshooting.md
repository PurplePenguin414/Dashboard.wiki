
# Clicking the Budget tab kicks you to the login screen

A real bug, not a session problem. When the budget app rejected the dashboard's API key, the dashboard forwarded the 401 as is. Because the dashboard's own login also uses 401 to mean "you are logged out", the browser assumed you were logged out and bounced you to the login page. The fix: every proxy route remaps an upstream 401 or 403 to a distinct **502**. The session now survives a key mismatch, and the real cause (the keys do not match) shows up in the message.

# Budget Snapshot says "not configured"

Set both `BUDGET_API_URL` and `BUDGET_API_KEY`.

# Widgets cannot reach the planner or budget app

Check the shared network and that you used container names and internal ports in the URLs.

# Startup fails or settings look wrong after editing `.env`

See [[Setup]]: replace the file atomically, and check for merged lines or leftover placeholder brackets.
