# Project guide

An unofficial React Native SDK for Authorize.net Accept Hosted. It is not affiliated with Authorize.net.

Tasks live in a private Notion database, not in GitHub issues. Run `/task-to-pr <task number>` to take one task to one pull request.

## Rules

### Git and releases

- Never merge, push to `main`, force-push or publish to npm.
- Each task is one small pull request, ideally under 400 changed lines, not counting lock files and generated files.

### Stack

- Use TypeScript, Expo and Node.js.
- Use the Authorize.net sandbox only.

### Payments and security

- The backend sets the price and confirms every payment.
- Never commit keys or `.env` files.
- Never log card details. No card number may reach our code, logs, database or error reports.

### Honesty and privacy

- Never say something was tested if it was not.
- Keep prices, sales plans and other private BRD details out of the repo, issues and pull requests.
