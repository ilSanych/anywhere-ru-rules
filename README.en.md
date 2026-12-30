[Русский](README.md) | [English](README.en.md)

# anywhere-ru-rules

Routing rule sets (`.arrs`) for direct access (`Direct`) to Russian banks, government services, marketplaces, transport, telecom providers, and media services in the Anywhere client.

## Contents

- `ru-bundle-direct.arrs` — combined set of all rules from the five topic files (176 rules; separate rule sets are not needed when using this file).
- `ru-banks-direct.arrs` — Sberbank, SBP, NSPK, Bank of Russia, major Russian banks, brokers, and Yandex ID auth (61 rules).
- `ru-gov-tax-direct.arrs` — Gosuslugi, FTS (Federal Tax Service), SFR, FSSP, Rosreestr, MVD, GIBDD, and `mos.ru` (14 rules).
- `ru-marketplaces-delivery-direct.arrs` — Ozon, Wildberries, Yandex Market/Eda/Lavka/Delivery, Yandex ID auth, Megamarket, Kuper, Samokat, Avito, retail stores, and delivery services (36 rules).
- `ru-navigation-travel-direct.arrs` — 2GIS, maps, taxi, carsharing, parking, Russian Railways (RZD), airlines, and booking services (35 rules).
- `ru-telecom-media-direct.arrs` — telecom operators, VK, Odnoklassniki, Mail.ru, Dzen, and video/audio services (35 rules).

## Quick Import

Open the desired link on a device with Anywhere installed:

- All services in one file: `anywhere://add-rule-set?link=https://raw.githubusercontent.com/ilSanych/anywhere-ru-rules/main/ru-bundle-direct.arrs`
- Banks and SBP: `anywhere://add-rule-set?link=https://raw.githubusercontent.com/ilSanych/anywhere-ru-rules/main/ru-banks-direct.arrs`
- Government services and FTS: `anywhere://add-rule-set?link=https://raw.githubusercontent.com/ilSanych/anywhere-ru-rules/main/ru-gov-tax-direct.arrs`
- Marketplaces and delivery: `anywhere://add-rule-set?link=https://raw.githubusercontent.com/ilSanych/anywhere-ru-rules/main/ru-marketplaces-delivery-direct.arrs`
- Navigation, transport, and tickets: `anywhere://add-rule-set?link=https://raw.githubusercontent.com/ilSanych/anywhere-ru-rules/main/ru-navigation-travel-direct.arrs`
- Telecom operators, social networks, and media: `anywhere://add-rule-set?link=https://raw.githubusercontent.com/ilSanych/anywhere-ru-rules/main/ru-telecom-media-direct.arrs`

## Notes

- After importing, assign the `Direct` policy to each rule set and place it above general proxy rules.
- If you connect the combined `ru-bundle-direct.arrs` file, you do not need to add the individual `ru-*-direct.arrs` sets.
- All rules use the `DOMAIN-SUFFIX` format and automatically cover root domains and subdomains.
- The subdomains `finance.ozon.ru`, `maps.yandex.net`, and `parking.mos.ru` are intentionally kept in the individual topic files so that each set works standalone when imported separately (in the combined file, they are already covered by `ozon.ru`, `yandex.net`, and `mos.ru`).
- The authentication domains `passport.yandex.ru` and `sso.yandex.ru` are included in both the banks and marketplaces topic files for standalone use and appear once in `ru-bundle-direct.arrs`.

## Updates and Feedback

- Quick import links point to the `main` branch, so rule sets stay up to date without changing the link in the client.
- New domains are added as needed.
- If a Russian service still routes through the proxy, open an [Issue](https://github.com) in the repository with the service name, the domain (if known), and the matching rule set file.

## License

This project is licensed under the [BSD 2-Clause License](LICENSE). Copyright (c) 2026, ilSanych.
