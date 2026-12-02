# goatflow-checkout

Framework-free browser SDK for GOAT Flow hosted checkout. It opens the
GOAT Flow-hosted checkout interface in a top-level popup, tab, or full-page
redirect. Depending on the deployment and merchant/product configuration, the
hosted page can offer a direct ERC-20 transfer or Card. Crypto payers connect a
wallet and need token balance plus native gas; Card payers complete the hosted
card flow and do not need a crypto wallet.

Start with the [Developer Quick Start](../docs/goat-flow-developer-quickstart.md)
for hosted crypto checkout. Card session fields and an example are in the
[API Reference](../docs/goat-flow-api-reference.md#9-hosted-checkout-sessions).

## Install

```bash
npm install goatflow-checkout@0.2.0
```

The package also builds `dist/checkout.global.js` as a browser IIFE for
self-hosted script-tag delivery. Do not assume the file is deployed at a fixed
GOAT Flow URL; use the npm import above unless your deployment contract provides
a script URL.

```html
<script src="/vendor/checkout.global.js"></script>
```

<a id="crypto-product-checkout"></a>

## Product checkout

`open({ merchant, productKey })` opens the merchant's configured Product payment
page without a merchant backend. The page can offer Crypto, Card, or both
according to the merchant and Product configuration. The browser carries the
product key, never the amount; the Product price remains server-authoritative.
This example uses the Mainnet Checkout origin; use
`https://flow-quickpay.testnet3.goat.network` with a
Testnet3 merchant/Product when testing there.
Here, `button` is the pay button and `statusLine` displays a message to the buyer.

```ts
import { GoatCheckout } from 'goatflow-checkout'

const goat = GoatCheckout({ origin: 'https://flow-quickpay.goat.network' })

button.addEventListener('click', () => {
  const product = { merchant: 'acme', productKey: 'mug' }
  goat.open({
    ...product,
    display: 'popup', // also: 'tab' or 'redirect'
    onSuccess: (result) => {
      // Confirm the payment on your backend before recording it as complete.
      console.log(result)
    },
    onError: (reason) => {
      if (reason === 'popup_blocked') {
        goat.redirectToCheckout(product)
      } else if (reason === 'opener_unavailable') {
        statusLine.textContent = 'Continue in the checkout window you already opened.'
      } else {
        console.error(reason)
      }
    },
  })
})
```

`open()` must run synchronously inside the user gesture so browsers do not block
the popup or tab.

## Hosted Checkout Session

Create and save the DIRECT session on your backend. Validate its URL against
the configured Checkout origin. The [Quick Start](../docs/goat-flow-developer-quickstart.md#4-open-checkout-in-the-browser)
shows how to fetch and validate your application's response. Use the validated
result to open checkout or display the current status.

```ts
if (result.action === 'checkout') {
  const goat = GoatCheckout({ origin: result.origin })
  goat.redirectToCheckout({ checkoutId: result.checkoutId })
} else if (result.action === 'status') {
  statusLine.textContent = result.message
} else {
  throw new Error('Unexpected checkout response')
}
```

To open a new tab, prepare the SDK instance in the `checkout` branch before
the buyer clicks. Call `goat.open({ checkoutId: result.checkoutId, display: 'tab' })`
from the click handler.

The hosted page reads the session terms. The server SDK response exposes
`checkoutType` as `string`; public merchant integrations use `DIRECT` and
handle unknown future values explicitly.

## Payment modes and amount integrity

| Browser call | Price source | Backend | Intended use |
| --- | --- | --- | --- |
| `open({ merchant, productKey })` | QuickPay product configured server-side | No | Fixed catalog item; Crypto and/or Card according to merchant and Product configuration |
| `open({ checkoutId })` | HMAC-created Checkout Session | Yes | Dynamic Crypto and/or Card checkout; operator-provisioned compatibility sessions |
| `openCustom({ merchant, amount })` | Browser-supplied amount | No | Donation/custom payment only |

For `openCustom`, the buyer enters the amount. Record the amount your backend
confirms for that payment.

PayKit's `createFiatCheckoutLink()` or `create-card-checkout` provides another
way to create a Card payment link directly for an eligible Product. The payer
completes payment on the hosted page.

The `stablecoin-only` Product comments in the published `0.2.0` type
declarations are outdated. That version can continue to open the Product page,
whose available payment methods come from merchant and Product configuration.

`checkoutType` and payment rail are different dimensions: a server-created
`DIRECT` session may offer `crypto`, `fiat`, or both. The browser package opens
the opaque session and does not decide eligibility or amounts. Card enablement,
currency, Stripe mode, and provider status remain deployment and merchant
configuration.

### Compatibility aliases and session variants

The package retains `openDelegate({ handle })` and
`redirectToDelegateCheckout({ handle })` as deprecated aliases for one
compatibility cycle. Server SDK types also retain an operator-provisioned
DELEGATE session value. These are not part of the current public onboarding path;
the merchant API secret remains backend-only, and availability must come from an
explicit deployment contract. See the
[API Reference](../docs/goat-flow-api-reference.md) for the canonical compatibility
fields and signature endpoint.

<a id="security-and-delivery"></a>

## Browser security and payment confirmation

- The configured `origin` is the trust anchor. It must be HTTPS, except loopback
  HTTP for local development, and must not include a path, query, or credentials.
- `display: 'popup'` and `display: 'tab'` use a hardened `postMessage` channel
  validated by exact origin, exact window source, and a per-open random nonce.
- Use `onSuccess` to update the browser UI. Record the payment as complete
  when your backend verifies a completed payment status or a completion
  webhook supported by your deployment.
- Redirect URLs are honored only when allowed by the merchant's redirect
  allowlist. Follow [Configure return URLs](../docs/merchant-guide.md#checkout-return-urls)
  before creating a session with `successUrl` or `cancelUrl`.
- On `opener_unavailable`, leave the checkout window open. The buyer can still
  pay there even though the opener cannot receive updates. Reopening a Product
  by its key can start another checkout. For a server-created session, check
  its status on your backend and reuse the saved `checkoutId` if it is still payable.

Server-created sessions default to `/paykit/direct` or `/paykit/delegate`.
Pass `checkoutType: 'DELEGATE'` for the latter; DIRECT is the default.
Use `checkoutSessionPath` to override both session routes, for example
`'/checkout'` when migrating an older hosted deployment. Product/custom
QuickPay keeps `/quickpay/checkout` and the `quickpayCheckoutPath` /
legacy `checkoutPath` configuration.

## Develop

```bash
npm install
npm run build
npm run test:run
npm run typecheck
```

The tests cover URL validation, popup/tab lifecycle, exact message-channel checks,
success/cancel races, superseded opens, and deprecated alias behavior.

See the [Changelog](./CHANGELOG.md).
