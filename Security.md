
See `SECURITY.md` in the repository for how to report a problem.

- Password login with a session cookie; serve only over HTTPS.
- The keys for the planner and budget apps live in the server's `.env`, never in the browser.
- The iOS widgets use a separate read-only key.
- Never commit `.env`.
