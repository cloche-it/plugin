# Cloche plugin

Publish and share apps built with AI, and find what others built, with company security and data policies enforced on every version.

## Install

Ask your agent to follow the [Cloche setup instructions](https://cloche.dev/agent-setup/prompt.md). It will connect the MCP server and verify the connection.

In Claude Code, add this repository as a marketplace with `/plugin marketplace add cloche-it/plugin`, then install with `/plugin install cloche@cloche`.

In Codex, add the repository with `codex plugin marketplace add cloche-it/plugin`, then install Cloche from `/plugins`.

In other clients that support Agent Plugins, install this repository as a plugin. Complete the browser sign-in. If the tools do not appear, start a new chat.

You can also add `https://mcp.cloche.dev/mcp` as an MCP server. This connects the tools without installing the bundled skill.

## What the tools can do

The plugin connects your agent to Cloche's MCP server. Its tools act as you, with your access. Your agent uses them to:

- **Publish.** Put a new app online, or publish a new version of one. A new version replaces the live one, and can change or remove the app's files. Earlier versions are kept. The agent can also reserve an address, upload images and fonts, and change an app's name or address.
- **Change who can open an app.** Make an app public to anyone on the web, open it to anyone who signs up for Cloche, or make it private again. Making it private stops every share link. Create a share link that works without sign-in, or stop one. Invite a person to use or edit an app, or take their access back.
- **Send email.** Inviting a new email address sends that person an invitation from Cloche. An invitation can also ask them to join your organization. An app can be set to email people when a record is assigned to them or mentions them, so adding or editing a record can send an email.
- **Add and change records.** Add a record to an app, or overwrite fields in one. The old values of those fields are not kept.
- **Ask for data.** Request data from another service or a company database, including changes the app may make there, such as adding, changing or removing a row. You approve the exact data and changes on a Cloche page first.
- **Suggest company definitions.** Propose a definition for your organization. Nothing changes until an owner accepts it.
- **Read.** List your apps, and read their files, status, records and who has access.

You delete an app yourself in Cloche. No tool makes a payment or a purchase.

## Data and privacy

The plugin is a skill and an MCP server setting. It runs no scripts or hooks. Your agent talks to Cloche's MCP server, `https://mcp.cloche.dev/mcp`. Images and other binary files may go to a Cloche upload address that server returns. The agent sends:

- The app: its files, name, address, icon and data schema, and a line on what it is for or what changed.
- A short note on the work, so another chat can pick it up. The tools tell the agent to leave out the chat transcript, credentials and the data people saved in the app.
- When you share an app, the email address or name of each person you invite.
- When an app needs data from another service, the service's name or address and a line on the data it needs. For a company database, the agent may also suggest one table, its columns, filters and changes, never a statement. Cloche sends you a link, and you pick the exact data on a Cloche page. Nothing is read before you choose. Each time the app loads that data, Cloche makes the calls you picked with the viewer's own access. If the owner keeps a copy instead, Cloche makes the calls with the owner's access, stores the result and shows that copy to everyone who can open the app.
- When you add or change an app's records, the fields you send.

See the [privacy policy](https://cloche.dev/privacy/).

## Support

hi@cloche.dev
