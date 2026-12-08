### What this package installs

A dashboard tile that links out to [Resend](https://resend.com) — the email
API service for developers. No local service is run: nginx answers with a
302 redirect to `https://resend.com/`, and the portal shows a Resend logo
tile.

### Features

- Portal tile with the Resend logo, quicklink to resend.com
- Pure nginx redirect — no app process, no database
