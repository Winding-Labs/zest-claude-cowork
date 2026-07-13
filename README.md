# Zest — Claude Desktop Extension

> [!WARNING]
> **Deprecated:** Zest no longer supports the Claude Cowork / Claude Desktop `.mcpb` integration as of July 13, 2026. Changes to Claude Cowork's session and runtime architecture made reliable session capture unavailable. This repository and its packages are retained for historical reference only; no further fixes, updates, or support will be provided. Please use one of the [supported Zest integrations](https://meetzest.com) instead.

Zest tracks your coding sessions and generates AI-powered daily standups automatically. Install the extension to sync work activity, switch workspaces, manage privacy settings, and get standup summaries — all from Claude.

## Features

- **Automatic session tracking** — Tracks only sessions started after you log in. No historical or pre-existing chat data is accessed.
- **AI-powered standups** — Generate daily standup summaries with key accomplishments, files changed, and time breakdowns
- **Multi-workspace support** — Switch between team workspaces to organize work by project or team
- **Privacy controls** — Sensitive data (API keys, tokens, secrets) is automatically redacted before sync with configurable strategies (detection, encryption, hybrid)
- **Session management** — Ignore/unignore specific sessions to control what gets synced and analyzed
- **Local-first architecture** — All data is processed locally; remote sync is optional and can be toggled on/off

## Installation

Install from the Anthropic Directory in Claude Desktop: **Settings → Extensions → Browse Directory → Zest**.

Alternatively, download the `.mcpb` file and double-click to install.

## Configuration

1. After installation, restart Claude Desktop for best experience
2. Ask Claude to log in to Zest — it will open your browser for authentication
3. Select your workspace when prompted
4. (Optional) Configure privacy settings and remote sync preferences

Remote sync is enabled by default. Use the `zest_enable` / `zest_disable` tools to toggle it.

## Examples

### Example 1: Generate a daily standup

Version lives in `package.json` (single source of truth). `manifest.json` is generated at build time by `scripts/generate-manifest.ts` from `manifest.base.json` + the package version. The version is also inlined into the binary via vite's `define` (`process.env.MCPB_VERSION`), so the compiled binary doesn't need to resolve manifest.json at runtime.

## Auto-Update

The extension includes a self-update mechanism:

1. **Periodic check** — On startup and every hour, fetches `latest.json` from Supabase Storage to compare versions. Results are cached for 1 hour in `status-cache.json`.
2. **OS notification** — When a newer version is detected, a native notification is shown (throttled to once per 4 hours).
3. **Manual trigger** — The `zest_update` tool forces a fresh version check, downloads the `.mcpb` bundle, verifies its SHA-256 checksum, extracts to a versioned subdirectory (`dist/v{version}/`), and rewrites the installed `manifest.json` entry point. The process then exits so Claude Desktop restarts the server with the new binary.
4. **Cleanup** — On startup, old versioned directories and stale temp files are removed.

### Deploying an update

```bash
bun run pack:dev                      # Build bundle (dev env)
bun run deploy:dev -- "0.0.3" "claude-desktop-ext-dev-0.0.3-*.mcpb"
```

The deploy script uploads the bundle to Supabase Storage and creates `latest.json` with the version, download URL, and SHA-256 checksum.
**User prompt:** "Generate my standup for today"

**Expected behavior:**
1. Zest authenticates with the server and triggers standup generation
2. AI analyzes all tracked coding sessions from today
3. The standup is generated on your profile at app.meetzest.com with:
   - Key accomplishments and tasks worked on
   - Files and projects touched
   - Time breakdown across sessions

### Example 2: Check Zest status and sync health

**User prompt:** "What's my Zest status?"

**Expected behavior:**
1. Zest checks authentication, workspace, and sync state
2. Returns a status report showing:
   - Login status and session expiry
   - Current workspace name
   - Sync stats (messages synced, last sync time)
   - Number of ignored sessions
   - Any pending or failed sync items

### Example 3: Configure privacy settings

**User prompt:** "Enable aggressive privacy mode and add *.env to exclusions"

**Expected behavior:**
1. Zest updates privacy settings to use aggressive pattern matching
2. Adds `*.env` to custom exclusion patterns
3. Returns updated privacy configuration showing:
   - Current approach (detection/encryption/hybrid)
   - Aggressive mode status
   - Active exclusion patterns
   - Stats on redacted items

### Example 4: Manage session tracking

**User prompt:** "Ignore the current session — I'm working on something private"

**Expected behavior:**
1. Zest adds the current session to the ignore list
2. The session is immediately excluded from sync and standup analysis
3. Confirms the session is now ignored with its title

## Privacy Policy

This extension collects coding session data (messages, tool uses, session metadata) to generate standup summaries and track developer activity. Only sessions started after login are tracked — the extension never accesses previous chats or historical data.

For complete privacy information, see our privacy policy: https://meetzest.com/privacy

### Data Collection
- Session messages and tool uses from new sessions started after login (no historical data)
- Session metadata (start time, duration, title)
- User profile and workspace information
- Analytics events (PostHog)

### Data Controls
- Privacy settings with configurable redaction strategies (detection, encryption, hybrid)
- Aggressive mode for broader pattern matching
- Custom glob exclusion patterns (e.g., `*.env`, `*.secret.js`)
- `.gitignore` and `.zest.rules` file pattern support
- Session ignore/unignore for selective exclusion
- Remote sync toggle — disable to keep all data local
- All data processing happens locally first; sync is optional

## Support

- **Email:** support@meetzest.com
- **Website:** https://meetzest.com

