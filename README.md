### E-commerce plugins, APIs and tools — tested, statically analysed, ready to run

Shop extensions for Shopware and PrestaShop, backend services in PHP and Java, a command-line tool in Rust.
Every repository below shows how it is tested, with the numbers from the latest run, and the steps from a fresh clone to a running result.

| Area | Stack, with the repository that proves it |
|---|---|
| E-commerce | Shopware 6.6 plugin (Symfony 7.4) · PrestaShop 8 / 9 module — [shopware-quick-order](https://github.com/genescu/shopware-quick-order), [prestashop-custom-assets](https://github.com/genescu/prestashop-custom-assets) |
| PHP backend | PHP 8.3 · PDO with MySQL, MariaDB, SQLite · Composer — [sales-reporting](https://github.com/genescu/sales-reporting) |
| Java backend | Java 21 · Spring Boot 3.5 · JPA / Hibernate 6.6 · PostgreSQL 17 · Docker Compose — [ships-and-ports-api](https://github.com/genescu/ships-and-ports-api) |
| Rust | Rust 2024 · tokio · reqwest (rustls) · GitHub Actions CI — [rust-currency-converter](https://github.com/genescu/rust-currency-converter) |
| Front end | Bootstrap 5.3 without jQuery · WCAG 2.2 AA — [responsive-shop-template](https://github.com/genescu/responsive-shop-template) |
| Quality | PHPStan level 8 · PHP-CS-Fixer · PHPUnit · JUnit 5 · clippy and rustfmt · W3C validator · axe-core — see each project's "Code Quality" and "Testing" sections |

#### Selected projects

- **[shopware-quick-order](https://github.com/genescu/shopware-quick-order)** — Shopware 6.6 plugin: customers order by product number, with live suggestions and the price they really pay.<br>
  _PHPStan level 8 and max · 41 tests, 98 assertions · checked in a shop at 390, 744 and 1440 px_
- **[prestashop-custom-assets](https://github.com/genescu/prestashop-custom-assets)** — PrestaShop 8 / 9 module: adds external CSS and JavaScript from the back office, with strict URL validation.<br>
  _PHPStan level 8 on PrestaShop 8.2 and 9.2 · PrestaShop coding standard · 31 tests_
- **[rust-currency-converter](https://github.com/genescu/rust-currency-converter)** — Command-line currency converter for fiat and crypto (BTC, ETH, XMR) that falls back to cached rates offline.<br>
  _60 tests, all offline · clippy with warnings as errors · CI on every push_
- **[ships-and-ports-api](https://github.com/genescu/ships-and-ports-api)** — Spring Boot REST API: imports ship port calls from CSV into PostgreSQL and answers port questions.<br>
  _42 JUnit 5 tests, 7 of them on a real PostgreSQL · path-traversal tests for uploads_
- **[sales-reporting](https://github.com/genescu/sales-reporting)** — Framework-free PHP: transactional JSON import and a filterable sales report on MySQL or SQLite.<br>
  _60 tests, 185 assertions · prepared statements, Content-Security-Policy, XSS test_
- **[responsive-shop-template](https://github.com/genescu/responsive-shop-template)** — Static responsive shop front end on Bootstrap 5.3, no jQuery and no build step.<br>
  _W3C validator: 0 errors · axe-core WCAG 2.2 AA: 0 violations at 390, 744 and 1440 px_

<!-- card: new project -->

<p>
  <a href="https://github.com/genescu/shopware-quick-order"><img src="assets/shopware-quick-order.png" alt="shopware-quick-order: quick order form with live product suggestions" width="49%"></a>
  <a href="https://github.com/genescu/prestashop-custom-assets"><img src="assets/prestashop-custom-assets.png" alt="prestashop-custom-assets: module settings in the PrestaShop 9 back office" width="49%"></a>
  <a href="https://github.com/genescu/responsive-shop-template"><img src="assets/responsive-shop-template.jpg" alt="responsive-shop-template: product grid at 1440 px" width="49%"></a>
  <a href="https://github.com/genescu/sales-reporting"><img src="assets/sales-reporting.png" alt="sales-reporting: filterable sales report page" width="49%"></a>
</p>

#### Get in touch

Questions about the code or a project: open an issue in the matching repository — answers come there.
