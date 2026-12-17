# Bot Bridges

Four independently deployable bridges. Start in the chosen project's directory and follow its README.

| Project | Connects | Runtime |
| --- | --- | --- |
| [GrokBot QQ](grokbot-qqbot-bridge/) | QQ to an HTTP webhook | Node.js; optional Cloudflare relay |
| [GrokBot Lark](grokbot-larkbot-bridge/) | Lark to an HTTP webhook | Node.js; optional Cloudflare relay |
| [GrokBot WeChat ClawBot](grokbot-wechatclaw-bridge/) | WeChat ClawBot to an HTTP webhook | Node.js |
| [Dot QQ](dot-qqbot-bridge/) | QQ to Dot via MCP | Cloudflare Workers and Durable Objects |

Each project retains its own dependencies, configuration, tests, and license. Keep live credentials, local state, and deployment configuration out of Git. Importing the code does not change existing bots, webhooks, or deployments.
