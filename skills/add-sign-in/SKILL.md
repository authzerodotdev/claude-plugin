---
name: add-sign-in
description: Adds sign-in with AuthZero to an application - the authorization code flow with PKCE, the callback, the session of the application, sign-out, and the token check in its API. Use when somebody wants users to sign in, log in or sign up with AuthZero, wants to replace their own login or another identity provider with it, or gets an OAuth or OpenID Connect error from an AuthZero tenant.
---

# Add sign-in with AuthZero

AuthZero hosts the sign-in pages. The application sends the browser there and gets it back with a code. Build no password form and no sign-in page.

## 1. Read before you write

1. Look at the application: language, framework, where sessions live, which routes need a signed-in person, whether there is a separate API.
2. Look for a maintained OpenID Connect library that the framework already uses. Prefer it to code of your own.
3. Read the current documentation. Ask `search_docs`, or read these pages as Markdown:
   - https://developers.authzero.dev/quickstart.md has a complete example without a library
   - https://developers.authzero.dev/openid-connect.md for the ID token
   - https://developers.authzero.dev/oauth.md for every parameter and error
   - https://developers.authzero.dev/tokens.md for the check in an API

The documentation is newer than this skill: take addresses, names and values from it.

## 2. Settle three things

Ask the person only for what you cannot find out:

- **The tenant.** `get_overview` lists the tenants. Its `issuer` is the address that the application needs. Use a tenant of the type `development` until they say otherwise.
- **The kind of application.** `web` runs on a server and can keep a secret. `public` runs in a browser, on a phone or on a computer.
- **What it needs.** Only to know who signed in: ask for the scope `openid`, with `profile` and `email` if they are used. To call an API: name its `resource` and scopes as well.

## 3. Register the application

Call `create` with `application`: its name, its kind and its redirect addresses. A person confirms on a page of AuthZero. Show them the address, wait until they say that it is done, then call the tool again with exactly the same details.

- The redirect address must match exactly what the application sends later.
- For local work use `http://127.0.0.1:PORT/callback`, not `localhost`. Everywhere else it is `https`.
- For an API that is not registered yet, call `create` with `api`. Its identifier can never be changed, so confirm it with the person.

A `web` application needs a client secret, and no tool returns it. Send the person to the address in `console` to choose **Rotate** and to put the secret into the environment of the application themselves. Never ask them to paste it into the conversation.

Without the tools, the person does the same in the console, under **Clients** and **Resources**.

## 4. Build it

Read the addresses of the endpoints from `ISSUER/.well-known/openid-configuration`. Do not write them into the code.

At the start of a sign-in:

- [ ] Make a new random `state`, `nonce` and PKCE verifier for each sign-in, and keep them in the session of this browser.
- [ ] Send `code_challenge_method=S256`.
- [ ] Send `resource` when a token for an API is wanted. Without `resource` only `openid`, `profile` and `email` work.

In the callback:

- [ ] Compare `state` with the one in this browser's session, and use it once.
- [ ] Compare `iss` with the issuer.
- [ ] Handle `error` before looking for a code. `access_denied` is a normal answer: the person refused, or is not a member of the organization.
- [ ] Exchange the code on the server, with the verifier and the same `redirect_uri` and `resource`. A `web` application sends its ID and secret in the `Authorization` header (`client_secret_basic`), a `public` one sends only its `client_id`.
- [ ] Check the ID token: signature, `iss`, `aud` is the client ID, `exp`, `nonce`. The library does this if it is given the nonce.
- [ ] Give the browser a new session ID, then keep the user in the session. The cookie is `HttpOnly`, `Secure` and `SameSite=Lax`.

For the data of the application:

- [ ] Use `sub` as the key for a person. An email address can change; `sub` never does.
- [ ] Work without `name` and `email`. The person can refuse them.

In an API that receives the access token, on each request:

- [ ] Signature with a key from `jwks_uri`, `typ` is `at+jwt`, and only the algorithm of this API: `ES256` unless it was changed.
- [ ] `iss`, `exp`, and `aud` is exactly the identifier of this API.
- [ ] `scope` has what the operation needs. Compare whole words, not a part of the text.
- [ ] Refuse a token with `cnf.jkt` unless the DPoP proof is checked too.
- [ ] Answer 401 for a bad token and 403 for a missing scope, both with `WWW-Authenticate`.

An ID token opens no API. An access token is not proof of a sign-in for the application.

For sign-out, end the application's own session, and revoke the refresh token if there is one. The session at AuthZero is separate and stays, so the next sign-in can pass without a question. Send `prompt=login` where the person must prove again who they are.

## 5. Show that it works

1. Run the application and give the person the address to open. They sign in themselves; do not ask for a code from their email.
2. Test what must fail: a callback with a wrong `state` or `iss`. If there is an API: a call without a token, one with a token for another audience, one without the scope.
3. When a person is not let in, use the skill `explain-access`.

A new user has to exist before they can sign in: by an invitation, at the first sign-in through single sign-on, at the first one with a social account if the tenant allows it, or created in the console or by the management API with a verified address (https://developers.authzero.dev/sign-up.md). The sign-in page never says that an address is unknown, and no email comes.

Say at the end what you built, what the person still has to do before production, and which of the tests above you ran.
