---
name: protect-mcp-server
description: Protects an MCP server with AuthZero, so that MCP clients discover the authorization server, a person signs in and gives consent, and each call carries a token that the server checks. Use when somebody builds a remote MCP server that needs OAuth, sign-in, scopes or permissions for its tools, or when a client cannot connect to an MCP server that uses AuthZero.
---

# Protect an MCP server with AuthZero

The MCP server is an OAuth resource server. AuthZero is its authorization server. The server never shows a sign-in page and never issues a token.

## 1. Read before you write

1. Look at the server: language, MCP library, transport, which tools only read and which change something.
2. See what the MCP library already does for authorization. Most have a place for a token check and for the metadata document. Use it.
3. Read the current documentation, with `search_docs` or as Markdown:
   - https://developers.authzero.dev/mcp.md for the whole way
   - https://developers.authzero.dev/tokens.md for the check
   - https://developers.authzero.dev/client-metadata.md for which clients may connect

The documentation is newer than this skill: take addresses, names and values from it.

This is for a server that is reached over HTTP. A server over stdio runs with the rights of the person who started it and needs none of this.

## 2. Settle the identifier and the scopes

- **The identifier is the address that clients connect to,** path included, without a slash at the end: `https://mcp.example.com/mcp`. It becomes `aud` in every token and can never be changed. Confirm it with the person before you register it. It is always `https`, so for work on their own computer they need an address that leads there, such as a tunnel, registered in an application of the type `development`.
- **Few scopes, by effect.** One for reading and one for changing, for example `documents:read` and `documents:write`, is a good start. Write down which tool needs which.

## 3. Register it

Call `create` with `api`: the identifier, a name, the scopes and `mcp_server: true`. A person confirms on a page of AuthZero. Show them the address, wait, then call again with exactly the same details. `get_overview` has the names of the applications.

Without the tools, the person does this in the console, under **Resources**.

## 4. Build it

Discovery:

- [ ] Serve the metadata document without a token at the well-known address. For `https://mcp.example.com/mcp` that is `https://mcp.example.com/.well-known/oauth-protected-resource/mcp`: the path of the identifier comes after the well-known part.
- [ ] `resource` is exactly the identifier, `authorization_servers` has the issuer of the application, `scopes_supported` the scopes, and `bearer_methods_supported` is `["header"]`.
- [ ] Answer a call without a valid token with `401` and `WWW-Authenticate: Bearer resource_metadata="…"`. This has to be a real HTTP status, not an error inside a JSON-RPC answer. Without it no client starts the sign-in.

The check, on every request and also after `initialize`:

- [ ] Signature with a key from `jwks_uri` in `ISSUER/.well-known/oauth-authorization-server`, kept for some minutes and read again when a key is unknown; `typ` is `at+jwt`, and only the algorithm of this API: `ES256` unless it was changed.
- [ ] `iss` is the application, `exp` has not passed, `aud` is exactly the identifier.
- [ ] Refuse a token with `cnf.jkt` unless the DPoP proof is checked too.
- [ ] Refuse a request whose `Origin` header names a site you do not expect.
- [ ] An MCP session ID is not a sign-in. Bind it to `sub` and `client_id`, or keep no session.

For each tool:

- [ ] Let any valid token call `initialize` and `tools/list`, unless the names of the tools are a secret themselves. Check the scope before a tool runs. One scope does not include another. If it is missing, answer `403` with `error="insufficient_scope"`, the scope and `resource_metadata`, so that the client can ask the person for more.
- [ ] Check what the person may do, not only what the client may ask. A scope limits the client and gives the person nothing. Ask AuthZero for each tool: https://developers.authzero.dev/clearance/tools.md has the setup and the question. The server needs a service client of its own for it.
- [ ] Use `sub` and `tenant_id` from the token to choose the data. Never take a user or a customer from the arguments of the tool. A token without `tenant_id` belongs to no tenant: refuse it if the data belongs to tenants.
- [ ] Say in the annotations of the tool whether it only reads.
- [ ] Before a tool deletes, pays or sends, ask a person to confirm, step 3 of https://developers.authzero.dev/clearance/tools.md. That yes covers the tool, not its arguments, and the page says how to cover one exact request.

Never pass the token on to another service. It was issued for this server only. Use credentials of the server's own, or exchange the token: https://developers.authzero.dev/relay/people.md

## 5. Let clients in

A new application admits no client that was not registered. MCP clients identify themselves with a public metadata document, so the person has to set the admission policy in the console, under **Admission**: the mode `domains` with the domains they trust, such as `claude.ai`. The mode `any` is for development only.

## 6. Show that it works

1. Call the server without a token: `401` with the header.
2. Read the metadata document without a token, and compare `resource` with the registered identifier letter by letter.
3. Try a token for another audience and one without the scope: `401` and `403`.
4. Connect a real client. The person signs in and gives consent themselves.

If a client cannot connect, go through it in this order: the `401` header, the address of the document, `resource`, the admission policy, the redirect address in the client's document, `aud`. `find` and `inspect` with the type `api` show what is registered, `inspect` with the type `agent` shows whether a client is `not_admitted` or `blocked`.

Say at the end which of these you tried and what the person still has to do.
