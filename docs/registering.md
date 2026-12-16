# Registering a connection in Boneyard

These steps are for the Boneyard **Workspace admin**. Server owners should read
them too, so they know what to hand over: the URL, the optional `server.json`,
and any secrets the headers need.

## Before you start

- The server is deployed and reachable from the Boneyard host (see
  [deploying.md](deploying.md)).
- `kit check <url> --token-file <file>` passes from the Boneyard host or its
  network.
- You know which agents should use it and who is allowed to see its data.

## Steps

1. **Open** Workspace administration → **Integrations** → **Add connection**.
2. **Import settings if available.** Select **Import an MCP Registry server.json**,
   paste the JSON and select **Use its remote settings**. Check the URL and
   headers before entering secrets. Importing replaces the draft headers.
3. **Check the details.** Enter or confirm the title, description and ID.
   Start the ID with a lowercase letter and use lowercase letters, digits
   and single hyphens between words (up to 32 characters). Keep it short,
   like `helpdesk`, because agents see it in every tool name.
4. **Check the Streamable HTTP URL and headers.** For example, use
   `http://example-tickets:8750/mcp` on the private Docker network or
   `https://tickets-mcp.example.com/mcp` elsewhere. For manual setup, select
   **Use a connection token** for bearer authentication. Use **Add header**
   or **Add secret header** for additional headers.
5. **Set the secrets.** Choose one of the following options.
   - Select **Generate connection token**. Boneyard creates a random connection token, saves
     it in its secret store and shows it **once**. Where the server's operator
     can read that store (see [where secrets live](#where-secrets-live)), they
     install it from there as `CONNECTION_TOKEN_FILE` (or the equivalent) and
     nobody copies it by hand. Otherwise, copy it to the server owner once.
   - Select **Enter secret** to use a value from the server owner, then select
     **Save secret to Bitwarden**. For a bearer header with a configured
     `Bearer ` prefix, enter just the token.

   Secrets go into Boneyard's secret store through a write-only form. Nobody,
   admins included, can read them back later. To replace a secret, enter a new
   one.
6. **Choose whether to send caller context.** Turn it on only if the server
   uses it (for attribution or its own audit) and the server owner has set
   their server to trust it. It sends the agent, run, channel and person
   (including email) with every call. See the [contract](contract.md#4-caller-context-optional-boneyard--headers).
7. Select **Save connection**. The gateway discovers tools within a minute.
   To retry, open **Overview** and select **Refresh** under **Test and refresh**.
   Errors show as unreachable,
   authentication failed, protocol error or invalid tool list.
8. Open **Tools**. Every tool arrives **new** and **Off**. For each
   one, read the description and input schema, look at the suggested mode
   (read gets Allow, write gets Ask, destructive or unannotated gets Off),
   then set **Off**, **Ask** or **Allow**.
9. Open **Access** to grant the connection to the intended agents. Only
   reviewed tools in Ask or Allow mode are eligible. [Run type](concepts.md#off-ask-and-allow)
   can further restrict access. Check **Activity** after the first call.

## Afterwards

- **Tool changes:** when the server adds a tool or changes an existing one
  (name, description, schema or annotations), the tool shows as **new** or
  **changed** and stays Off until you review it again.
- **Revoking:** turning off a grant, a tool or the whole connection takes
  effect on the next call.
- **Rotating the token:** generate a new one, give it to the server owner, and
  save when they are ready. Calls fail with an authentication error until both
  sides match.
- **Long-running tools:** agents can follow a tool in **Allow** mode to wait
  for long work ([long-running.md](long-running.md)). A server that runs some
  tools as MCP tasks serves them on their own endpoint (the reference server
  uses `/mcp-tasks`); register that URL as a second connection with the same
  token, review its tools and grant it like any other.
- **Two audiences, one server:** add a second connection with its own id, URL
  or token, and its own grants. Don't share one connection between audiences
  that may see different data.

## Where secrets live

Keep three kinds of secret apart. With Bitwarden Secrets Manager, which
Boneyard uses, that means separate projects and a separate machine account for
whoever installs servers:

| Secret | Store it in | Who can read it |
| --- | --- | --- |
| Connection token (Boneyard to your server) | An integration-tokens project that Boneyard's admin marks as a System core project | Boneyard (read and write, because it generates tokens) and the server operator (read) |
| Backend credentials (your server to its backend: API keys, certificates, service-account passwords) | An integration-credentials project | The server operator only, never Boneyard |
| Boneyard's own secrets | Boneyard's own System core project | Boneyard only |

- Boneyard's machine account needs write access to the integration-tokens
  project, or generating a token fails.
- The server operator's machine account token stays where servers are
  installed, for example a root-only file on the host. It never goes into
  Boneyard, the repository or chat.
- Windows services that use a gMSA or another built-in identity may need no
  backend credential at all.

The Boneyard operator's runbook has the full setup, including the exact
permissions and how to rotate a secret.

