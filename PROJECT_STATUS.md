# DORADO project status

## Source inspected
The supplied file is `website/index.html` (originally named `Dorado – Online Shopping (6).html`).

## What the current file contains
- DORADO online shopping storefront UI and seeded sample products.
- Product browsing, search, cart/wishlist, checkout/order and admin-related interface code.
- A local storage helper using browser `localStorage`.
- A shared-database initialization attempt through `claude.use('user')` and `claude.use('db')`.

## Important limitations found in the source
- No Firebase SDK/configuration was found in the supplied HTML.
- If the Claude database service is unavailable, the code sets a message indicating that data stays in the current browser.
- Browser `localStorage` is not a shared online database. Customer accounts/orders stored this way will not automatically be visible on another device or to the store admin.
- Admin authorization must be enforced by a secure backend, not only by client-side UI logic.

## Before real customer launch
1. Create Firebase project.
2. Configure Firebase Authentication.
3. Create Firestore collections and strict Security Rules.
4. Replace the current database adapter with Firebase-backed operations.
5. Implement and verify the two authorized admin accounts securely.
6. Review checkout, COD/UPI payment status, order tracking, cancellations/refunds and customer notifications.
7. Add privacy policy, terms, contact details and data deletion process.
8. Test on multiple Android devices and browsers.
9. Host the production website over HTTPS.
10. Package the tested web app for Android and prepare a signed Android App Bundle (AAB).

Do not upload this starter ZIP directly to Play Console as an app. It is a source-and-planning package, not a compiled Android application.
