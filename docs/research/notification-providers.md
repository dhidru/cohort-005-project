# Which notification providers fit Cadence?

Research for [#7](https://github.com/dhidru/cohort-005-project/issues/7), part of map [#6 In-app Notifications for Cadence](https://github.com/dhidru/cohort-005-project/issues/6).

All sources were accessed on **2026-12-02**. Pricing pages change often, so check them again before committing to a plan.

## Criteria (from map #6)

- A free tier that covers development and a small production load
- Hosted SaaS is fine
- A React feed component or a headless API
- A Node server SDK for triggering
- Recipients identified by Cadence's own user id
- In-app feed only (no email, push or SMS)

## Summary ranking

| Rank | Provider | Verdict |
| ---- | -------- | ------- |
| 1 | **Knock** (leading candidate) | 10k messages/month free with no hard cap. Prebuilt React feed plus headless hooks. WebSocket real-time. Richest status model (seen/read/interacted/archived). Unlimited environments. JWT `sub` = Cadence user id. |
| 2 | **Novu** | 10k workflow runs/month free. Prebuilt `<Inbox />` plus headless hooks. WebSocket real-time. Read/unread/archive/snooze/delete. Open source and self-hostable. Free-tier activity retention is only 24h. |
| 3 | **SuprSend** | 10k notifications/month free. Drop-in and headless React SDK. Socket real-time. Read/unread/seen/archive. But the free feed shows SuprSend branding and the free tier drops several features (batching/digest, multi-tenant). |
| 4 | **Courier** | 10k sends/month free (test-environment sends count too). Prebuilt `CourierInbox` plus `useCourier()` hook. WebSocket real-time. Read/unread/archive. The pricing page doesn't say whether Inbox is in the free plan. |
| 5 | **MagicBell** | Only 1,000 deliveries/month free, and the next tier is $249/month. Prebuilt React components with swappable render props, but no documented headless hooks. |

## Per-provider findings

### Knock (leading candidate)

- **Free tier:** The Developer plan is $0. It includes "up to 10,000 messages per month", in-app feeds ("Unlimited feeds per recipient", Feed API and pre-built components), unlimited environments, 30-day log retention and unlimited feed retention. There's no hard cap: "We don't hard cap your messages." Removing Knock branding needs the paid Starter plan ($250/month, 50k messages). [knock.app/pricing](https://knock.app/pricing)
- **Feed UI:** `@knocklabs/react` ships pre-built components (`NotificationFeedPopover`, `NotificationFeed`, `NotificationIconButton`) and "a complete set of React hooks that you can use to build your own UI on top of". [React overview](https://docs.knock.app/in-app-ui/react/overview). The headless route uses `useNotifications(knockClient, channelId)` and `useNotificationStore(feedClient)`, which expose `items` and `metadata.unread_count`. With headless, "you're responsible for marking items as seen". [Headless feed](https://docs.knock.app/in-app-ui/react/headless/feed)
- **Real-time:** Clients receive "notifications over a websocket when new messages are sent to an in-app feed channel". [Feeds overview](https://docs.knock.app/in-app-ui/feeds/overview)
- **Read/unread/archive:** There are four independent engagement statuses: `seen_at`, `read_at`, `interacted_at` and `archived_at`. The feed API can filter by status and returns aggregate unread, read and seen counts. Message content can't be changed after sending; to replace a message, archive it and trigger the workflow again. [Message statuses](https://docs.knock.app/send-notifications/message-statuses), [Feeds overview](https://docs.knock.app/in-app-ui/feeds/overview)
- **Node SDK:** `@knocklabs/node` triggers a workflow with `client.workflows.trigger(key, { recipients, data })`. Recipients can be plain user ids or inline identify objects (which upsert the user), up to 1,000 per trigger. Runs are asynchronous. [knock-node README](https://github.com/knocklabs/knock-node), [Trigger API](https://docs.knock.app/api-reference/workflows/trigger)
- **Identity:** Enhanced security mode needs a backend-signed RS256 JWT whose `sub` claim is your own user id. The client calls `knockClient.authenticate({ id: currentUser.id }, token)`. The token can be generated "out-of-band without an additional network request". [Security & authentication](https://docs.knock.app/in-app-ui/security-and-authentication)
- **Testing without network calls:** Knock has no official offline or in-memory mock. For integration runs against Knock, `settings.sandbox_mode` on a trigger "generates and previews the messages without delivering them to the underlying providers", and `settings.skip_delay` skips delay steps. Both still call Knock's API. [Testing workflows](https://docs.knock.app/send-notifications/testing-workflows)

### Novu

- **Free tier:** $0 with 10,000 workflow runs/month. Activity-feed retention is 24 hours. The comparison table appears to list unlimited subscribers, but the column alignment was hard to confirm. Pro starts at $30/month (30k+ runs, 7-day retention). The pricing page doesn't clearly say whether Inbox is in the free plan. [novu.co/pricing](https://novu.co/pricing)
- **Feed UI:** `<Inbox />` is "prebuilt, ready-to-use, and fully customizable". Its sub-components are Bell, Notifications, InboxContent and Preferences, and styles, sub-components and icons can be overridden. For a fully custom UI, `@novu/react` (hooks) or `@novu/js` give "complete control over the look and feel". It requires React 18+ and supports React 19. [Inbox overview](https://docs.novu.co/platform/inbox/overview)
- **Real-time:** "The `@novu/js` client automatically maintains a WebSocket connection for real-time notification updates". `useNotifications`/`useCounts` update automatically, and there are events such as `notifications.notification_received` and `notifications.unread_count_changed`. [Headless mode](https://docs.novu.co/platform/inbox/headless-mode), [Headless examples](https://docs.novu.co/.mintlify/skills/inbox-integration/references/headless-inbox-examples.md)
- **Read/unread/archive:** `read`/`readAll`, `unread`, `archive`/`archiveAll`, `unarchive`, `snooze`/`unsnooze`, `delete`/`deleteAll`, and `completePrimary`/`completeSecondary` for action buttons. "Seen" exists only as a count filter. [Headless examples](https://docs.novu.co/.mintlify/skills/inbox-integration/references/headless-inbox-examples.md)
- **Node SDK:** `@novu/api` uses `novu.trigger({ workflowId, to: "subscriber-123", payload })`. `to` can be an object with `subscriberId`, which creates or updates the subscriber during the trigger. [Trigger examples](https://docs.novu.co/.mintlify/skills/trigger-notification/references/single-trigger-examples.md)
- **Identity:** `<Inbox />` takes the application identifier and a `subscriberId`, which can be Cadence's user id. Subscribers are created on first session. Securing it needs HMAC (`subscriberHash`). [Inbox overview](https://docs.novu.co/platform/inbox/overview)
- **Testing without network calls:** Novu is open source and self-hostable, so a local instance is possible. However, "some features exclusive to Novu's cloud-managed solution will not be available in a self-hosted environment", and Inbox features are named among them. Novu has no documented SDK mock. [Self-hosting](https://docs.novu.co/community/self-hosting-novu/overview)

### SuprSend

- **Free tier:** 10,000 notifications/month. The in-app feed is included but "displays SuprSend branding". The free tier doesn't include batching/digest, user preferences, throttling, multi-tenant and several other features. Log retention is 30 days. SuprSend doesn't stop sending above the cap. Essentials costs $100/month for 50k. [suprsend.com/pricing](https://www.suprsend.com/pricing)
- **Feed UI:** `@suprsend/react` offers drop-in components ("Pre-built UI with many customizable options") or headless ("build UI/UX from scratch"). The older `@suprsend/react-inbox` package has reached end of support. [React inbox](https://docs.suprsend.com/docs/inbox-react)
- **Real-time:** A socket connection (`initializeSocketConnection()`) delivers real-time feed updates. [JS in-app feed](https://docs.suprsend.com/docs/js-inapp-feed)
- **Read/unread/archive:** Each notification has `read_on` and `seen_on`, with `markAsRead`/`markAsUnread` and `markAsArchived`. A bulk API sets seen, clicked, dismissed, read, unread, archived and unarchived. Stores can filter by read or archived status. [JS in-app feed](https://docs.suprsend.com/docs/js-inapp-feed), [Multi tabs](https://docs.suprsend.com/docs/multi-tabs)
- **Identity / Node SDK:** Users are identified by `distinct_id`, which can be Cadence's id. Inbox authentication now uses signed JWT user tokens whose `entity_id` must equal the `distinct_id`. [React inbox](https://docs.suprsend.com/docs/inbox-react), [Users](https://docs.suprsend.com/docs/users). A Node SDK exists, but this research didn't examine its trigger API in depth.
- **Testing without network calls:** SuprSend has no documented offline mode.

### Courier

- **Free tier:** The Developer plan gives "10,000 sends a month". Sends from Test and custom environments count toward the limit. The Business plan charges $0.005/send from the first send. The pricing page doesn't say whether Inbox is in the free plan. [courier.com/pricing](https://www.courier.com/pricing)
- **Feed UI:** `@trycourier/courier-react` provides `<CourierInbox />`, `<CourierInboxPopupMenu />`, `<CourierToast />` and `<CourierPreferences />`, each with themes and custom-render options. `useCourier()` exposes the same client for building your own UI. It is client-side only in Next.js-style SSR. [Courier React SDK](https://www.courier.com/docs/sdk-libraries/courier-react-web)
- **Real-time:** "Call `inbox.listenForUpdates()` after you authenticate". This opens the WebSocket. [Courier React SDK](https://www.courier.com/docs/sdk-libraries/courier-react-web)
- **Read/unread/archive:** Messages carry `read`, `opened` and `archived` timestamps, and tabs filter by status or archived. The web SDK has `archive`/`unarchive`/`archiveAll`/`archiveRead`. [Courier React SDK](https://www.courier.com/docs/sdk-libraries/courier-react-web), [Courier JS SDK](https://www.courier.com/docs/sdk-libraries/courier-js-web)
- **Node SDK / identity:** `@trycourier/courier` sends with `client.send.message`, using a `user_id` recipient and `routing.channels: ["inbox"]`. The client signs in with `signIn({ userId, jwt })`, where the JWT is minted by your backend. [Node SDK](https://www.courier.com/docs/sdk-libraries/node), [Inbox overview](https://www.courier.com/docs/platform/inbox/inbox-overview)
- **Testing without network calls:** Courier has no documented offline mode, and test-environment sends still use up the free quota.

### MagicBell

- **Free tier:** The Builder plan is $0 with only **1,000 deliveries/month** and 1 project. Startup costs $249/month for 50k. The pricing page doesn't say whether the inbox is in the free plan. [magicbell.com/pricing](https://www.magicbell.com/pricing)
- **Feed UI:** `@magicbell/react` provides `Inbox` and `FloatingInbox`, customised through `ItemComponent`, `ButtonComponent` and `InboxComponent` props, CSS variables and `unstyled`. It documents no headless hooks. [React library](https://www.magicbell.com/docs/libraries/magicbell-react)
- **Real-time:** "MagicBell maintains a persistent connection to deliver notifications in real-time." [In-app channel](https://www.magicbell.com/docs/channels/in_app)
- **Read/unread/archive:** Users can "view, mark as read, archive, and delete notifications". The docs don't describe a separate "seen" state. [In-app channel](https://www.magicbell.com/docs/channels/in_app)
- **Node SDK / identity:** `magicbell-js` (Browser/Node client) creates broadcasts with `recipients: [{ externalId }]` (1–1,000 recipients). MagicBell recommends `external_id` for production, and it "cannot be changed or unset". The client authenticates with a User JWT. [Users](https://www.magicbell.com/docs/primitive/user), [Broadcast](https://www.magicbell.com/docs/primitive/broadcast), [JS client](https://www.magicbell.com/docs/libraries/magicbell-js)
- **Testing without network calls:** MagicBell has no documented offline mode.

## Testing without network calls (all providers)

None of the five documents an offline or in-memory mode for its server SDK. In each case the SDK is a thin HTTP client. The practical pattern applies to every candidate. It is a recommendation, not a provider claim:

1. Put the provider behind a small Cadence-owned module (for example, `notify(recipientUserId, notificationType, data)`).
2. Unit and integration tests swap that module for an in-memory fake, and assert on what would have been sent.
3. Optional end-to-end checks against a provider's development environment. Knock's `sandbox_mode` and unlimited environments make this cheapest there. Courier's test sends use up the free quota.

On the client, the React feed component can be stubbed in component tests, or the headless hooks wrapped behind a Cadence hook.

## Why Knock leads

- Its free tier fits the criteria best: 10k messages/month with no hard stop, unlimited feed retention and unlimited environments, so dev and prod are kept separate at no cost.
- It offers both a prebuilt feed and headless hooks, so Cadence can start prebuilt and move to a custom UI in its own design system without changing provider.
- Its status model (seen/read/interacted/archived) answers the map's open question on read/unread/archive behaviour with the most options.
- Identity maps directly: Cadence's user id becomes the recipient id and the JWT `sub`. The token is signed locally, which suits DevUI user switching.
- Its main cost is visible "Knock branding" on the free plan.

**Runner-up: Novu.** It is pick #2 if open source or self-hosting matters, or if the cheaper $30/month next tier matters. The 24h activity retention on its free tier makes debugging harder.
