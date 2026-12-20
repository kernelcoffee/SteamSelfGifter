# Connect your SteamGifts account

Give SteamSelfGifter your SteamGifts session cookie and confirm that SteamGifts accepts it. This guide is for anyone with a running instance and a SteamGifts account.

## Before you start

- A running instance, reachable at <http://localhost:8080> ([Run SteamSelfGifter in a container](run-in-a-container.md)).
- A browser in which you can sign in to SteamGifts.
- The cookie is your logged-in session: keep it private. See the [security model](../explanation/security.md).

## Steps

1. Sign in to <https://www.steamgifts.com>.
2. Open the browser's developer tools with `F12`.
3. Open the **Application** tab in Chrome, or the **Storage** tab in Firefox.
4. Open **Cookies**, then `https://www.steamgifts.com`.
5. Copy the value of the cookie named `PHPSESSID`.
6. Open the SteamSelfGifter interface and choose **Settings** in the sidebar.
7. Paste the value, shown below as `<PHPSESSID>`, into the **PHPSESSID** field of the **SteamGifts Credentials** card. The eye button shows or hides what you pasted.
8. Click **Save Changes**.
9. Click **Test Session**.

## Check that it worked

- A message appears with your SteamGifts user name and your points:

  ```text
  Session valid! User: <name>, Points: <points>
  ```

## If it fails

| Symptom | Cause | Fix |
|---|---|---|
| The message is `PHPSESSID not configured` | No value is stored yet | Paste the cookie value, click **Save Changes**, then **Test Session** again |
| The message ends with `session expired or invalid` (`Could not extract XSRF token`, `Could not find points` or `Could not find username`), or is `Failed to fetch homepage: <status>` | SteamGifts does not accept the cookie | Sign in to SteamGifts again, copy a fresh `PHPSESSID` value while signed in and repeat steps 7 to 9 |
| The message is `SteamGifts error: <message>` or `Connection error: <message>` | SteamGifts could not be reached | Check the network and click **Test Session** again |
| **Save Changes** is disabled | Nothing in the form has changed | Edit the **PHPSESSID** field |
| No `PHPSESSID` cookie in the list | You are not signed in to SteamGifts in that browser | Sign in at <https://www.steamgifts.com> and look again |

The messages come from [`POST /settings/test-session`](../reference/api-settings.md#post-settingstest-session).
