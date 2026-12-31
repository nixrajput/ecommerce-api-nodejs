# AI agent guidelines

## Project

**ecommerce-api-nodejs** is the REST API of a small online shop: accounts, products, reviews, orders and Stripe payments. It uses Express 5, Mongoose 9 and plain JavaScript (CommonJS). `ecommerce-web-reactjs` is its web shop, and `ecommerce-mern` holds a similar API and shop in one repo. Beginners learn from this code, so keep it simple to read.

| Path | What it does |
| --- | --- |
| `src/server.js` | Loads `.env.local`, connects to MongoDB, adds the health route and starts the server |
| `src/app.js` | Builds the Express app: CORS, Helmet, rate limit, body parsers, and the error handler at the end |
| `src/modules/<name>/` | `user`, `product`, `order` and `payment`, each with its routes, controllers and models |
| `src/modules/order/pricing.js` | The only place that calculates what a customer pays |
| `src/middlewares/` | Login check, admin check, rate limits and error handling |
| `src/utils/` | Stripe client, email, the picture check, and the product search and filter |
| `test/security.test.js` | All tests |

## Commands

Use Node.js 26 (`.nvmrc`) and the pnpm version in `packageManager`.

```bash
pnpm install --frozen-lockfile
pnpm dev     # http://localhost:4000
pnpm test
```

Run the tests before you call a change done. CI runs the same ones. They need no settings and no database, and they replace Stripe and SendGrid with stubs. There is no lint or build script.

WARNING: `pnpm dev` uses the database, Stripe account and mail account in `.env.local`. Do not test with real ones.

## Rules that protect money and accounts

The tests cover most of these rules. Never weaken a test to make a change pass.

1. **Prices come from the database.** `priceOrder` ignores every price in the request. The payment and the order both use it.
2. **Stripe decides if an order is paid.** `createNewOrder` reads the PaymentIntent from Stripe and compares its status, amount, currency and user. Never trust `paymentInfo.status` from the request.
3. **One payment pays for one order.** The unique index on `paymentInfo.id` stops two requests at the same time. Keep it.
4. **`sanitizeFilter` is on for every query**, so a request cannot send MongoDB operators. If your own code needs an operator, wrap it in `mongoose.trusted()`, and never put request data in it unchecked.
5. **Each private route starts with `isAuthenticatedUser`**, and each admin route also has `authorizeRoles("admin")`. The user id comes from the token, never from the request.
6. **A password change, a password reset and a logout end every older token.** `auth.js` compares the time of the token with `passwordChangedAt` and `tokensValidAfter`.
7. **Users never set their own role.** Only the admin route changes `role`.
8. **Another user's order is a 404**, so nobody can find out which order ids exist.
9. **Responses never contain a password hash or a reset token.** `toJSON` in `userModel.js` removes them.
10. **The reset link uses `FRONTEND_URL`**, never the `Host` header, because a visitor can forge that header.
11. **Keep `authLimiter`** on the register, login and password routes.
12. **Avatars and product images are picture data.** `pictureData.js` checks each one before an upload and before the old picture is deleted.

## Things that are easy to break

- **The totals must match the web shop.** `src/components/modules/checkout/order-summary/index.jsx` in `ecommerce-web-reactjs` shows the same calculation. If you change one, change both.
- **A merge to `master` deploys.** Vercel builds this repo through `vercel.json` and puts every merge into production. The demo shop uses it.
- **Do not change a response without the web shop.** It reads fields such as `result`, `results`, `token` and `client_secret`.

## Dependencies and CI

- Pin every dependency to an exact version and commit `pnpm-lock.yaml`.
- The `overrides` in `pnpm-workspace.yaml` replace versions with known vulnerabilities. `minimatch` needs one because `nodemon` allows only version 10, which has no fix. Remove an override when its parent package allows a fixed version.
- `build` and `version bumped` are required checks. Never rename those jobs.
- Pin each action to a full commit SHA, with the version in a comment.
- Give each workflow `permissions` and a `concurrency` group. Give each job `timeout-minutes`. A new run must never cancel a release.
- Set `persist-credentials: false` on each checkout. Never use `pull_request_target`.

## Conventions

- Write Conventional Commits. `.gitmessage` has the format.
- `master` changes only through a squash-merged PR. The PR title becomes the commit message. Never run the `push` script in `package.json`: it commits everything and pushes to `master`.
- Raise `version` in `package.json` in every PR that changes more than `.github/` or `.nvmrc`, and add an entry to `CHANGELOG.md`. After the merge, `release.yml` creates the tag and the GitHub release.
- Write one line per paragraph and per list item in Markdown. Never use an em dash.
- Write comments that explain why, not what.
