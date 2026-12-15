# Data deletion in-app; account deletion route — spec and user instructions

Updated 2026-12-14 at the owner's direction: the main in-app button is
**Delete data** (never deletes the account, never signs the user out).
The Android store build additionally has a small **Delete account** link
under it for Google Play policy; the private web build has Delete data
only.

## In-app flow (Portal Settings, implemented)
Settings → **Delete data** (12 languages), two-step confirmation.
1. Confirm dialog explaining exactly what is deleted, with Cancel /
   Yes, delete data.
2. Delete Firestore documents for the user:
   `chemistryProgress/{uid}`, `physicsProgress/{uid}`,
   `biologyProgress/{uid}`, `geographyProgress/{uid}`,
   `historyProgress/{uid}`, `mathProgress/{uid}`
   (project `eiken-portal-29910`). Do NOT touch other apps' collections
   (e.g. Eiken `users/{uid}`).
3. Clear local learning-data keys on the device (all six subjects'
   progress/test keys). Language choice and the purchase cache
   (`learning-adventure-unlocked`) are kept.
4. The Firebase Authentication account is NOT deleted and the user stays
   signed in. Show confirmation that data deletion is complete (or a
   partial-failure message if the cloud copy could not be deleted, so the
   user can retry).
5. Deleting data does not affect the one-time in-app purchase
   (`full_unlock`, 0.99 USD (¥160 in Japan)): the purchase stays owned by the Google Play
   account and the unlock can be restored without paying again; deletion
   does not refund it (refunds via the store).
6. Note: progress still saved on another device may sync back from that
   device; delete data there too for a full reset.

## Account deletion route (Google Play requirement)
In-app (Android store build, implemented): Settings → small **Delete
account** link under Delete data (12 languages) → explanation panel →
confirm. Deletes the same six Firestore docs, clears local learning
data, deletes the Firebase Authentication user (native Google re-auth
when Firebase requires a recent login), then signs out to guest state.
Never touches Eiken `users/{uid}`.
Web URL: publish `pages/account-deletion.html` (EN/VI, support email
ntcuongjp@gmail.com) and declare that URL in Play
Console. Email requests: verify from the sign-in address, delete the
same Firestore docs + the Firebase Authentication user, reply
confirming, within 30 days.

## User-facing text (EN)
"Delete data permanently removes your learning progress for all six
subjects from this device and, if you are signed in, the synced copy in
the cloud. Your account stays signed in. This cannot be undone and does
not refund your one-time in-app purchase; the purchase stays on your
Google Play account and the unlock can be restored without paying again.
To delete the sign-in account itself, use the small Delete account link
under Delete data in Settings, or contact support from your sign-in
address."

## User-facing text (VI)
"Xóa dữ liệu sẽ xóa vĩnh viễn tiến độ học của cả sáu môn trên thiết bị
này và, nếu đang đăng nhập, bản đã đồng bộ trên đám mây. Tài khoản vẫn
giữ trạng thái đăng nhập. Không thể hoàn tác và không hoàn tiền mua trong
ứng dụng; giao dịch mua vẫn thuộc tài khoản Google Play của bạn và quyền
mở khóa có thể khôi phục lại mà không phải trả lại. Muốn xóa cả tài khoản
đăng nhập, dùng link nhỏ Xóa tài khoản dưới mục Xóa dữ liệu trong Cài
đặt, hoặc liên hệ hỗ trợ từ địa chỉ đã đăng nhập."

## Store notes
- Google Play: in-app Delete account link implemented in the Android
  store build; web URL still to host from `account-deletion.html`.
- Apple Guideline 5.1.1(v): if an iOS version is ever submitted, account
  deletion must be available in-app; revisit then.
- The app is free with a single one-time in-app purchase (`full_unlock`,
  0.99 USD (¥160 in Japan); declare in-app purchases = Yes). Never require creating an
  account to use the free trial content or a restored unlock.
