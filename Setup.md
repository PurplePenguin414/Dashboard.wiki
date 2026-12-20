
1. Clone the repository.
2. `cp -n .env.example .env`
3. Fill in `.env` (see [[Configuration]]).
4. Make sure the planner and budget containers and this one share a Docker network (see [[Integrations]]).
5. `docker compose up -d --build`
6. Open it and log in.

# Writing `.env` safely

Two `.env` corruptions happened during deployment: literal `<...>` placeholder brackets pasted into a value, and two lines merged into one because the previous line had no trailing newline before an appended `>>` line. Both were found by reading the file with `cat`. The reliable method is to replace the whole file in one atomic command (for example a single `printf` that writes every line) instead of appending, then `cat` it to check.

Remember to write each `$` in a bcrypt hash as `$$`.
