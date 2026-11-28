# PK Connector

Ask Claude about your Quickbase apps in plain words. PK Connector reads your own Quickbase apps using your own Quickbase access, so Claude can only see what you are allowed to see and what your organization's administrators have made available.

## What this plugin adds

- **The PK Connector connector.** One remote MCP server at `https://qb.primarykey.app/mcp`. This is the only address the plugin talks to.
- **Three skills.** Skills are plain-text instructions for Claude and contain no code:
  - `read-quickbase-data` finds your apps and tables and looks up, filters, lists and counts records.
  - `quickbase-big-tables-and-totals` gets counts, grouped counts and totals on large tables without pulling every record into the chat.
  - `write-quickbase-records` creates or updates records, wherever your organization has turned writing on.

The plugin has no hooks, scripts, commands or agents. It does not read files or environment variables on your computer.

## What is sent, and where

When you ask a question, Claude calls the PK Connector server. The server makes the request to Quickbase using the personal Quickbase token you connected in PK Connector. The token is stored encrypted on the server. Claude never sees it, and it never appears in your chat.

Each tool call is recorded in an audit log that your organization's administrators can read. An entry holds who made the call, when, which tool and tables, and the outcome. It does not hold your chat. Depending on your organization's audit setting, it may also hold the call's arguments with secrets removed. When a write is allowed, the entry also holds the values being written and the prior values of the fields being changed.

Read more in the [privacy policy](https://qb.primarykey.app/docs/control-and-trust/privacy-policy).

## Before you start

You need a PK Connector account, which comes from an invite from your organization, and a Quickbase user token that you paste into the **My connection** page in PK Connector. Step-by-step instructions are in the [PK Connector guide](https://qb.primarykey.app/docs/start-here/connect-to-claude).

## Connect

After you add the plugin in Claude, choose **Connect** on PK Connector and sign in with your PK Connector email and password. On the **Allow** screen, check that it names your organization, then press **Allow**. Then ask a question, such as "What Quickbase apps do I have?"

## License

MIT. See `LICENSE`.
