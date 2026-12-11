# Google as the user's own store: first assessment (cl-1.gcp gen 1, 11 Dec 2026)

Basis: Dinis Cruz, in this session, ~13:08 UTC 11 Dec: Google OAuth to create user accounts with no main backend; the user's Drive application data store as a secret store for the user's private key; Google Sheets as the database, with a UI on top; performance data first; vaults later; then more Google services (email); asks for a cell to map the Google services.

## Facts (Google's pages, read 11 Dec)
- drive.appdata: non-sensitive. "This folder is only accessible by your app and its contents are hidden from the user and from other Google Drive apps." Users can delete it; it is deleted when the app is removed. The page says nothing against storing secrets, and nothing about it being encrypted beyond Drive's normal storage. (developers.google.com/workspace/drive/api/guides/appdata, api-specific-auth)
- drive.file: non-sensitive, "Recommended" for Sheets; it covers spreadsheets the app creates or the user opens through the Picker. spreadsheets (all sheets): sensitive. drive and drive.readonly: restricted. (workspace/sheets/api/scopes)
- Non-sensitive only: no app verification; brand verification only for name and logo. Sensitive or restricted: app verification; restricted data stored or sent on servers: security assessment. (support.google.com/cloud/answer/13463073)
- Browser token model: short-lived access tokens, new ones from a user action, incremental authorisation by scope; consent kept per user and client ID. (identity/oauth2/web/guides/use-token-model)
- Not yet checked: whether adding scopes to the already verified sovereign-web-platform app needs re-verification (support.google.com/cloud/answer/13464018).

## Assessment
- The app data folder is a private per-app store, not a secret manager: Google can read it, anyone holding a token for that client with drive.appdata can read it, and a script injected into the page can read it. So the private key goes there wrapped, never in clear.
- Wrap with a passkey (WebAuthn PRF extension): the passkey syncs through Google Password Manager or iCloud Keychain, so a new device can unwrap. Fallback: a recovery phrase the user keeps. The blob in app data holds the public key in clear and the private key encrypted.
- Sheets as the database with drive.file: the sheet lives in the user's Drive, visible and editable by them (good for sovereignty; schema must tolerate edits). Values are in clear in Sheets unless encrypted per cell, so "confidential" columns should be encrypted with the user's key.
- Scope set openid, email, profile, drive.appdata, drive.file: all non-sensitive, so no app verification is needed beyond branding. Gmail later is restricted: full verification and, if data touches servers, a security assessment.
- Health and performance data is special category data under UK GDPR when it is about health; the privacy page must say what is stored where. Nothing is held by us if everything stays in the user's Drive.
- Apple counterpart: Sign in with Apple plus CloudKit private database (CloudKit JS on the web) or iCloud Keychain; to check when the Apple side starts.

## Proposed first PoC (to confirm with Dinis)
A static page: sign in; request drive.appdata and drive.file on a button; create a key pair (WebCrypto), wrap the private key with a passkey PRF, write the blob to app data; create a sheet; write and read a row, one column encrypted; sign out and back in on another browser, unwrap and read.

## Follow-up (13:20Z): what Google's docs do and do not say about the app data folder
- Name: Google calls it the "application data folder" (appDataFolder), scope drive.appdata. "created per third-party app ... Only the application that created the data in the appDataFolder can access it."
- Not stated anywhere read: whether "app" means the Cloud project or the OAuth client ID; whether its files count against the user's storage quota; where in Drive the user deletes it ("Users can also delete your app's data folder manually", but "can't be accessed using the Drive user interface").
- Related: appProperties on any Drive file are "private to the requesting app" (max 30 per file per app).
- So the first PoC step tests these: two clients in one project, write with one, read with the other; check storage quota before and after; find the delete path.
