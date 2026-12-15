# Data safety / App Privacy disclosure answers

Basis: free app with free trial content (first 3 lessons of each level —
Elementary / Middle School / High School — in each of the 6 subjects, plus
the first test set of each level in each subject; random test mode is
locked) and a single one-time in-app purchase of 0.99 USD (¥160 in Japan) (product
`full_unlock` via Play Billing on Android) that unlocks all 273 lessons and
the entire test bank. Optional Google sign-in via Firebase Auth + Firestore
sync, no ads, no subscription, no analytics/advertising SDKs, no
location/contacts/media. Declare **in-app purchases = Yes**. Google Play
(or Apple) processes the payment; the app never collects card/payment
details and receives only the purchase/entitlement status needed to unlock
content.

## Google Play — Data safety form
- Does your app collect or share user data? **Yes (collect; not share for
  ads/tracking).** Data is encrypted in transit (HTTPS/Firebase). Users can
  request deletion (in-app + web URL).
- **Personal info → Email address:** collected, optional (only on Google
  sign-in), purpose: account management / app functionality. Not shared.
- **Personal info → Name:** collected, optional (Google display name),
  purpose: account management. Not shared.
- **Personal info → User IDs:** collected (Firebase UID), optional,
  purpose: account management, app functionality. Not shared.
- **App activity → Other user-generated content / app interactions:**
  learning progress, stars, test scores/history synced to Firestore,
  optional, purpose: app functionality. Not shared.
- **Financial info → Purchase history:** not collected/shared by us. The
  one-time in-app purchase (`full_unlock`, 0.99 USD (¥160 in Japan)) is handled entirely by
  Google Play; the app receives only the entitlement status needed to
  unlock content and never receives card/payment details.
- Location, health, messages, photos/videos, audio, files, contacts,
  calendar, device/advertising IDs, payment card details: **not collected**.
- Data collected is not used for advertising, marketing or tracking.
- Account creation: yes, optional, via Google. Account deletion: in-app
  and web (see account-deletion.md).

## Apple — App Privacy labels
- **Data linked to you:** Contact Info (email, name), Identifiers (user ID),
  Usage Data (learning progress/test results) — purpose: App Functionality.
- **Data not linked to you:** none collected.
- **Purchases:** declare the one-time in-app purchase (`full_unlock`,
  0.99 USD (¥160 in Japan)); it is processed by Apple, the app receives only the
  entitlement status needed to unlock content, and no card/payment details
  are collected by us.
- **Data used to track you:** none. No third-party advertising/analytics.
- Privacy policy URL required: privacy.html

## Notes for both stores
- Sign-in is optional; the free trial content works without an account
  (state this in review notes, together with the free-trial limits and the
  one-time unlock, to reduce account-requirement issues).
- Children/families: free app with free trial content and a single one-time
  in-app purchase (0.99 USD (¥160 in Japan) `full_unlock`; declare in-app purchases = Yes),
  no ads, no subscription, no behavioral profiling, minimal data,
  parent-managed optional sign-in. Payment is processed by the store; the
  app does not collect card/payment details.
- If analytics (e.g. Firebase Analytics) is ever added, update this
  disclosure, the privacy policy and both store forms first.
