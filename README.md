# Finnances

A public pocket-money dashboard demo with example jobs, spending, savings goals, and parent-mode controls.

The demo PIN is **1234**. It is public and provides no security. Data is saved only in the current browser and is not synced or backed up. Do not enter private information. The demo uses a separate storage key from the original app, so it does not migrate or overwrite existing data.

## Local development

Use a supported Node.js version compatible with the lockfile. On Windows, use `npm.cmd` if PowerShell blocks `npm.ps1`.

```powershell
npm.cmd ci
npm.cmd run dev
```

To check the production build and lint:

```powershell
npm.cmd run build
npm.cmd run lint
npm.cmd run preview
```

The `dist` directory contains the static site. See the deployment guide in the separate `dwiz-web-home` project for the planned subdomain hosting.
