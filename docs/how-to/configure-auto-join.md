# Configure auto-join

Choose which giveaways SteamSelfGifter enters on its own, in which order, and turn automation on. This guide is for anyone whose instance is connected to a SteamGifts account.

## Before you start

- A connected account: [Connect your SteamGifts account](connect-your-steamgifts-account.md).
- The **Settings** page open (sidebar, **Settings**).
- An instance running the `nightly` image or a build from source. The `latest` image does not have the cards this guide names; [update to `nightly`](update-the-container.md) first.

## Steps

1. In the **Filters: what auto-join skips** card, set these fields. For the review score, the review count and the game age, a checkbox (**No minimum** or **No limit**) turns the filter off; for the price, `0` does.
   - **Minimum price (points)**
   - **Minimum review score** (0 to 10)
   - **Minimum review count**
   - **Maximum game age (years)**
2. Under **Genres**, click **Excluded** on a genre to never enter games of that genre, or **Included** to enter only games with at least one included genre.
3. To list a genre that is not in the rows, type it in **Add a genre**, choose the list in **Add to list**, and click **Add**.
4. In the **Priority order** card, order the entries **Wishlist**, **DLC** and **Ending soon**. Move an entry with its up and down buttons, remove it with its remove button, and add one back with **Add priority** and **Add**. **Ending soon** has a **threshold (minutes)** field.
5. In the **Safety** card, switch on **Enable Trap Detection**, and set **Hide unsafe giveaways on SteamGifts** as you want it.
6. In the **Points budget and pacing** card, set **Start at (points)**, **Stop at (points)** and **Per cycle cap**.
7. In the **Automation** card, switch on **Enable Automation** and **Enable Auto-Join**. **Enable Automation** makes the scheduler start when the application starts; saving it does not start the scheduler in the running instance.
8. Click **Save Changes**.
9. Open the **Dashboard** in the sidebar. When the **Scheduler** card shows **Stopped**, click **Start**. **Start** starts the scheduler now.

## Check that it worked

- A line in the **Filters** and **Priority order** cards reads `<n> of <m> active giveaways would be entered next cycle`.
- The **Scheduler** card on the Dashboard shows **Running**.
- **Entered** in the sidebar lists giveaways after a cycle has run. **Run Full Cycle** on the Dashboard runs one now.

## If it fails

| Symptom | Cause | Fix |
|---|---|---|
| **Save Changes** is disabled, or a reason is shown beside it | A field holds a value outside its range, or **Stop at** is above **Start at** | Fix the field the reason names |
| Nothing is entered | **Enable Auto-Join** is off | Switch it on and save |
| Giveaways of games with no cached Steam data are skipped | A minimum score, minimum reviews or maximum age is set, or a genre is included | Wait: they are checked again each cycle. To enter them now, turn those filters off |
| The Settings page has no **Priority order** card | The instance runs the `2.2.0` image | Update to the `nightly` image |

Every rule and its meaning is listed in the [settings reference](../reference/api-settings.md) and [backend components](../reference/backend-components.md#eligibility-rules).
