# First run

## What you will do

You will start SteamSelfGifter in a container, give it your SteamGifts session cookie, scan SteamGifts once and look at the giveaways it found. At the end, the Giveaways page of the interface lists giveaways from SteamGifts.

## What you need

- Docker installed and running.
- Internet access (the image is downloaded).
- Nothing else using port 8080 on the machine.
- A SteamGifts account and a browser in which you are signed in to it.

SteamSelfGifter has no login: run this on your home network only (see the [security model](../explanation/security.md)).

## Step 1: Start the container

Run these commands in a terminal, one after the other:

```bash
docker run -d --name steamselfgifter -p 8080:80 -v steamselfgifter-data:/config ghcr.io/kernelcoffee/steamselfgifter:latest
docker ps --filter name=steamselfgifter
```

You should see the first command print a long container id, and the second list the container with the status `Up`.

## Step 2: Open the interface

Open <http://127.0.0.1:8080> in your browser.

You should see the **Dashboard** page, with a **Session Not Configured** notice.

## Step 3: Get the session cookie

1. In the same browser, sign in to <https://www.steamgifts.com>.
2. Press `F12` to open the developer tools.
3. Open the **Application** tab (in Firefox: the **Storage** tab).
4. Open **Cookies**, then `https://www.steamgifts.com`.
5. Copy the value of the cookie named `PHPSESSID`.

You should see a row named `PHPSESSID` with a value; this guide calls it `<PHPSESSID>` and you paste it in the next step.

## Step 4: Save the cookie in Settings

1. In SteamSelfGifter, click **Settings** in the sidebar.
2. Paste `<PHPSESSID>` into the **PHPSESSID** field.
3. Click **Save Changes**.

You should see **Save Changes** become disabled again once the settings are saved.

## Step 5: Test the session

Click **Test Session**, below the **User Agent** field.

You should see a message `Session valid! User: <name>, Points: <points>` with your SteamGifts user name.

## Step 6: Run the first scan

1. Click **Dashboard** in the sidebar.
2. In the **Scheduler** card, click **Scan Now**.

The first scan can take a few minutes, and **Scan Now** shows a spinner until it ends.

You should see a message `Scan complete: <n> new, <m> updated` when it ends.

## Step 7: See the giveaways

Click **Giveaways** in the sidebar.

You should see a list of the giveaways the scan found.

## Where to go next

- [Configure auto-join](../how-to/configure-auto-join.md): choose which giveaways are entered on their own.
- [Connect your SteamGifts account](../how-to/connect-your-steamgifts-account.md): renew the cookie when it expires.
- [Update the SteamSelfGifter container](../how-to/update-the-container.md): move to a newer image.
- [Run SteamSelfGifter as a non-root user](../how-to/run-as-a-non-root-user.md): own the data files yourself.
- [All how-to guides](../how-to/README.md).
