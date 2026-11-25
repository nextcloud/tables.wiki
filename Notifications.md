# Notifications

**Applies to:** Tables **2.5.0** on Nextcloud **35**. Tested on Nextcloud 35.0.3. Older versions may behave differently.

## TL;DR

- Tables notifications are **off by default** for everybody, including the owner. Every user turns them on for themselves, **per table and per view**.
- There are three switches: **Content changes** (rows), **Structure changes** (columns) and **Assigned** (you are added in a *Users and groups* cell).
- You only get notified about tables and views you own or that are shared with you. You are never notified about your own changes.
- Notifications appear in the Nextcloud notification bell. Emails come from Nextcloud's notification settings, not from Tables, and are off by default.
- The [Activity](#notifications-and-activity) stream is a separate feature with its own settings.

---

## For users

### What Tables notifies you about

| Switch | You get a notification when … |
|---|---|
| **Content changes** | someone creates, updates or deletes a row |
| **Structure changes** | someone creates, updates or deletes a column |
| **Assigned** | someone adds you, or a group or team you are a member of, to a *Users and groups* cell of a row |

In addition, when **you** start a large import that runs in the background, you get a notification when it has finished or failed. This one is always sent and has no switch. See [Imports](#imports).

Tables does **not** send notifications when:

- a table or view is created, renamed, changed or deleted,
- a table or view is shared with you,
- someone mentions you in a rich text cell.

Some of these show up in the [Activity](#notifications-and-activity) stream instead.

### Turn notifications on or off

**For a table:**

1. In the left navigation, open the **⋯** menu of the table.
2. Click **Table settings**.
3. Go to the **Notifications** section.
4. Switch on what you want to be notified about. The change is saved right away. You don't need to click a Save button.

![The ⋯ menu of a table in the left navigation, with "Table settings"](images/notifications/open-table-settings-menu.png)

If the table is shared with you without the permission to manage it, the dialog only shows the **Notifications** section:

![Table settings of a shared table, showing only the Notifications section with all three switches on](images/notifications/table-settings-notifications-shared-user.png)

If you own or manage the table, the **Notifications** section is the last one, below **Manage**:

![Table settings of the owner, scrolled to the Notifications section, all switches off](images/notifications/table-settings-notifications-owner.png)

**For a view:** same steps, but open the **⋯** menu of the view and click **View settings**. This also works if you can only read the view.

![View settings of a read-only view: Content changes and Assigned on, Structure changes off](images/notifications/view-settings-notifications.png)

The settings are **personal**: they only affect you, and other users can't see or change them.

### Table or view: which one to choose

The settings of a table and of each of its views are **independent**. Switching on a table does not switch on its views, and the other way round.

| | Table settings | View settings |
|---|---|---|
| Row created or deleted | every row of the table | only rows you can see through the view's filter |
| Row updated | any changed column | only if a changed column is part of the view |
| Column changes | every column of the table | only columns that are part of the view |
| Assigned | any *Users and groups* column | only if that column is part of the view and you can see the row through the view's filter |
| How the row is named | its number, for example `#3` | the value of the view's **Title source** column |
| Click opens | the row (column changes: the table) | the row in the view (column changes: the view) |

Tip: if you only care about part of a table, use a filtered view and switch on notifications there, not on the table.

If you switch on the same thing for a table **and** for one of its views, you get **two notifications** for the same change, one for each.

### What a notification looks like

A notification is a single sentence. It names who made the change, the row or column, and the table or view. There is no extra text and there are no buttons.

Notifications from a **table** show rows by their number:

![Notification bell with six table notifications: row deleted, column created, group assigned, row updated, you assigned, row created](images/notifications/notifications-table-context.png)

Notifications from a **view** show rows by the value of the view's **Title source** column (View settings → **Layout** → **Title source**):

![Notification bell with three view notifications, rows named "Collect budget estimates" and "Prepare status report"](images/notifications/notifications-view-context.png)

Good to know:

- In a view, the row is shown by its number instead if no Title source column is set, the column is not part of the view, the value is empty, or you can no longer see the row. The name is looked up when the notification is shown, not when it was sent, so an older notification can change from a name to a number (for example after the row no longer matches the view's filter).
- When a **group** or **team** is assigned, the notification shows its **ID**, not its display name. For teams this is a technical ID.
- If the person who made the change no longer exists, their user ID is shown.

Clicking a notification opens:

- the **row**, for row and assignment notifications,
- the **table or view**, for column and import notifications.

Tables never removes its notifications. They stay until you dismiss them. A notification about a deleted row still points to that row, which no longer exists.

### Assigned: details

- Only **newly added** entries count. Removing someone, or saving a row without changes, sends nothing.
- When a **group** or **team** is added, each of its members is notified individually. A member gets the notification only if they have access to the table or view **and** have switched on **Assigned** there.
- Being assigned does **not** give you access. If the table or view is not shared with you, you get nothing.
- **Assigned** works independently of **Content changes**. With both switched on, you get two notifications for one change, for example "has created a new #18" and "has assigned you in #18".

### Imports

**Imported rows.** An import creates and updates rows one by one. Everybody who switched on **Content changes** gets **one notification per imported row**, for each table and view where they switched it on. An import of 1,000 rows means 1,000 notifications for each of them. (This follows from the code. We did not test it.)

**Import result.** Only the person who started the import gets a notification about the result, and only when the import ran in the **background**:

- Imports through the web interface (and the v2 import endpoints it uses) run in the background when the file has more than **4,000 cells** (columns × data rows). Then you get *"You have imported file to table …"* or *"Your import to table … has failed"*. The notification arrives when the background job has run, so it depends on your server's background jobs (cron).
- Smaller imports run immediately and send **no** result notification. The same applies to the older import endpoints, including API v1, which always import immediately.
- If the table or view was deleted before the background import ran, no notification is sent.

![Notification bell with "Your import to table Supplier list has failed" and "You have imported file to table Inventory"](images/notifications/notifications-import.png)

---

## For admins

### Requirements and settings

- The **Notifications** app must be enabled. It ships with Nextcloud. Tables has no admin switch for its notifications. Disabling the Notifications app switches off all notifications, not only those from Tables.
- Tables has **no admin settings** for notifications: no global switch and no defaults for users. Every user opts in per table and per view.
- The personal switches are stored as user preferences of the app `tables`, with keys like `table:12:notify-row` or `view:5:notify-assigned`. You can list them with `occ user:setting <user-id> tables`.

### Delivery and email

- Notifications are created right away, in the same request that changes the row or column. The only exception is the result of a background import, which is sent when the background job has finished.
- If sending fails, the change is still saved and an error `Failed to send notification for object type …` is written to the Nextcloud log.
- **Email** is handled by the Notifications app, not by Tables. Each user picks it in **Personal settings → Notifications → Send email reminders about unhandled notifications after:**. The default is **Never**. Admins can set a different default in **Administration settings → Notifications**. Users also need an email address in their profile.

![Personal settings → Notifications, email reminder set to "Never"](images/notifications/personal-settings-notification-email.png)

- **Push** to the desktop and mobile apps should work like for any other app, through the Notifications app and the push proxy. We did not test this.

### Who receives notifications

Recipients are the **owner** of the table or view and everybody it is **shared with**: users, members of groups, and members of teams. Group and team shares are expanded to their members at the moment of the change.

Never notified:

- the person who made the change,
- users who only have access through a public link,
- users on other servers (federated shares).

Access is checked again whenever a notification is shown. If a user lost access, for example because a share was removed or the table was deleted, their notifications are **hidden but not deleted**. We did not test whether they appear again when access is restored.

### Notifications and Activity

The Activity stream and Tables notifications are separate:

- Activity entries are created for more events (for example tables and views created, renamed, deleted or shared). They go to everybody with access, whatever their Tables notification switches.
- In **Personal settings → Notifications**, below the **Activity** heading, the Activity app shows a **Tables** group with two entries: *A table or view was changed* and *A table or view was shared with you*. **Mail** and **Push** are both off by default. These checkboxes do not change Tables notifications, and the Tables switches do not change Activity.

![Activity settings, Tables group, Mail and Push unchecked for both entries](images/notifications/personal-settings-activity-tables.png)

A user who enables Activity push and also switches on Tables notifications may get two bell entries for the same change, one from each.

### Performance

Every row change looks up the recipients of the table and of **every view** of the table, and checks each recipient's personal settings. For views it also checks which rows each recipient can see. This adds to the cost of every row change on widely shared tables with many views. We did not measure it separately. See also [Shared tables and activity](Limitations#shared-tables-and-activity).

### API

The personal switches can be read and changed through the OCS API. The calls always act on the logged-in user.

- `GET https://nextcloud.example.com/ocs/v2.php/apps/tables/api/2/config/table/{id}`
- `GET https://nextcloud.example.com/ocs/v2.php/apps/tables/api/2/config/view/{id}`
- `POST https://nextcloud.example.com/ocs/v2.php/apps/tables/api/2/config/{key}` with body `{"value": true}`

`{key}` has the form `table:{id}:notify-row` or `view:{id}:notify-column` (URL-encoded). Possible settings: `notify-row`, `notify-column`, `notify-assigned`. Values must be JSON booleans (`true` or `false`), not strings.

---

## Known issues

- **Import notifications outside the web interface.** The plain-text version of the import result notification contains a literal `{table}` or `{view}` instead of the name, for example *"You have imported file to table {table}"*. The bell in the web interface is not affected. Emails and push notifications may show the placeholder. We did not test this.

---

## FAQ: why didn't I get a notification?

| Check | Details |
|---|---|
| Is the switch on for **this** table or view? | Everything is off by default. Settings are per table and per view. Switching on a table does not cover its views. |
| Did you make the change yourself? | You are never notified about your own changes. |
| Is the table or view shared with you? | Being assigned in a row does not give you access, and without access you get nothing. |
| Was the change in a view? | View notifications only cover rows you can see through the view's filter, and row updates only if a changed column is part of the view. |
| Was the row changed at all? | Saving a row without changes sends nothing. For **Assigned**, only newly added people, groups or teams count. |
| Was it a table or view change, a share or a mention? | These have no notifications. Look in the Activity stream. |
| Missing the import result? | Only background imports (more than 4,000 cells) send one, and only after the background job has run. |
| Did a notification disappear? | It is hidden when you lose access to the table or view. |
| Expected an email? | Emails depend on **Personal settings → Notifications** (default: Never), not on Tables. |

## FAQ: why do I get so many notifications?

- You switched on the same thing for a table **and** a view of it. You get one notification for each.
- Somebody imported a file. That means one notification per row.
- With **Content changes** and **Assigned** both on, an assignment produces two notifications.

Switch off what you don't need in **Table settings** or **View settings** → **Notifications**.
