# Which hosted notification vendor fits Cadence?

Research for issue #10 (map: #9). All sources were read on 2026-12-02. Prices and limits change, so recheck them before signing up.

## Answer

**Recommend Knock. Fall back to Novu Cloud.**

- **Knock** is the closest match to the constraints. Its preference model is categories by channel type, its feed has unread, unseen and total counts, its user tokens expire, and its free plan includes the feed and preferences with unlimited workflows. The main cost is the jump to the first paid tier: $250 a month.
- **Novu** has an equally good headless API and a much cheaper first paid tier (from $30 a month). It ranks second because the free plan allows only 5 workflows, preferences are set per workflow rather than per category, and its expiring-token sign-in is not yet in the docs I read.

## Free tier and first paid tier

| Vendor | Free tier | First paid tier |
| --- | --- | --- |
| Knock | 10,000 messages a month, unlimited workflows, environments and seats; no hard cap; Knock branding stays | Starter, $250/month, 50,000 messages, then $0.005 each |
| Novu | 10,000 workflow runs a month, **5 workflows**, Dev + Prod, 3 members, feed kept 30 days | Pro, from $30/month, 30,000 runs, 20 workflows, feed kept 90 days |
| Courier | 10,000 sends a month | Business, $0.005 per send, including the first 10,000 |
| MagicBell | 1,000 deliveries a month, 1 project | Startup, $249/month, 50,000 deliveries |
| SuprSend | 10,000 notifications a month, **no preferences** | Essentials $100/month, still no preferences; they start at Business, $250/month (billed annually) |

Sources: [Knock pricing](https://knock.app/pricing), [Novu pricing](https://novu.co/pricing), [Novu limits](https://docs.novu.co/platform/developer/limits.md), [Courier pricing](https://www.courier.com/pricing), [MagicBell pricing](https://www.magicbell.com/pricing), [SuprSend pricing](https://www.suprsend.com/pricing).

**SuprSend is ruled out**: v1 needs preferences, and its free plan does not include them.

## Technical comparison

| Need | Knock | Novu | Courier | MagicBell |
| --- | --- | --- | --- | --- |
| Signed per-user token | RS256 JWT with expiry | HMAC subscriber hash; newer short-lived tokens | Scoped JWT with expiry | HS256 JWT |
| Server trigger SDK | `@knocklabs/node` | `@novu/api` | `@trycourier/courier` | `magicbell-js` |
| Headless feed | React hooks and JS client | React hooks and JS client | `useCourier` | JS client |
| Counts | unread, unseen, total | by filter, incl. read and seen | unread | unread |
| Mark seen / read | both, single and bulk | both, incl. `seenAll`, `readAll` | read and "opened"; no bulk seen found | both |
| Live updates | WebSocket | WebSocket | realtime connection | WebSocket |
| Preferences | categories x channel types | per workflow and per channel | topics x channels | categories x channels |
| Email later (Postmark or other) | Postmark | Postmark | Postmark | SES, SendGrid, Mailgun, SMTP |

## Knock

- **Tokens.** In "enhanced security mode" the browser sends a public key plus a JWT your server signs (RS256, `sub` = user id; `signUserToken` defaults to 1 hour). **The mode is off by default**, and while off the public key can act as any user. It must be switched on to meet the map's constraint. Tokens can be narrowed with grants, and the client has an `onUserTokenExpiring` refresh hook. [Security](https://docs.knock.app/in-app-ui/security-and-authentication.md)
- **Trigger.** `POST /workflows/{key}/trigger` with recipients and data; it runs asynchronously and accepts an `Idempotency-Key` (24 hours). [Trigger](https://docs.knock.app/api-reference/workflows/trigger.md), [idempotency](https://docs.knock.app/api-reference/overview/idempotent-requests.md)
- **Headless feed.** `useNotifications` and `useNotificationStore` give items and `total_count`, `unread_count`, `unseen_count`. With a custom UI, the app must call `markAllAsSeen()` itself. [Custom UI](https://docs.knock.app/in-app-ui/react/headless/feed.md), [API](https://docs.knock.app/in-app-ui/api-overview.md)
- **Live updates.** WebSocket `new-message` events, which "might be throttled". [API](https://docs.knock.app/in-app-ui/api-overview.md)
- **Preferences.** A preference set has `categories`, `channel_types` (`in_app_feed`, `email`, ...), `channels` and `workflows`. Unset values default to on. A workflow can be set to override preferences. `usePreferences` supports a custom screen. [Preferences](https://docs.knock.app/preferences/overview.md), [headless preferences](https://docs.knock.app/in-app-ui/react/headless/preferences.md)
- **Email later.** Add an email step; Postmark is a supported provider. [Postmark](https://docs.knock.app/integrations/email/postmark.md)
- **Environments.** An account starts with production only. "Enable environments" adds development and cannot be undone. [Environments](https://docs.knock.app/version-control/environments.md)
- **Retention.** Feed messages are kept without limit by default; logs 30 days. [Pricing](https://knock.app/pricing)

## Novu (fallback)

- **Tokens.** The documented method is `subscriberHash`, an HMAC-SHA256 of the subscriber id, enabled per environment. It has no expiry. [Prepare for production](https://docs.novu.co/platform/inbox/prepare-for-production.md). The published SDKs also offer short-lived (1 to 3600 seconds) subscriber tokens: `tokens.create` in `@novu/api` and `getToken` / `tokenEndpoint` in `@novu/react` 3.21. I found these in the package type definitions ([@novu/api](https://www.npmjs.com/package/@novu/api), [@novu/js](https://www.npmjs.com/package/@novu/js)), not in the docs.
- **Headless feed.** `useNotifications`, `useCounts`, mark read, `seenAll`, `readAll`, live by default. [Headless mode](https://docs.novu.co/platform/inbox/headless-mode.md), [JS SDK](https://docs.novu.co/platform/sdks/javascript.md)
- **Trigger.** `novu.trigger({ to, workflowId, payload })`. [TypeScript SDK](https://docs.novu.co/platform/sdks/server/typescript.md)
- **Preferences.** Global per channel, and per workflow per channel. There is no category setting; the UI groups workflows, for example by tag. [Preferences](https://docs.novu.co/platform/concepts/preferences.md), [grouping](https://docs.novu.co/platform/inbox/configuration/preferences.md)
- **The 5-workflow cap.** One workflow per preference category, with the text passed in the payload, would fit up to 5 categories on the free plan.
- US and EU regions on all plans. [Pricing FAQ](https://novu.co/pricing)

## Courier and MagicBell

- **Courier** is a reasonable third. It has scoped, expiring [JWTs](https://www.courier.com/docs/in-app/authenticate-users.md), a [headless hook](https://www.courier.com/docs/in-app/build-a-custom-inbox.md), [live sync and 1-year retention](https://www.courier.com/docs/in-app/how-the-inbox-behaves.md), and a [preferences client](https://www.courier.com/docs/in-app/customize-preferences.md). I found no unseen count or bulk mark-seen, which weakens a "new since you last looked" badge.
- **MagicBell** covers the list ([user JWT](https://www.magicbell.com/docs/api/authentication/user), [JS client and realtime](https://www.magicbell.com/docs/libraries/magicbell-js), [API reference](https://www.magicbell.com/docs/api/reference)), but has the smallest free tier and a $249 first step. I found no documentation for headless React hooks on its current docs pages.

## Fit with the app

The code uses React 19.2 and React Router 8.3.0 in framework mode with SSR, a Node server, and a cookie session holding an integer `userId`. `app/routes/layout.app.tsx` is the natural place for the provider. The DevUI switches user with a form post to `app/routes/api.switch-user.ts` followed by a redirect, so the layout stays mounted.

**Compatibility.** `@knocklabs/react-core` declares React 17, 18 or 19 as peers, `@novu/react` React 18 or 19, and `@trycourier/courier-react` React 18 or later (npm registry). None of the three needs a particular React Router version. I installed them in a throwaway folder and server-rendered a minimal headless component under React 19 with dummy keys: all three rendered without errors. This was not run inside Cadence or in a browser.

For Knock, use `@knocklabs/react-core` (hooks only). `@knocklabs/react` adds prebuilt components Cadence does not need.

**Two traps with Knock**, read from the source of `@knocklabs/client` 0.23.1 and `@knocklabs/react-core` 0.17.1, not reproduced in a running app:

1. **User switching.** When the user changes, the same client instance re-authenticates and reconnects its feeds, but I saw nothing that clears the feed's stored items. Mount the provider with `key={user.id}`, and render none when no user is selected.
2. **Token churn.** A changed token also tears down and reconnects. If a layout loader signs a fresh token on every revalidation (which follows each action), the socket will reconnect each time. Keep one token per user and refresh it through `onUserTokenExpiring` and a resource route.

**For the spec, whichever vendor wins:**

- Integer ids restart after a reseed, so a new person could inherit an old person's Notifications in a shared vendor environment. Namespace the external id (for example per developer or per database).
- Vendor tokens are only as trustworthy as the app session. Today the DevUI route lets anyone become any user, and the session secret is hard-coded.
- Keep the vendor behind two Cadence interfaces: a server one (trigger, sign token) and a client one (feed, counts, mark, preferences). Workflows and message templates are set up in the vendor, so a swap also means recreating those.
- The existing Postmark refund emails need no change.

## Not verified

- No vendor account was created and no authenticated API call was made. Delivery, latency, token enforcement and preference behaviour come from documentation.
- Knock: that enhanced security mode is available on the free plan is an inference, because it is not in the [list of Enterprise-only features](https://docs.knock.app/manage-your-account/knock-plans.md). Data residency options were not checked.
- Novu: the pricing comparison table's tick marks did not extract, so it does not confirm which plans include HMAC, the preferences component or headless use. Plan availability of subscriber tokens is unknown.
- Courier: which plan includes Inbox, preferences and per-channel choice within a topic was not found on the pricing page.
- MagicBell: whether the free tier stops or bills at 1,000 deliveries is unclear, and its packages were not installed or tested.
- Other vendors (for example OneSignal, Engagespot, Stream) were not evaluated.
- Company health (acquisitions, wind-downs) got only a quick web search, which found no such announcement.
