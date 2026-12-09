# HALAWY

An Arabic/English sweets shop built with Next.js (App Router): searchable catalogue, item pages, cart, manual-transfer checkout, order confirmation, and an admin area for items and orders.

- Full name in the footer and on the About page: احمد عصام محمد توفيق حسن
- Contact and payment: 01203151804 (Vodafone Cash / InstaPay). Payment is a transfer; orders are confirmed by hand.
- No payment gateway, no card data, no database. Data lives in `data/*.json`; in production it is read and written through the GitHub Contents API when `GH_TOKEN_STORE` is set.
- Admin sign-in: owner email (`ADMIN_EMAIL`) plus `ADMIN_PASSWORD`.
- Arabic UI uses El Messiri; `/ar` renders RTL.


## Privacy

The site never stores a visitor's name, phone, address, note or transfer reference. Orders and enrolments keep only a reference, item or course, quantity, amount, status and timestamp. Visitors type their details into the form, but those stay in the browser: the page builds a WhatsApp message to the owner from them and nothing is sent to the server.
