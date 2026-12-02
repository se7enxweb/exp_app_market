# Changelog

## 1.0.0 (not released yet; shown to the owner first)

- Added: The App Market for the store sites: pricing models (one-time, subscription, free with paid support, tiers),
  promotions, Stripe, PayPal and TRON payments in test mode, the split with fees first and the commission, tax rules
  per country, invoices in the seller's name and commission invoices, licenses with registry keys, licensed installs,
  signed downloads, buying from a site's admin (claim API), refunds with the seller first and the store after 3 days,
  payouts with a holdback, partner levels, strikes, security deadlines, the seller score, verified-buyer and community
  reviews, mail through expqueue, support tickets, the seller dashboard, the App Market tab of the administration.
- Added: Tables on MySQL/MariaDB, PostgreSQL, SQLite, Oracle and MongoDB; console commands; the daily timer.
- Added: Unit tests and a local sandbox of the payment providers for end-to-end tests.
- Renamed: The mail table's column `sensitive` is `is_sensitive`: SENSITIVE is a reserved word in MariaDB and MySQL,
  so the table could not be created there (the schema test now checks those reserved words).
- Updated: The console commands find the installation when the extension is a symbolic link to a folder outside it
  (a site repository's extension folder): they use the folder the command runs in.
