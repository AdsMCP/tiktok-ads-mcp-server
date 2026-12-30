# TikTok Ads MCP Server

Find campaigns spending without conversions, compare weekly performance, and check Pixel activity from Claude Code, Claude Desktop, or Cursor.

**[Run locally](#prerequisites)** · Free, MIT, 20 read-only tools. Your TikTok token stays on your machine. Requires Python, `uv`, and a TikTok developer app.

## Claude Code quick start (hosted)

No developer app or Python required. The [14-day read-only trial](https://adsmcp.com/?utm_source=github&utm_medium=readme&utm_campaign=tiktok_ads_mcp_server&utm_content=hero_trial#pricing) covers one ad account and 100 calls per day.

```bash
claude mcp add --transport http adsmcp https://adsmcp.com/mcp
claude mcp login adsmcp
```

Run both commands in your project directory. The second command opens your browser so you can sign in to AdsMCP with Google. When you’re ready to query your ad data, follow the TikTok authorization link to connect your TikTok Ads account. [Claude Code setup guide](https://adsmcp.com/connect-tiktok-ads-to-claude/?utm_source=github&utm_medium=readme&utm_campaign=tiktok_ads_mcp_server&utm_content=claude_setup#claude-code)

**Try this first**

> Show my available TikTok ad accounts and ask which one to use. For the last 7 complete days in that account’s time zone, rank campaigns by spend. Show spend, clicks, and CTR for the top five. Use read-only tools.

## Three workflows to try

### 1. Explain a week-over-week change

> Compare the last 7 complete days with the previous 7 in the same account. Show total spend and clicks for each week. Rank campaigns by absolute change in spend, show the signed difference in account currency, and flag new campaigns separately.

### 2. Investigate wasted spend

> For the last 7 complete days, find campaigns with spend, clicks, and zero reported conversions. Drill into the highest-spend match by ad group and then ad. Show the evidence at each level. Treat missing conversions as unknown. Suggest one check before changing any budget. Do not edit anything.

Locally, `tiktok_ads_wasted_spend_audit` checks all three levels in one call.

### 3. Check tracking before pausing ads

> List my Pixels and ask which one to inspect. Compare its event counts for yesterday and the day before. Which events dropped while others stayed active? Separate missing data from reported zeros and suggest a tracking check before blaming the creative.

Local tools: `tiktok_ads_get_pixel_list` and `tiktok_ads_get_pixel_event_stats`. See the [Implementation Audit](#implementation-audit) for the TikTok Marketing API endpoints.

## Local or Hosted

Two different things share the AdsMCP name. This repository is the local one.

| | This repository (local) | [AdsMCP hosted](https://adsmcp.com/?utm_source=github&utm_medium=readme&utm_campaign=tiktok_ads_mcp_server&utm_content=comparison) |
| --- | --- | --- |
| Runs | On your machine, over stdio | Remote MCP server, nothing to install |
| Setup | Python, `uv`, your own TikTok developer app | Sign in with Google |
| Tools | 20, read-only | [245 TikTok Ads tools](https://adsmcp.com/tools/tiktok-ads/?utm_source=github&utm_medium=readme&utm_campaign=tiktok_ads_mcp_server&utm_content=tool_catalog) · 121 read-only and 124 optional write tools |
| Writes | None | Pro and Agency, only after the account owner opts in |
| Shopify | — | Orders joined to TikTok spend, for ROAS on real revenue |
| Price | Free, MIT | 14-day free trial, then paid |

[Hosted setup for other MCP clients](https://adsmcp.com/onboarding/?utm_source=github&utm_medium=readme&utm_campaign=tiktok_ads_mcp_server&utm_content=onboarding)

### Hosted plans

| Plan | Monthly price (USD) | TikTok ad accounts | Tool calls per day | Access |
| --- | --- | ---: | ---: | --- |
| Free trial (14 days) | Free | 1 | 100 | Read-only |
| Starter | $29 | 1 | 300 | Read-only |
| Pro | $79 | 10 | 2,000 | Optional writes |
| Agency | Custom | 15 by default | 10,000 by default | Optional writes |

[Hosted pricing and current limits](https://adsmcp.com/?utm_source=github&utm_medium=readme&utm_campaign=tiktok_ads_mcp_server&utm_content=plans#pricing) apply to the remote service only. The rest of this README covers local setup.

## What This Server Does

- **Authentication**: Start and complete TikTok Ads OAuth from an MCP client.
- **Campaign lookup**: List campaigns, inspect campaign details, list ad groups, and inspect ads.
- **Performance analytics**: Pull campaign, ad group, ad, and audience metrics for common date ranges.
- **Audience and account data**: Retrieve custom audiences, advertiser info, location IDs, pixels, and pixel event stats.
- **Read-only operation**: The public MCP tool registry does not expose campaign creation, ad group creation, creative upload, or other write operations.


## Prerequisites

You need:

- Python 3.10 or newer
- [`uv`](https://docs.astral.sh/uv/) for dependency management
- A TikTok For Business account with Marketing API access
- A TikTok developer app with an App ID and App Secret
- An MCP client that supports local stdio servers, such as Claude Desktop

### Install uv

macOS and Linux:

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

Windows PowerShell:

```powershell
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
```

After installation, confirm that `uv` is available:

```bash
uv --version
```

Find the absolute path to `uv` before configuring a desktop MCP client:

macOS and Linux:

```bash
whereis uv
which uv
```

Use the path returned by `whereis uv` or `which uv` as the MCP `command` value if your client cannot find `uv` by name.

Windows PowerShell:

```powershell
where.exe uv
```

Common paths are:

- macOS/Linux: `/Users/<your-name>/.local/bin/uv`
- Windows: `C:\\Users\\<your-name>\\.local\\bin\\uv.exe`

## Install Locally

Clone the repository and install dependencies:

```bash
git clone https://github.com/AdsMCP/tiktok-ads-mcp-server.git
cd tiktok-ads-mcp-server
uv sync
```

Find the absolute path to the project directory. You will use this path in the MCP config as the `uv --directory` value:

macOS and Linux:

```bash
pwd
```

Windows PowerShell:

```powershell
Get-Location
```

Verify that the project environment can import MCP:

```bash
uv run python -c "from mcp.server import Server; print('ok')"
```

You should see:

```text
ok
```

### Configure Claude Code locally

After configuring your developer credentials, run this from the repository root on macOS or Linux. Choose this instead of the hosted command above to call TikTok directly from your machine.

```bash
claude mcp add --transport stdio tiktok-ads-local -- uv --directory "$PWD" run python run_server.py
```

Open Claude Code in the same project and follow the [authentication flow](#authentication-flow).

## Important: Use uv to Run the Server

Do not configure your MCP client to run this server with system `python` or `python3` unless you have manually installed all dependencies into that exact Python environment.

Use this:

```bash
uv run python run_server.py
```

Not this:

```bash
python run_server.py
python3 run_server.py
```

Why: MCP desktop apps often launch a different Python than the one you use in your terminal. If that Python does not have the `mcp` package installed, the server exits with:

```text
No module named 'mcp'
```

`uv run` makes the MCP client use this project's dependency environment.

## Configure Claude Desktop

Claude Desktop reads its MCP server config from:

macOS:

```text
~/Library/Application Support/Claude/claude_desktop_config.json
```

Windows:

```text
%APPDATA%\\Claude\\claude_desktop_config.json
```

Linux paths vary by distribution and client package, but they are usually under:

```text
~/.config/Claude/
```

### macOS / Linux Config

Use `uv --directory` so the server starts from the project directory even if your MCP client does not apply `cwd` correctly.

To fill in `"/absolute/path/to/tiktok-ads-mcp-server"`, open a terminal in the cloned repository and run:

```bash
pwd
```

Use the printed value as the `--directory` argument. If Claude cannot find `uv`, replace `"uv"` with the absolute path from `whereis uv` or `which uv`, such as `"/Users/yourname/.local/bin/uv"`.

```json
{
  "mcpServers": {
    "tiktok-ads": {
      "command": "uv",
      "args": [
        "--directory",
        "/absolute/path/to/tiktok-ads-mcp-server",
        "run",
        "python",
        "run_server.py"
      ],
      "env": {
        "TIKTOK_APP_ID": "your_app_id",
        "TIKTOK_APP_SECRET": "your_app_secret"
      }
    }
  }
}
```

### Windows Config

Use escaped backslashes in JSON paths. To find the project path, open PowerShell in the cloned repository and run:

```powershell
Get-Location
```

Use the printed value as the `--directory` argument, with each `\` escaped as `\\` in JSON:

```json
{
  "mcpServers": {
    "tiktok-ads": {
      "command": "uv",
      "args": [
        "--directory",
        "C:\\path\\to\\tiktok-ads-mcp-server",
        "run",
        "python",
        "run_server.py"
      ],
      "env": {
        "TIKTOK_APP_ID": "your_app_id",
        "TIKTOK_APP_SECRET": "your_app_secret"
      }
    }
  }
}
```

If Claude cannot find `uv` on Windows, use the full path:

```json
"command": "C:\\Users\\yourname\\.local\\bin\\uv.exe"
```

After editing the config, fully restart Claude Desktop.

## TikTok App Setup

1. Go to the [TikTok For Business Developer Portal](https://business-api.tiktok.com/).
2. Create or open a developer app.
3. Copy the App ID and App Secret.
4. Make sure the redirect URI configured in your TikTok app matches the redirect URI used by this server. By default, this project uses:

```text
https://adsmcp.com
```

5. Add the App ID and App Secret to your MCP client config under `env`.

## Authentication Flow

Once the MCP server is connected:

1. Run `tiktok_ads_login` from your MCP client.
2. Open the authorization URL returned by the tool.
3. Approve access in TikTok.
4. Copy the `code` parameter from the redirect URL.
5. Run `tiktok_ads_complete_auth` with that code.
6. Run `tiktok_ads_auth_status` to confirm the account is authenticated.

## Token Storage and Security

After OAuth completes, TikTok access and refresh tokens are stored locally under:

```text
~/.tiktok_ads_mcp/tokens.json
```

This file is what lets the local MCP server call TikTok Marketing API after you authenticate. Treat it like a password:

- Do not commit it to Git or share it in issue reports.
- Keep it on your own machine and protect it with your normal OS account permissions.
- Remove it if you want to disconnect the local server from your TikTok account.

The local server stores tokens only for the TikTok account you authorize, and only so it can make authenticated TikTok API calls for that account.

## Tools

The local server currently exposes the following tools through its MCP registry.
This list is the source of truth for the open-source package.

### Authentication

- `tiktok_ads_login` - Start TikTok Ads OAuth authentication.
- `tiktok_ads_complete_auth` - Complete OAuth using the authorization code.
- `tiktok_ads_auth_status` - Check current authentication status.
- `tiktok_ads_switch_ad_account` - Switch to a different advertiser account.

### Campaign Management

- `tiktok_ads_get_campaigns` - Retrieve campaigns for the advertiser account.
- `tiktok_ads_get_campaign_details` - Get details for a specific campaign.
- `tiktok_ads_get_adgroups` - Retrieve ad groups for a campaign.
- `tiktok_ads_get_adgroup_details` - Get details for a specific ad group.
- `tiktok_ads_get_ads` - Retrieve ads by campaign, ad group, ad ID, or status.
- `tiktok_ads_get_ad_details` - Get details for a specific ad.

### Performance and Analytics

- `tiktok_ads_get_campaign_performance` - Get campaign-level metrics.
- `tiktok_ads_get_adgroup_performance` - Get ad group-level metrics.
- `tiktok_ads_get_ad_performance` - Get ad-level metrics.
- `tiktok_ads_get_audience_breakdown` - Break down campaign, ad group, or ad performance by audience dimension.
- `tiktok_ads_wasted_spend_audit` - Run a read-only audit for spend and clicks without conversion signal.

### Creative and Audience

- `tiktok_ads_get_custom_audiences` - List custom audiences.
- `tiktok_ads_get_advertiser_info` - Get account-level advertiser details such as currency, timezone, status, industry, country, and creation time.
- `tiktok_ads_get_location_info` - Resolve TikTok targeting location IDs.
- `tiktok_ads_get_pixel_list` - List pixels attached to the advertiser account.
- `tiktok_ads_get_pixel_event_stats` - Get pixel event activity for a date range.

## Implementation Audit

Current MCP tools are only listed when they are wired to real OAuth, local token
state, or TikTok Marketing API calls. This repository does not expose placeholder
or mock tools.

| Tool | Backing implementation |
| --- | --- |
| `tiktok_ads_login` | Starts TikTok OAuth and returns an authorization URL. |
| `tiktok_ads_complete_auth` | Exchanges an OAuth code for TikTok tokens and stores them locally. |
| `tiktok_ads_auth_status` | Checks local configuration and saved token state. |
| `tiktok_ads_switch_ad_account` | Switches the active local advertiser account after authentication. |
| `tiktok_ads_get_campaigns` | Calls TikTok Marketing API `campaign/get/`. |
| `tiktok_ads_get_campaign_details` | Calls TikTok Marketing API `campaign/get/` with `campaign_ids` filtering. |
| `tiktok_ads_get_adgroups` | Calls TikTok Marketing API `adgroup/get/`. |
| `tiktok_ads_get_adgroup_details` | Calls TikTok Marketing API `adgroup/get/` with `adgroup_ids` filtering. |
| `tiktok_ads_get_ads` | Calls TikTok Marketing API `ad/get/`. |
| `tiktok_ads_get_ad_details` | Calls TikTok Marketing API `ad/get/` with `ad_ids` filtering. |
| `tiktok_ads_get_campaign_performance` | Calls TikTok Marketing API `report/integrated/get/` at campaign level. |
| `tiktok_ads_get_adgroup_performance` | Calls TikTok Marketing API `report/integrated/get/` at ad group level. |
| `tiktok_ads_get_ad_performance` | Calls TikTok Marketing API `report/integrated/get/` at ad level. |
| `tiktok_ads_get_audience_breakdown` | Calls TikTok Marketing API `report/integrated/get/` with `report_type=AUDIENCE`. |
| `tiktok_ads_wasted_spend_audit` | Read-only workflow that calls `campaign/get/`, `adgroup/get/`, and `report/integrated/get/`. |
| `tiktok_ads_get_custom_audiences` | Calls TikTok Marketing API `dmp/custom_audience/list/`. |
| `tiktok_ads_get_advertiser_info` | Calls TikTok Marketing API `advertiser/info/` and enriches with recent spend dates from `report/integrated/get/`. |
| `tiktok_ads_get_location_info` | Calls TikTok Marketing API `tool/targeting/info/`. |
| `tiktok_ads_get_pixel_list` | Calls TikTok Marketing API `pixel/list/`. |
| `tiktok_ads_get_pixel_event_stats` | Calls TikTok Marketing API `pixel/event/stats/`. |

## Roadmap

Planned areas:

- Broader GMV Max campaign coverage.
- Safe write operations for campaigns, ad groups, ads, and assets.
- Creative and asset management.
- Full async report lifecycle: create, status, and download.
- Targeting discovery and audience management.

## Troubleshooting

### Failed to spawn process: No such file or directory

The MCP client cannot find the command you configured.

Fix:

- Use `"command": "uv"` if `uv` is on the app's PATH.
- Otherwise use the full path, for example:

```json
"command": "/Users/yourname/.local/bin/uv"
```

### No module named 'mcp'

You are running the server with system Python instead of the project's environment.

Fix your MCP config to use:

```json
"command": "uv",
"args": ["--directory", "/path/to/tiktok-ads-mcp-server", "run", "python", "run_server.py"]
```

Then run:

```bash
cd /path/to/tiktok-ads-mcp-server
uv sync
```

### can't open file '//run_server.py'

Your MCP client started `uv`, but it did not run the command from the project directory.

Fix your MCP config to put the project directory in the `uv` arguments instead of relying on `cwd`:

```json
"command": "uv",
"args": ["--directory", "/path/to/tiktok-ads-mcp-server", "run", "python", "run_server.py"]
```

### Missing TikTok API credentials

The server did not receive `TIKTOK_APP_ID` or `TIKTOK_APP_SECRET`.

Fix:

- Add both values under `env` in your MCP client config.
- Restart your MCP client after changing the config.

### OAuth succeeds, but tools still say unauthenticated

Check whether the token file exists:

```bash
ls ~/.tiktok_ads_mcp/tokens.json
```

If you want to restart authentication, remove the token file and run `tiktok_ads_login` again:

```bash
rm ~/.tiktok_ads_mcp/tokens.json
```

### Claude Desktop still shows the old error after config changes

Fully quit and reopen Claude Desktop. On macOS, closing the window is not always enough.

## Security Notes

- Do not commit `.env`, token files, App Secrets, or OAuth codes.
- Keep `~/.tiktok_ads_mcp/tokens.json` private.
- Use a TikTok developer app with only the permissions you need.
- This local server is read-only. The hosted service requires an eligible plan and explicit account-owner approval to enable write tools.

## Development

Install dependencies:

```bash
uv sync
```

Run tests:

```bash
uv run --extra dev pytest
```

Run the server manually:

```bash
uv run python run_server.py
```

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE) for details.

## Support

For issues and questions, please create an issue in this repository.
