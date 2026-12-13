# VisionClaude on Windows (no Mac)

1. The iPhone app is built by GitHub Actions (Actions tab, "Build iOS app (unsigned IPA)", Run workflow).
   Download the `VisionClaude-ipa` artifact and unzip it to get `VisionClaude.ipa`.
2. Install iTunes (Apple's version from apple.com, not the Microsoft Store one) and Sideloadly.
3. Plug in the iPhone, open Sideloadly, drag in `VisionClaude.ipa`, enter your Apple ID, Start.
4. On the iPhone: Settings > Privacy & Security > Developer Mode > On (restart).
   Then Settings > General > VPN & Device Management > trust your Apple ID.
5. On the PC, install Bun (powershell -c "irm bun.sh/install.ps1 | iex"), then in this repo:
   cd ClaudeVision/channel && bun install
6. Point Claude Code's .mcp.json at the Windows path of ClaudeVision/channel/server.ts and run:
   claude --dangerously-load-development-channels "server:visionclaude"
7. Open http://localhost:18790 for the token, enter PC IP / 18790 / token in the app.
   Allow Bun through Windows Firewall on Private networks.
