# PostDeputy plugin

Skills for planning, writing and scheduling social posts in your brand's voice with
[PostDeputy](https://postdeputy.com), plus the connection to PostDeputy's MCP server.
Every post and reply your assistant writes waits in your workspace's approval queue
unless you have chosen fully automatic approval.

## Skills

| Skill | Ask for example |
| --- | --- |
| `plan-week` | "Plan next week's posts for our accounts" |
| `repurpose-link` | "Turn this article into posts for every account: https://…" |
| `reply-to-comments` | "Go through today's comments and draft replies" |

## Install

**Claude Code**

```sh
claude plugin marketplace add postdeputy/postdeputy-plugin
claude plugin install postdeputy@postdeputy
```

The first tool call opens PostDeputy's sign-in in your browser, where you choose the
workspace and accounts the assistant may use.

**Other assistants:** add `https://mcp.postdeputy.com/mcp` as a connector, then copy the
folders under `skills/` into your assistant's skills folder.

## Licence

MIT. See [LICENSE](LICENSE). The licence covers this plugin's files, not the PostDeputy
service, which needs a PostDeputy account.

## For maintainers

This plugin is developed in PostDeputy's main repository; github.com/postdeputy/postdeputy-plugin
is a copy of that folder. Tool and field names
in the skills are checked against the server by `apps/mcp/src/agent-plugin.test.ts`.
See `docs/mcp/directory-listing.md` in the main repository.
