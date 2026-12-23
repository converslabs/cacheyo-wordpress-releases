# Changelog

Cacheyo for WordPress. Newest first.
## 1.0.0 - 2026-12-15
### Added
- First release of Cacheyo for WordPress, by ConversLabs, for WordPress 6.4 or newer and PHP 8.1 or newer. Cacheyo works once your site is connected to your account at app.cacheyo.com. Until then it does nothing and your site runs as before.
- Page cache: visitors who are not logged in and have an empty cart get a saved copy of each page, served before WordPress loads.
- Cart, checkout, account and login pages are never cached, for WooCommerce, Easy Digital Downloads, FluentCart and SureCart. Visitors with items in the cart or who are logged in always get fresh pages.
- Membership, course, directory, access-control and language plugins are recognised; their private pages are never cached and their pages are cleared when their content changes.
- Changing a post, a product's price or stock, or a listing clears the pages that show it straight away.
- Overview on the Cacheyo screen: pages cached, the space they use, and how many visits in the last 24 hours got a saved page.
- Never cache: add your own addresses (a page covers the pages under it; `*` matches any text), cookies and address parameters.
- Moving from another cache plugin: Cacheyo finds the excluded addresses and cookies saved by WP Rocket, LiteSpeed Cache, W3 Total Cache, WP Super Cache, WP Fastest Cache, Breeze, SiteGround Optimizer or Hummingbird, shows them, and imports them with one click. Their own settings are never changed.
- Optimiser level: Off, Safe or Balanced. On a store or members site it stays Off until you choose a level.
- CDN: with an active plan, start the Cacheyo CDN from the Cacheyo screen. It checks each step, shows the one DNS record to add and can email the steps to whoever manages your DNS. Once the CDN is live, clearing a page in Cacheyo clears it at the CDN too.
- After a clear, the cleared pages (home first) are fetched again in the background, so the next visitor gets a saved page.
- Updates come from Cacheyo and show on the Plugins screen like any other plugin. Each download is checked against its published SHA-256 before it is installed.
- WP-CLI commands (`wp cacheyo status`, `purge`, `refresh`, `config`) and a Site Health check.

