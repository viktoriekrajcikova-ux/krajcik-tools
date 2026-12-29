# krajcik-tools

A Claude Code plugin that tests your web app for you. It writes test scenarios, clicks through them in a browser and shows the results on a dashboard.

You need Windows, Claude Code, Node.js 20+ and Google Chrome.

## Install

```
/plugin marketplace add viktoriekrajcikova-ux/krajcik-tools
/plugin install qa@krajcik-tools
/reload-plugins
```

## Use

**1. Write scenarios** from a short description. They are saved to `docs/scenarios.md`.

```
/qa:scenarios Sign in with e-mail and password
```

**2. Run them** on your app.

```
/qa:run docs/scenarios.md http://localhost:3000
```

**3. See the results** in `.qa/index.html`.

## Sign-in

If a scenario needs to sign in, put a test account in `.qa/.env`. Claude can read this file, so never use a real account.

```
USER=demo@example.com
PASSWORD=your-test-password
```
