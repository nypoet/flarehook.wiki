# Authentication

The dashboard and the [admin API](Admin-API) (`/api/admin`) require sign-in. Webhooks to `/ingest/<slug>` do not; they use [source tokens](Sending-Webhooks#passing-the-token).

Choose the sign-in method with the `AUTH_MODE` [variable](Installation#variables-and-secrets):

| `AUTH_MODE` | Sign-in through |
|---|---|
| `access` (default, also used for any other value) | Cloudflare Access, in front of the Worker |
| `oidc` | Flarehook's built-in OpenID Connect login, with any OIDC identity provider |

If the chosen mode's settings are missing, the dashboard loads but shows `authentication is not configured correctly`, and admin requests fail with `500`.

## Cloudflare Access

Access signs you in before a request reaches the Worker. Flarehook then checks the Access token (the `Cf-Access-Jwt-Assertion` header or the `CF_Authorization` cookie) against your team's signing keys, issuer and application audience. Who may sign in is decided by your Access policies only; `ALLOWED_EMAILS` and `ALLOWED_GROUPS` do not apply.

Set it up with the [setup command](#setup-command), or by hand with [steps 1 to 3](#1-protect-the-hostname) below. Both give the same result.

### Setup command

`scripts/setup-access.mjs` sets up Access through the Cloudflare API. Run it from a clone of the repository (for a button install, your copy) after `pnpm install`:

```sh
CLOUDFLARE_API_TOKEN="$(cat ~/.config/flarehook/cf-token)" pnpm run setup:access -- --email you@example.com
```

| Option | Meaning |
|---|---|
| `--email <address>` | Who may sign in. Repeat for several people. Required. |
| `--hostname <host>` | Flarehook's hostname. Default: `<worker>.<workers.dev subdomain>.workers.dev`. Set it for a custom domain. |
| `--worker <name>` | Worker name. Default: `name` in `wrangler.jsonc`. |
| `--dry-run` | Show what would change without changing anything |
| `--help` | Show the options |

Set `CLOUDFLARE_ACCOUNT_ID` too if the token can see more than one account. Without it, the command lists the accounts and their IDs.

**API token.** Create it under **My Profile** → **API Tokens** → **Create Token** → **Create Custom Token**, with these account permissions:

| Permission | Access |
|---|---|
| **Access: Apps and Policies** | **Edit** |
| **Access: Organizations, Identity Providers, and Groups** | **Read** |
| **Workers Scripts** | **Edit** |

Keep it in a file only you can read, for example `mkdir -p ~/.config/flarehook && install -m 600 /dev/null ~/.config/flarehook/cf-token`, then paste the token into that file. Revoke the token when you no longer need to rerun the command.

**What it does:**

1. Creates or updates two reusable policies: **Flarehook owner** (Allow, the given emails) and **Flarehook webhooks** (Bypass, Everyone).
2. Creates two applications: **Flarehook** for the hostname and **Flarehook webhooks** for the hostname with path `ingest/`. If an application for one of these already exists, it attaches the policy to it, without renaming it or removing its other policies.
3. Stores `AUTH_MODE` (`access`), `ACCESS_TEAM_DOMAIN` and `ACCESS_AUD` as Worker secrets. No **Deploy** click is needed, and other variables and secrets are left alone.

It is safe to run again, for example to add an email address. Pass every address each time: the **Flarehook owner** policy is set to exactly the emails given.

**Messages:**

| Message | Meaning |
|---|---|
| Zero Trust is not set up for this account | Open **Zero Trust** in the Cloudflare dashboard once to create your team, then rerun |
| The token can access N accounts | Set `CLOUDFLARE_ACCOUNT_ID` to one of the listed IDs |
| ... The API token is missing a permission | Check the token's permissions against the table above |
| Access is set up, but the Worker settings could not be changed | The Worker has **Text** variables named `AUTH_MODE`, `ACCESS_TEAM_DOMAIN` or `ACCESS_AUD`, for example from the manual steps. Delete them under **Variables and Secrets**, click **Deploy**, and rerun. |
| Warning: the application ... also has a Bypass policy | Bypass skips sign-in, so Flarehook gets no Access token and refuses everyone. Remove that policy from the application. |
| Warning: the application ... has other policies | Check that they only let in people you trust |

Changes can take a minute to apply.

### 1. Protect the hostname

1. In the Cloudflare dashboard, go to **Zero Trust** → **Access controls** → **Applications**.
2. Click **Create new application**, choose **Self-hosted and private**, then **Add public hostname**.
3. Enter the hostname Flarehook is served on, for example `flarehook.example.workers.dev`, and leave **Path** empty.
4. Add a policy with the action **Allow** for the people who manage Flarehook, for example an **Emails** rule with your address.
5. Save the application.

On a `workers.dev` hostname, the Worker's **Settings** → **Domains & Routes** also has a Cloudflare Access switch for the `workers.dev` route. It creates a separate application for preview URLs, named like "flarehook - Cloudflare Workers". That application is harmless, but its AUD tag is not the one Flarehook needs.

### 2. Let webhooks through

Webhook senders cannot sign in, so `/ingest/` must bypass Access.

1. Create a second **Self-hosted and private** application with the same hostname and **Path** `ingest/`.
2. Add a policy with the action **Bypass** and an **Everyone** rule.
3. Save the application.

The more specific path wins, so `/ingest/` is open (and protected by source tokens) while the rest requires Access. If webhooks get a Cloudflare login page, this policy is Allow instead of Bypass.

### 3. Set the variables

1. Copy the **Application Audience (AUD) Tag** of the application from step 1: in **Zero Trust** → **Access controls** → **Applications**, edit the application and find the tag under its additional settings. Do not use the tag of the bypass application, the preview URL application, or the one shown in the Worker's own settings.
2. Find your team domain under **Zero Trust** → **Settings**.
3. Set these as **Text** [variables](Installation#variables-and-secrets) on the Worker:

| Variable | Value |
|---|---|
| `AUTH_MODE` | `access` (the default, can be left unset) |
| `ACCESS_TEAM_DOMAIN` | Your team domain, for example `myteam.cloudflareaccess.com`. A leading `https://` and trailing `/` are ignored. |
| `ACCESS_AUD` | The AUD tag from step 1 |

If you are unsure which tag is right, open the dashboard in a private window. The Cloudflare login URL you are sent to has a `meta` parameter; its middle part is base64-encoded JSON whose `aud` field is the tag Access will use.

### Checking the setup

| Message in the dashboard | Cause |
|---|---|
| No Cloudflare Access token reached Flarehook | No Access application covers the hostname, or its **Path** is not empty |
| The Cloudflare Access token was rejected | `ACCESS_AUD` or `ACCESS_TEAM_DOMAIN` does not match the application that signed you in |
| Authentication is not configured correctly | `ACCESS_TEAM_DOMAIN` or `ACCESS_AUD` is not set |

Flarehook takes the user's email from the token. Access service tokens carry no email, so Flarehook uses their `common_name`. A service token with a matching **Service Auth** policy can call the [admin API](Admin-API) from scripts.

## OpenID Connect

In OIDC mode Flarehook runs the sign-in itself, using the authorization code flow with PKCE. Visiting the dashboard without a session sends you to `/auth/login`, which redirects to your identity provider. After sign-in, the provider returns to `/auth/callback`, Flarehook checks the user against the allowlists and sets a session cookie valid for 12 hours. **Sign out** in the dashboard header ends the session.

### 1. Register Flarehook with your identity provider

Create a confidential OIDC client (also called an application or relying party) with:

| Setting | Value |
|---|---|
| Redirect URI | `https://<your Flarehook host>/auth/callback` |
| Grant type | Authorization code |
| Client authentication | Client secret, sent with HTTP Basic (`client_secret_basic`) |
| Scopes | `openid email profile`, plus whatever your provider needs for groups |

Note the issuer URL, client ID and client secret.

### 2. Set the variables

| Variable | Default | Meaning |
|---|---|---|
| `AUTH_MODE` | | `oidc` |
| `OIDC_ISSUER` | | Issuer URL. Flarehook reads `<issuer>/.well-known/openid-configuration`. |
| `OIDC_CLIENT_ID` | | Client ID |
| `OIDC_SCOPES` | `openid email profile` | Space-separated scopes to request |
| `OIDC_GROUPS_CLAIM` | `groups` | ID token claim that holds the user's groups |
| `ALLOWED_EMAILS` | | Comma-separated email addresses allowed to sign in |
| `ALLOWED_GROUPS` | | Comma-separated groups allowed to sign in |
| `OIDC_ALLOW_ANY_USER` | `false` | `true` lets every user the provider authenticates sign in |

Set them as **Text** [variables](Installation#variables-and-secrets). Unset variables use the default. For example:

| Variable | Example value |
|---|---|
| `AUTH_MODE` | `oidc` |
| `OIDC_ISSUER` | `https://auth.example.com/application/o/flarehook/` |
| `OIDC_CLIENT_ID` | `<client id>` |
| `ALLOWED_EMAILS` | `admin@example.com` |
| `ALLOWED_GROUPS` | `homelab-admins` |

### 3. Set the secrets

```sh
pnpm exec wrangler secret put OIDC_CLIENT_SECRET
openssl rand -base64 32 | pnpm exec wrangler secret put SESSION_SECRET
```

You can also add them as **Secret** in the Worker's **Variables and Secrets**.

- `SESSION_SECRET` signs the session cookie and must be at least 32 characters. Changing it signs everyone out.
- `OIDC_ISSUER`, `OIDC_CLIENT_ID`, `OIDC_CLIENT_SECRET` and `SESSION_SECRET` are all required. If one is missing, `/auth/login` shows "Single sign-on is not configured correctly." and the Worker log names the missing settings.

### Who may sign in

A user may sign in when any of these is true:

- `OIDC_ALLOW_ANY_USER` is `true`.
- Their email address is in `ALLOWED_EMAILS`.
- One of their groups (from the `OIDC_GROUPS_CLAIM` claim) is in `ALLOWED_GROUPS`.

Comparisons ignore case. If you set none of the three, nobody can sign in.

Only use `OIDC_ALLOW_ANY_USER` with a provider where every account is yours to manage. With a public provider such as Google it would let any account in.

Flarehook also requires:

- an `email` claim in the ID token, and
- `email_verified` not set to `false`. A token without the `email_verified` claim is accepted.

The allowlist trusts the email address, so with open self-registration someone could otherwise sign up with an address in `ALLOWED_EMAILS` they do not own. If only administrators create accounts on your provider, it is fine to have it mark addresses as verified.

Flarehook reads `email`, `name` and the groups claim from the **ID token**. It does not call the userinfo endpoint, so the provider must put these claims in the ID token.

### Provider notes

**Authentik.** Create an OAuth2/OpenID Provider with client type Confidential and the redirect URI above, then an Application that uses it.

- Set a **Signing Key** on the provider. Without one, the ID token is not signed with a published key and Flarehook rejects it.
- The issuer is `https://<authentik host>/application/o/<application slug>/`, including the trailing slash.
- Authentik's default `profile` scope includes a `groups` claim with the user's group names, so `ALLOWED_GROUPS` works with the default scopes.
- Authentik's default `email` scope mapping sends `email_verified: false`, which Flarehook rejects. If only administrators create accounts in your Authentik, replace it with a mapping that marks addresses as verified:
  1. Go to **Customization → Property Mappings → Create** and choose **Scope Mapping**.
  2. Set the scope name to `email` and the expression to:

     ```python
     return {"email": request.user.email, "email_verified": True}
     ```

  3. On the provider, under **Advanced protocol settings → Scopes**, remove `authentik default OAuth Mapping: OpenID 'email'` and add the new mapping.

**Authelia.** Add a client under `identity_providers.oidc.clients` with the redirect URI above, `token_endpoint_auth_method: client_secret_basic`, and the scopes `openid`, `email`, `profile` and `groups`. Set `OIDC_SCOPES` to `openid email profile groups` to use group allowlists. The issuer is Authelia's base URL. Configure Authelia to include `email` and `groups` in the ID token, not only in the userinfo response.

**Keycloak.** Create an OpenID Connect client in your realm with **Client authentication** turned on and the redirect URI under **Valid redirect URIs**. The issuer is `https://<keycloak host>/realms/<realm>`. Keycloak does not send groups by default: add a **Group Membership** mapper to the client with the token claim name `groups`, included in the ID token. Turn off **Full group path** so group names are compared without a leading `/`.

**Pocket ID.** Create an OIDC client with the redirect URI above. The issuer is your Pocket ID base URL.

**Google.** In Google Cloud Console, create an OAuth client ID of type **Web application** and add the redirect URI under **Authorized redirect URIs**. The issuer is `https://accounts.google.com`. Google does not send groups, so use `ALLOWED_EMAILS`, and never set `OIDC_ALLOW_ANY_USER` to `true`.

For other providers, use the values from step 1. Any provider that publishes an OpenID Connect discovery document should work.

The provider must be reachable from the internet. The Worker calls its discovery, token and signing key (JWKS) endpoints from Cloudflare, so a provider that is only reachable inside your network, over a VPN, or behind a login wall does not work.

### Sign-in errors

| Message | Cause |
|---|---|
| Single sign-on is not configured correctly. | Missing OIDC settings, `SESSION_SECRET` shorter than 32 characters, or the discovery document could not be loaded |
| The sign-in request expired or was not started here. | The sign-in took longer than 10 minutes, or the callback was opened without starting at `/auth/login` (for example a bookmarked callback URL) |
| Could not complete sign-in with the identity provider: `<reason>`. | The code exchange or ID token check failed. See the reasons below. |
| The identity provider did not return an email address. | No `email` claim in the ID token. Request the `email` scope and check the provider's claim settings. |
| `<email>` is not allowed to use this Flarehook instance. | The user is not in `ALLOWED_EMAILS` or `ALLOWED_GROUPS` |

The provider's own error, if it returns one to the callback, is shown as the message.

#### Reasons for "Could not complete sign-in"

| Reason | Fix |
|---|---|
| the identity provider could not be reached from Cloudflare | Make the provider reachable from the internet. Check its DNS name and TLS certificate. |
| the token endpoint returned 401 (invalid_client) | `OIDC_CLIENT_SECRET` or `OIDC_CLIENT_ID` is wrong, or the client is not set to authenticate with a client secret sent as HTTP Basic |
| the token endpoint returned 400 (invalid_grant) | The redirect URI registered at the provider does not match `https://<your Flarehook host>/auth/callback` exactly, or the code was already used (for example after reloading the callback page). Start again from `/auth/login`. |
| the token endpoint returned 403 | Something in front of the provider blocks the Worker, such as a firewall, WAF rule, geo-block or bot protection. Allow requests to the token and JWKS endpoints. |
| the token response has no id_token | The `openid` scope is missing from `OIDC_SCOPES`, or the client is not an OpenID Connect client |
| the ID token could not be verified: it is not signed with a published asymmetric key (set a signing key on the provider) | Configure the provider to sign ID tokens with an asymmetric (RSA or EC) key published in its JWKS, for example the **Signing Key** in Authentik |
| the ID token could not be verified: the signature is invalid | The token was not signed by a key in the provider's JWKS. |
| the ID token could not be verified: the issuer does not match OIDC_ISSUER | The issuer in the token differs from the one in the discovery document. Check `OIDC_ISSUER` against the provider's documented issuer, including a trailing slash. |
| the ID token could not be verified: the audience does not match OIDC_CLIENT_ID | `OIDC_CLIENT_ID` is not the client ID of this application |
| the ID token could not be verified: it has expired (check the clocks) | The provider's clock is wrong. Sync it with NTP. |
| the ID token could not be verified: the signing keys (jwks_uri) could not be loaded | The provider's JWKS endpoint is not reachable from Cloudflare or returns invalid data |
| the nonce does not match | The callback did not belong to this sign-in attempt. Start again from `/auth/login`. |
| the identity provider reports the email address as not verified | The ID token has `email_verified: false`. Verify the address at the provider, or, if only administrators create accounts, configure the provider to mark addresses as verified (see the Authentik note above). |

The Worker log has the full error for each failure: run `pnpm exec wrangler tail`, or open **Workers & Pages** → your Worker → **Observability**.

## Local development

Uncomment `DEV_BYPASS_AUTH=true` in `.dev.vars` to skip sign-in. You are signed in as `dev@localhost`.

- It only works for requests to `localhost`, `127.0.0.1` or `[::1]`, and is ignored on any other hostname. Still, do not set it on a deployed Worker.
- To test OIDC locally, comment it out and add `AUTH_MODE=oidc`, the OIDC variables, `OIDC_CLIENT_SECRET` and `SESSION_SECRET` to `.dev.vars`. The redirect URI is then `http://localhost:<port>/auth/callback`.

## Cross-origin requests

Admin requests that change data (anything other than `GET`, `HEAD` and `OPTIONS`) are rejected with `403` and `cross-origin request rejected` when they carry an `Origin` header from another site. This applies in every mode.
