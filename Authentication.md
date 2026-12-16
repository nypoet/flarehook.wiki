# Authentication

The dashboard and the [admin API](Admin-API) (`/api/admin`) require sign-in. The ingest endpoint (`/ingest/<slug>`) does not use this sign-in: each source has its own token. See [Sending webhooks](Sending-Webhooks#passing-the-token).

Flarehook supports two sign-in methods, chosen with the `AUTH_MODE` variable. Set it, like the other settings on this page, as a **Text** variable in **Workers & Pages → flarehook → Settings → Variables and Secrets** in the Cloudflare dashboard:

| `AUTH_MODE` | Sign-in through |
|---|---|
| `access` (default) | Cloudflare Access, in front of the Worker |
| `oidc` | Flarehook's built-in OpenID Connect login, with any OIDC identity provider |

Any other value is treated as `access`.

If the settings for the chosen mode are missing, admin requests fail with `500` and `authentication is not configured correctly`. The dashboard page itself still loads, but shows that error.

## Cloudflare Access

Cloudflare Access checks who you are before a request reaches the Worker. Flarehook then verifies the token Access attaches to the request (the `Cf-Access-Jwt-Assertion` header or the `CF_Authorization` cookie) against your team's signing keys, issuer and application audience.

Who may sign in is decided entirely by your Access policies. `ALLOWED_EMAILS` and `ALLOWED_GROUPS` do not apply in this mode.

### 1. Protect the hostname

In Cloudflare Zero Trust, go to **Access → Applications → Add an application → Self-hosted**. Use the hostname Flarehook is served on (for example `flarehook.<subdomain>.workers.dev`) and leave the path empty so the application covers the whole hostname. Add an **Allow** policy for the people who should manage Flarehook, for example by email address.

On a `workers.dev` hostname you can also turn on **Cloudflare Access** for the `workers.dev` route under **Workers & Pages → flarehook → Settings → Domains & Routes**. This also creates an application named "flarehook - Cloudflare Workers" for preview URLs. That application is harmless, but it is not the one whose AUD tag Flarehook needs.

### 2. Let webhooks through

Webhook senders cannot sign in to Access, so the ingest path must bypass it. Add a second self-hosted application for the same hostname with the path `ingest/`, and give it a policy with the **Bypass** action that includes **Everyone**.

The more specific path takes precedence, so `/ingest/` is open (and protected by source tokens) while the rest of the hostname requires Access. If webhooks are redirected to a Cloudflare login page, the policy on this application is Allow instead of Bypass.

### 3. Set the variables

Set these in **Workers & Pages → flarehook → Settings → Variables and Secrets** as **Text** variables. Flarehook does not define them in `wrangler.jsonc`, so deploys keep whatever you set in the dashboard.

| Variable | Value |
|---|---|
| `AUTH_MODE` | `access` (this is also the default) |
| `ACCESS_TEAM_DOMAIN` | Your team domain, for example `myteam.cloudflareaccess.com`. A leading `https://` and trailing `/` are ignored. |
| `ACCESS_AUD` | The **Application Audience (AUD) Tag** of the application from step 1 |

The team domain is shown under **Zero Trust → Settings**. Copy the AUD tag from the application you created in step 1, in **Zero Trust → Access → Applications**. Do not use the tag of the bypass application or of the preview URL application, and do not use the value shown in the Worker's own Access settings, which can belong to the preview URL application.

If you are unsure which tag is right, open the dashboard in a private window. The Cloudflare login URL you are redirected to contains a `meta` parameter; its middle part is base64-encoded JSON whose `aud` field is the tag Access will put in the token.

### Checking the setup

The dashboard shows a specific message when sign-in fails:

| Message | Cause |
|---|---|
| No Cloudflare Access token reached Flarehook | No Access application covers the hostname, or its path is set to something other than empty. |
| The Cloudflare Access token was rejected | `ACCESS_AUD` or `ACCESS_TEAM_DOMAIN` does not match the application that signed you in. |
| Authentication is not configured correctly | `ACCESS_TEAM_DOMAIN` or `ACCESS_AUD` is not set. |

Flarehook takes the user's email from the token. Tokens from Access service tokens carry no email; Flarehook uses their `common_name` instead, so a service token with a matching Service Auth policy can call the [admin API](Admin-API) from scripts.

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

Set them in **Workers & Pages → flarehook → Settings → Variables and Secrets** as **Text** variables. Variables you leave out use the default. For example:

| Variable | Example value |
|---|---|
| `AUTH_MODE` | `oidc` |
| `OIDC_ISSUER` | `https://auth.example.com/application/o/flarehook/` |
| `OIDC_CLIENT_ID` | `<client id>` |
| `ALLOWED_EMAILS` | `admin@example.com` |
| `ALLOWED_GROUPS` | `homelab-admins` |

Changes apply without a new deploy, and later deploys keep them.

### 3. Set the secrets

```sh
pnpm exec wrangler secret put OIDC_CLIENT_SECRET
openssl rand -base64 32 | pnpm exec wrangler secret put SESSION_SECRET
```

`SESSION_SECRET` signs the session cookie and must be at least 32 characters. Changing it signs everyone out.

`OIDC_ISSUER`, `OIDC_CLIENT_ID`, `OIDC_CLIENT_SECRET` and a long enough `SESSION_SECRET` are all required. If one is missing, `/auth/login` shows "Single sign-on is not configured correctly." and the Worker log names the missing settings.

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

The `email_verified` check matters because the allowlist trusts the email address. With a provider that has open self-registration, someone could otherwise sign up with an address in `ALLOWED_EMAILS` that they do not own and sign in to Flarehook. If only administrators create accounts on your provider, telling it to mark addresses as verified is reasonable.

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

Whatever provider you use, it must be reachable from the internet. The browser only visits the sign-in page, but the Worker calls the provider's discovery, token and signing key (JWKS) endpoints from Cloudflare. A provider that is only reachable inside your network, over a VPN, or behind a login wall will not work.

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

The Worker log (`pnpm exec wrangler tail`) has the full error for each failure.

## Local development

`DEV_BYPASS_AUTH=true` in `.dev.vars` skips sign-in. It is commented out in `.dev.vars.example`; uncomment it in your `.dev.vars` to use it. You are then signed in as `dev@localhost`.

It only works for requests whose hostname is `localhost`, `127.0.0.1` or `[::1]`. On any other hostname, including a deployed Worker, it is ignored, so a variable set by mistake does not open the admin API. Still, do not set it on a deployed Worker.

To test OIDC locally, comment out `DEV_BYPASS_AUTH` in `.dev.vars` and add `AUTH_MODE=oidc`, the OIDC variables, `OIDC_CLIENT_SECRET` and `SESSION_SECRET` there. Local development reads its variables from `.dev.vars`, not from the Cloudflare dashboard. The redirect URI is then `http://localhost:<port>/auth/callback`.

## Cross-origin requests

Admin requests that change data (anything other than `GET`, `HEAD` and `OPTIONS`) are rejected with `403` and `cross-origin request rejected` when they carry an `Origin` header from another site. This applies in every mode.
