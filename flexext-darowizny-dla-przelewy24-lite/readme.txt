=== FlexExt Darowizny dla Przelewy24 Lite ===
Contributors: flexext
Donate link: https://flexext.dev
Tags: darowizna, darowizny, przelewy24, fundacja, zbiorka
Requires at least: 6.0
Tested up to: 7.1
Requires PHP: 7.4
Stable tag: 1.2.3
License: GPLv2 or later
License URI: https://www.gnu.org/licenses/gpl-2.0.html

Collect online donations in Poland via Przelewy24 (BLIK, cards, bank transfer). Szybkie darowizny online dla fundacji, NGO i zbiórek.

== Description ==

**FlexExt Darowizny dla Przelewy24 Lite** to lekka, bezpieczna i dostępna cyfrowo wtyczka WordPress stworzona do zbierania wpłat online (**darowizna** / **darowizny**) w Polsce za pośrednictwem oficjalnej bramki płatniczej **Przelewy24** (PayPro SA). Każda **fundacja**, stowarzyszenie, organizacja NGO oraz **zbiorka** (zbiórka charytatywna) może przyjmować szybkie wpłaty bez prowizji pośredników.

Zaprojektowana specjalnie dla polskich organizacji pozarządowych (NGO), fundacji, stowarzyszeń, parafii, zbiórek charytatywnych, twórców internetowych oraz projektów open-source. Odwiedzający mogą przekazać wsparcie błyskawicznie za pomocą najpopularniejszych metod płatności w Polsce: **BLIK**, szybkich przelewów online (pay-by-link ze wszystkich polskich banków) oraz kart płatniczych (Visa, Mastercard, Apple Pay, Google Pay).

Darczyńca wybiera jeden z trzech skonfigurowanych progów kwotowych w polskich złotych (PLN) i jednym kliknięciem przechodzi bezpośrednio do bezpiecznej płatności Przelewy24.

### Główne możliwości (Wersja Lite)

* **0% Dodatkowych Prowizji:** Wtyczka nie pobiera żadnych opłat pośrednich ani prowizji od wpłat. 100% zebranych środków trafia bezpośrednio na Twoje konto sprzedawcy w Przelewy24.
* **BLIK i wszystkie polskie banki:** Natywna obsługa płatności BLIK, mBank, PKO BP, Santander, ING, Bank Pekao, Alior Bank, Millennium oraz wszystkich banków obsługiwanych przez Przelewy24.
* **3 Konfigurowalne Kwoty Darowizn:** Ustaw dowolne trzy progi kwotowe w PLN (np. 10 zł, 20 zł, 50 zł lub 20 zł, 50 zł, 100 zł), aby maksymalnie ułatwić darczyńcom szybką wpłatę.
* **Niezwykle lekka i szybka:** 100% lokalne renderowanie w WordPressie bez zewnętrznych skryptów śledzących i bez obciążania strony.
* **Pełna dostępność cyfrowa (WCAG 2.1 AA):** Wysoki kontrast kolorów, pełna obsługa klawiatury (wyraźny focus) oraz semantyczne atrybuty ARIA.
* **Tryb testowy (Sandbox):** Wbudowana obsługa środowiska testowego Przelewy24 Sandbox pozwala przetestować cały proces wpłaty przed uruchomieniem zbiórki na żywo.
* **Prosty Shortcode:** Osadź widżet darowizn na dowolnej stronie, we wpisie lub w sekcji za pomocą krótkiego kodu `[flexext_lite]`.

### Kompatybilność / Works With

Works with WordPress Gutenberg Block Editor, Classic Editor, Elementor, Divi, Kadence, Astra, and GeneratePress via the `[flexext_lite]` shortcode, and integrates directly with the official Przelewy24 REST API without requiring WooCommerce.

Wtyczka współpracuje z edytorem blokowym WordPress Gutenberg, Edytorem Klasycznym, kreatorami Elementor, Divi, Astra oraz GeneratePress (bez konieczności instalowania ciężkiego sklepu WooCommerce).

### Potrzebujesz większych możliwości? Sprawdź wersję FlexExt PRO

Dla rozbudowanych kampanii zbiórkowych odwiedź [stronę FlexExt Darowizny Przelewy24 PRO](https://flexext.dev/en-gb/product/p24-donations-pro-wordpress?utm_source=wporg&utm_medium=readme&utm_campaign=p24-lite), aby poznać **FlexExt Darowizny Przelewy24 PRO**:
* Pole własnej kwoty darowizny (darczyńca może wpisać dowolną kwotę)
* Obsługa wielu walut (PLN, EUR, USD, GBP)
* Pasek postępu celu zbiórki z licznikiem wpłat na żywo
* Pływający widżet darowizn (floating widget) na urządzeniach mobilnych i komputerach
* Publiczna lista darczyńców z opcją wpłaty anonimowej i komentarzem wspierającego
* Własne logo, pełna personalizacja kolorów oraz dedykowane strony podziękowania

---

### English Summary / Description in English

**FlexExt Darowizny dla Przelewy24 Lite** is a lightweight, secure, and accessible WordPress donation plugin built for collecting online donations (**darowizna / darowizny**) in Poland through the **Przelewy24 (PayPro SA)** payment gateway.

Designed for Polish non-profit organizations, foundations (**fundacja**), associations (**stowarzyszenia**), charities, fundraising campaigns (**zbiorka**), content creators, and open-source projects. Visitors can donate instantly using Poland's most popular payment methods: **BLIK**, fast online bank transfers (pay-by-link), and credit/debit cards (Visa, Mastercard).

* **0% Platform Fees:** 100% of donation funds go directly to your Przelewy24 merchant account.
* **3 Configurable Fixed Amounts:** Set three preset donation tiers in Polish Zloty (PLN).
* **Works With Any WordPress Theme or Builder:** Compatible with WordPress Gutenberg Block Editor, Classic Editor, Elementor, and Divi — standalone without WooCommerce.
* **Accessible (WCAG 2.1 AA) & Lightweight:** Local rendering with zero tracking scripts.
* **Easy Shortcode:** Place `[flexext_lite]` on any page or post.

== External Services ==

Wtyczka komunikuje się bezpośrednio z bramką płatniczą **Przelewy24** (prowadzoną przez PayPro SA, ul. Pastelowa 8, 60-198 Poznań) w celu rejestracji i procesowania transakcji płatniczej wyłącznie w momencie kliknięcia przycisku wpłaty przez darczyńcę.

This plugin communicates directly with the **Przelewy24 Payment Gateway** (operated by PayPro SA, ul. Pastelowa 8, 60-198 Poznań, Poland) to register and process payment transactions only when a donor clicks a donation amount button:
* **Dostawca usługi / Service Provider:** PayPro SA (Przelewy24)
* **Wykorzystywane adresy API / Endpoints Used:**
  * Produkcja / Production: `https://secure.przelewy24.pl/api/v1/transaction/register`
  * Testy / Sandbox Testing: `https://sandbox.przelewy24.pl/api/v1/transaction/register`
* **Przesyłane dane / Data Transmitted:** ID sprzedawcy (Merchant ID), POS ID, identyfikator sesji transakcji (session ID), kwota darowizny, waluta (PLN), opis darowizny, kod języka oraz adres e-mail konta sprzedawcy.
* This service is provided by "PayPro SA (Przelewy24)": [terms of use](https://www.przelewy24.pl/regulamin), [privacy policy](https://www.przelewy24.pl/obowiazek-informacyjny-rodo-platnicy).

== Installation ==

1. Zainstaluj wtyczkę bezpośrednio z katalogu WordPress lub prześlij archiwum `.zip` w menu **Wtyczki > Dodaj nową > Wyślij wtyczkę na serwer** (`/wp-content/plugins/`).
2. Aktywuj wtyczkę w menu **Wtyczki** w panelu WordPress.
3. Przejdź do zakładki **P24 Darowizny** w bocznym menu administratora WordPress.
4. Wpisz swoje dane z panelu Przelewy24: **ID Sprzedawcy (Merchant ID)**, **Klucz do CRC**, **Klucz do raportów (API)** oraz **Adres e-mail płatności**.
5. Zaznacz opcję **Włącz widżet** i kliknij **Zapisz ustawienia**.
6. Wstaw shortcode `[flexext_lite]` na dowolnej stronie lub we wpisie, w którym ma wyświetlać się widżet darowizn.

== Frequently Asked Questions ==

= Czy potrzebuję konta sprzedawcy w Przelewy24 / Do I need a Przelewy24 merchant account? =
Tak. Aby przyjmować darowizny, potrzebujesz aktywnego konta w serwisie Przelewy24 (PayPro SA) lub bezpłatnego konta testowego Przelewy24 Sandbox do testów.

= Czy wtyczka pobiera prowizję od darowizn / Does the plugin charge any transaction fees? =
Nie. Wtyczka FlexExt pobiera 0% prowizji. Rozliczasz się wyłącznie bezpośrednio z operatorem Przelewy24 zgodnie ze swoją tabelą opłat.

= Czy darczyńcy mogą wpłacać przez BLIK / Can donors pay using BLIK? =
Tak! Bramka Przelewy24 natywnie obsługuje szybkie płatności BLIK, przelewy online z polskich banków oraz karty płatnicze.

= Gdzie znajdę Merchant ID, klucz CRC oraz klucz do raportów API? =
Zaloguj się do swojego panelu Przelewy24 i przejdź do zakładki **Moje konto > Dane konta** — tam skopiujesz ID Sprzedawcy (Merchant ID), Klucz do CRC oraz Klucz do raportów (API).

= Jak przetestować płatności przed uruchomieniem zbiórki? =
Włącz opcję **Tryb testowy (Sandbox)** w ustawieniach wtyczki i wprowadź dane ze swojego konta testowego Przelewy24 Sandbox.

= Czy widżet działa z edytorem Gutenberg i Elementor bez WooCommerce? =
Tak, widżet `[flexext_lite]` działa samodzielnie w edytorze blokowym Gutenberg, Edytorze Klasycznym, Elementorze oraz Divi i nie wymaga instalacji WooCommerce.

== Changelog ==

= 1.2.3 =
* Added WordPress Privacy Policy guide helper (`wp_add_privacy_policy_content`) and official `Plugin URI` header.
* Improved readme structure, editor compatibility documentation, tag alignment, and FAQ question formatting for directory search and AI assistant readiness.

= 1.2.2 =
* External services documentation links formatted per WordPress.org Plugin Directory guidelines.

= 1.2.1 =
* Added bilingual PL/EN readme documentation and unified text domain across all translation calls.
* Updated plugin display name and slug to "FlexExt Darowizny dla Przelewy24 Lite" (`flexext-darowizny-dla-przelewy24-lite`).
* Removed frontend attribution link per WordPress.org Plugin Directory Guideline 10.

= 1.2.0 =
* Full WordPress.org Plugin Check (PCP) audit compliance and local CSS/JS asset modularization.
* Enhanced digital accessibility with WCAG 2.1 AA contrast and keyboard focus states.

= 1.1.1 =
* Updated Polish translation strings.

= 1.0.0 =
* Initial public release.
