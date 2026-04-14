# skybridge

A tutorial for building and previewing a Skybridge app — locally or inside a GitHub Codespace.

## Quick start

Run these commands in your terminal (the same whether you are working locally or inside a Codespace):

```bash
npm create skybridge@latest mentor-feedback-copilot
cd mentor-feedback-copilot
npm run dev
```

## Opening the app

How you open the running app depends on your environment:

| Environment | URL to open |
|---|---|
| **Local** | `http://localhost:3000/` |
| **GitHub Codespaces** | The forwarded port `3000` URL provided by Codespaces (see below) |

### Local development

Once `npm run dev` is running, open your browser and navigate to:

```
http://localhost:3000/
```

### GitHub Codespaces

When you run `npm run dev` inside a Codespace, GitHub automatically forwards port `3000` for you. **Do not use `http://localhost:3000/` directly** — instead, open the forwarded URL that Codespaces provides.

To find and open the forwarded URL:

1. In VS Code (or the Codespaces browser editor), open the **Ports** panel (View → Ports, or the "Ports" tab at the bottom).
2. Locate port **3000** in the list.
3. Click the globe icon (🌐) or the link next to port `3000` to open the forwarded URL in your browser.

Codespaces generates a URL in the form:

```
https://<your-codespace-name>-3000.app.github.dev/
```

Use that forwarded page as your Skybridge DevTools preview — it behaves exactly like `http://localhost:3000/` does in a local environment.

## Summary

The shell commands are identical in both environments:

```bash
npm create skybridge@latest mentor-feedback-copilot
cd mentor-feedback-copilot
npm run dev
```

What changes is only **how you open the app**:

- **Locally** → `http://localhost:3000/`
- **In Codespaces** → the forwarded port `3000` URL in the Codespaces Ports panel
