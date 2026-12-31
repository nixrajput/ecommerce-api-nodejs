# Changelog

All notable changes to the E-commerce API are listed here, newest first. Versions follow [Semantic Versioning](https://semver.org).

## 1.2.6

- Accept only picture data (PNG, JPEG, WebP, GIF or AVIF) for avatars and products.

## 1.2.5

- Fix a known vulnerability in `minimatch`, which the development server uses.

## 1.2.4

- Fix the known vulnerabilities in `axios`, `minimatch`, `mongodb` and `semver`.
- Update Mongoose, Stripe, Helmet, Cloudinary and the rate limiter. The API answers the same as before.
- List every required variable in the README, and the oldest pnpm version that works.

## 1.2.3

- Move to Node.js 26 and pnpm 12.

## 1.2.2

- Pin the Node.js version in `.nvmrc`.

## 1.2.1

- Close gaps in orders, startup and logout.

## 1.2.0

- **Changed:** `POST /payment/create` needs `orderItems` and takes the prices from the database. It ignores `amount`.
- Read the Stripe key from a variable.
- Upgrade the dependencies.

## 1.1.1

- Add the CI, release and security workflows.
