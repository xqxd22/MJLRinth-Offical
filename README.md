# MJLRinth

An unofficial fork of the Modrinth App, a Minecraft launcher, with added **offline accounts**.

Offline accounts work in singleplayer, LAN and on servers with `online-mode=false`. They cannot join online-mode servers.

## Building

Builds run in GitHub Actions: open the **Actions** tab, choose **Build MJLRinth**, and press **Run workflow** (or push a `v*` tag). Installers are uploaded as workflow artifacts.

Local build requirements: Node (see `.nvmrc`), pnpm (via corepack), Rust, a JDK 17, and the Tauri platform dependencies. Then:

```
pnpm install
cp packages/app-lib/.env.prod packages/app-lib/.env
pnpm --filter=@modrinth/app run tauri build
```

See [NOTICE.md](./NOTICE.md) for licensing and attribution.
