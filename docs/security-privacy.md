# Security and privacy

Dreams are some of the most personal things a person writes down. The design starts from that.

## Identity

- Email and password, Google and Apple sign-in, all over the PKCE flow.
- Optional passkeys and multi-factor authentication. The MFA level is checked on the server, so a function call from a session that has not passed MFA is refused.

## Data access

- Row level security on every table: a user can read and write only their own rows.
- Shared dreams are visible to friends only, never public.
- Dream art lives in a private bucket and is shown through signed URLs that expire.
- The subscription entitlement can be changed only by verified store and checkout webhooks.

## On the device

- A secure vault hides chosen dreams behind a salted passcode hash or the device's biometrics.
- Sessions are kept in the platform's secure storage.

## Data minimisation

- Dream text is sent to the inference service only when the user asks for a reading or art.
- Analytics events carry names and safe metadata only, never dream text, titles or tags.
- No ads, no tracking across apps, no data sold.

## User control

- Export the whole journal at any time.
- Delete a dream (kept in a recycle bin for 30 days) or delete the account and everything in it from inside the app.

## Safety on shared content

- Report and block on posts, comments and profiles.
- A Postgres word filter refuses objectionable text before it is stored.
- Generated text passes a safety model before it is returned.

## Transport and secrets

- HTTPS only. Third-party keys exist only in server functions and the build platform's secret store; none are in the app bundle.

To report a security issue, see [SECURITY.md](../SECURITY.md).
