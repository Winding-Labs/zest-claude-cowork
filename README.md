# Zest for Claude Cowork — Archived

> [!IMPORTANT]
> Zest for Claude Cowork was retired on July 13, 2026. This integration is no longer supported, maintained, or distributed. Do not install or continue using old `.mcpb` packages from this repository or its releases.

## Project status

| | Status |
| --- | --- |
| Product support | Ended |
| Maintenance and security updates | Ended |
| New releases | Ended |
| Existing downloads | Unsupported; removal in progress |
| Repository purpose | Historical reference only |

This repository is retained as a historical record and is being archived. Issues, pull requests, feature requests, and support requests for the Claude Cowork integration will not be accepted.

## Why this integration was retired

Changes to Claude Cowork's session and runtime architecture made reliable session capture unavailable to this integration. Continuing to distribute it could result in incomplete or inaccurate activity in Zest, so we decided to retire the integration instead of presenting unreliable tracking data.

This retirement applies only to the Claude Cowork / Claude Desktop `.mcpb` integration. Zest itself and the supported integrations listed below remain available.

## What this means

- No further features, fixes, compatibility updates, or security patches will be released.
- Existing `.mcpb` packages and release artifacts are unsupported and may be removed without notice.
- The integration may stop working as Claude Desktop and Claude Cowork evolve.
- Previously synced sessions remain subject to your Zest workspace's normal retention and privacy settings.
- Historical Cowork activity already stored in Zest can remain visible, but no new Cowork activity should be expected to sync reliably.

## Existing users

We recommend removing the integration:

1. If it is still operational, ask Claude to log you out of Zest.
2. In Claude Desktop, open **Settings → Extensions**.
3. Find **Zest** and uninstall it.
4. Restart Claude Desktop.

You can optionally remove the integration's local state after uninstalling it:

- macOS and Linux: `~/.claude-mcpb-zest/`
- Windows: `%USERPROFILE%\.claude-mcpb-zest\`

Deleting this directory permanently removes local settings, logs, authentication state, and any data still waiting to sync. It does not delete data that was already synced to Zest.

For questions about privacy, retention, or deleting previously synced data, see the [Zest Privacy Policy](https://meetzest.com/privacy) or contact [support@meetzest.com](mailto:support@meetzest.com).

## Supported alternatives

To continue tracking coding activity with Zest, migrate to one of the actively supported integrations:

- [Zest for Claude Code](https://github.com/Winding-Labs/zest-claude)
- [Zest for OpenAI Codex](https://github.com/Winding-Labs/zest-codex)
- [Zest for Visual Studio Code](https://marketplace.visualstudio.com/items?itemName=winding-ai.zest-vscode)
- [Zest for Hermes](https://github.com/Winding-Labs/zest-hermes)

Visit [meetzest.com](https://meetzest.com) for current product and installation information.

## Support boundary

The Zest team cannot troubleshoot, repair, or provide installation help for this archived Claude Cowork integration. We can still help with migration to a supported integration and with questions about your Zest account or previously synced data.

- **Email:** [support@meetzest.com](mailto:support@meetzest.com)
- **Website:** [https://meetzest.com](https://meetzest.com)

Thank you to everyone who used Zest with Claude Cowork and shared feedback with us.
