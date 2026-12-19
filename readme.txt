=== Bundaro - Product Bundles for WooCommerce ===
Contributors: motylanogha
Tags: bundles, bundle, product bundles, woocommerce product bundle, frequently bought together
Requires at least: 6.5
Tested up to: 7.2
Requires PHP: 8.1
Stable tag: 1.1.14
Requires Plugins: woocommerce
License: GPLv2 or later
License URI: https://www.gnu.org/licenses/gpl-2.0.html

Sell product bundles and frequently bought together offers with an optional WooCommerce bundle discount.

== Description ==

Bundaro adds a "frequently bought together" product bundle box to your WooCommerce product pages. Link any number of products to a product, set an optional bundle discount, and let customers add the whole product set to the cart in one click.

* A bundle box under the product summary that lists the bundled products.
* "Add bundle to cart" adds the main product plus every linked item the box lists, all at once or not at all. Products that are out of stock or cannot be bought on their own are left out of the box.
* Optional bundle discount, applied either as a single cart fee or as a per-item price adjustment.
* An optional savings line that shows the bundle total and the amount saved.
* A `[bundaro]` (or `[bundle]`) shortcode to place the bundle box anywhere, use `[bundaro id="123"]` to target a specific product.
* Editable box title, button label and discount-line label, all translatable.
* Bundle definitions are stored as product meta, no custom database tables.
* Clean uninstall: removes its options and bundle definitions when deleted.
* One small stylesheet, no JavaScript on the storefront and no jQuery. Images reserve their space so the box does not shift the layout as it loads, and it follows the visitor's dark-mode preference.
* A "?" help bubble on every setting, reachable by keyboard, plus the box hides itself when a product has no bundle left to show.

Configure global behaviour under WooCommerce > Bundle. Link products and set the discount per product in the product editor's "Bundle" tab. Turn off "Show on product page" to render the box only where you drop the `[bundle]` shortcode.

The plugin is developed in the open. Code, bug reports and patches live at [github.com/wppoland/bundaro](https://github.com/wppoland/bundaro).

Reporting a security issue: email security@wppoland.com, and under our [coordinated disclosure policy](https://plogins.com/security/) we acknowledge reports within 72 hours, assess within 5 working days, and aim to patch or withdraw a confirmed critical issue within 7 days. Security updates are provided for 5 years from the release of each major version.

== Bundaro Pro ==

Bundaro Pro is a separate paid plugin that extends Bundaro.

Included in Bundaro:

* Bundle definition
* Bundle discount
* One-click add
* Item list
* Discount mode

Bundaro Pro adds:

* Product-search picker
* Fixed bundle price
* Order-history suggestions
* Tiered quantity pricing
* Mix-and-match
* Bundaro analytics
* Scheduled deals

The free edition is not a trial and its features stay available without a time limit.

* **Bundaro Pro** - [plogins.com/bundaro-pro/](https://plogins.com/bundaro-pro/)
* **Compare editions and pricing** - [plogins.com/bundaro-pro/pricing/](https://plogins.com/bundaro-pro/pricing/)
* **PRO documentation** - [plogins.com/bundaro-pro/docs/](https://plogins.com/bundaro-pro/docs/)

== Installation ==

1. Upload the plugin to `/wp-content/plugins/bundaro`, or install via Plugins > Add New.
2. Activate it. WooCommerce must be active.
3. Edit a product, open the "Bundle" tab, enter the bundled product IDs and an optional discount, then save.
4. Adjust global options under WooCommerce > Bundle.

== Frequently Asked Questions ==

= Documentation and links =

* **Documentation**: [plogins.com/bundaro/docs/](https://plogins.com/bundaro/docs/)
* **Plugin page**: [plogins.com/bundaro/](https://plogins.com/bundaro/)
* **Source code**: [github.com/wppoland/bundaro](https://github.com/wppoland/bundaro)
* **Bug reports and feature requests**: [github.com/wppoland/bundaro/issues](https://github.com/wppoland/bundaro/issues)
* **Bundaro Pro**: [plogins.com/bundaro-pro/](https://plogins.com/bundaro-pro/)


= Does it require WooCommerce? =

Yes. WooCommerce must be installed and active.

= How is the discount applied? =

Choose between a single negative cart fee (one line in the cart) or a per-item price adjustment on each bundled product. Set this under WooCommerce > Bundle. The discount covers complete bundles only: remove a bundled product from the cart and the discount goes, raise one quantity and only the complete sets stay discounted.

= Can a bundle include a discount? =

Yes. Set an optional percentage discount per product bundle. Bundle can show the bundle total and savings line before add to cart.

= Does the bundle add all products to the cart? =

Yes. The "Add bundle to cart" button adds the main product and linked products together.

= Does it create custom database tables? =

No. Bundle definitions are stored as product meta.

= Can I place the bundle box somewhere other than under the product summary? =

Yes. Use the `[bundle]` shortcode anywhere the current product is known, or `[bundle id="123"]` to render a specific product's bundle. Turn off "Show on product page" under WooCommerce > Bundle to use the shortcode only.

= Does Bundaro use JavaScript on the storefront? =

No. The free bundle box is server-rendered with one small stylesheet and no storefront JavaScript.


= Does this plugin work on WordPress Multisite? =

Yes. This plugin is compatible with WordPress Multisite. Network activate it or activate it on individual sites; each site keeps its own settings and data.

== Screenshots ==

1. The "Frequently bought together" box on a product page, with the bundle discount and the amount saved.
2. Settings under WooCommerce > Bundle: display, discount mode and labels.
3. The same bundle box on a phone.
== External Services ==

Bundle does not connect to any external services. It makes no remote API calls and sends no data off your site. Its only stylesheet and admin script are served from your own WordPress install (`assets/css/bundle.css`, `assets/css/admin.css` and `assets/js/admin.js`), with no third-party fonts, CDNs or analytics. All data stays in your database: global options in `bundle_settings` and `bundle_db_version`, and each product's bundle in the `_bundle_definition` post meta. The plugin sends no email.

== Translations ==

Bundaro is fully translatable and ships the `bundaro.pot` template. Translations are delivered by WordPress.org language packs from translate.wordpress.org, which is where Polish, German and Spanish are being contributed; the package itself carries no compiled translation files.

== Privacy ==

Bundaro stores its settings and each product's bundle definition in your WordPress database; it stores no personal data, sets no cookies and sends nothing off-site. Full details: [plogins.com/bundaro/privacy/](https://plogins.com/bundaro/privacy/)

== Changelog ==

= 1.1.14 =
* Fixed: deleting the plugin left the short-lived "skipped products" notice data in the database. It is removed now.

= 1.1.13 =
* Removed an unused field from the PRO notice config that still carried old release wording.

= 1.1.12 =
* PRO notice on the settings screen: plainer wording and plain quotes in the feature cards.

= 1.1.11 =
* Readme: tags updated.

= 1.1.10 =
* Readme links the Pro edition page.
* Tested with WordPress 7.2.

= 1.1.9 =
* Changed: uninstall no longer loads a core admin file itself; WordPress has already loaded it on that path.
* Changed: the "WooCommerce required" notice shows only to users who can activate plugins.

= 1.1.8 =
* Fixed: deleting the plugin keeps the bundle definitions on products while an add-on that builds bundles there is still installed; whichever is deleted last removes them.

= 1.1.7 =
* Fixed: the site could fatal ("Unknown named parameter") when another Plogins plugin with an older copy of the shared library was active. The plugin's bundled copy now lives under its own namespace.

= 1.1.6 =
* Links point at the new plogins.com address and the renamed GitHub repository.

= 1.1.5 =
* Fixed: the bundle discount stayed in the cart after the bundle was broken up. Removing the other products, or raising the quantity of one, still took the discount off every unit. The discount now covers only complete bundles in the cart, in both the cart fee and the per-item mode.
* Fixed: "Add bundle to cart" on an out-of-stock or unpurchasable product added the other products with the discount and left that product out. The box no longer shows on such a product, and the button adds the whole bundle or nothing.
* Fixed: the box listed linked products that cannot go in the cart (external, grouped or out of stock) and counted them in the bundle total and the savings it promised. They are left out of the box, the total and the savings now. The product editor keeps only simple products and variations with every option chosen, and names the IDs it dropped.
* Fixed: an expired add-bundle link, for example on a page served from a cache, did nothing at all. The shopper now sees a notice asking them to try again.
* Fixed: deleting the plugin on a multisite network cleaned only one site. Uninstall now removes the settings and the bundle definitions on every site.

= 1.1.4 =
* Security (low): the [bundle id="N"] shortcode showed the name, price and linked items of any product, including drafts, private and password protected ones. A contributor or author could put the shortcode in a post and expose a product that was not yet public. The box now renders only a product the visitor may see, and lists only linked items they may see.

= 1.1.3 =
* In per-item discount mode the bundle price is set on each cart line when it is added and when the cart is restored from the session. It used to be set only during a totals recalculation, so the mini cart and the cart fragments showed the base price, and a companion added after the first recalculation was never discounted.
* New filter bundle/per_item_discount_percent for the per-item discount of one line.

= 1.1.2 =
* The upgrade notice's "Coming soon" and "Get notified" labels are English source strings for every language; Polish sites used to get their own Polish source text, which translators in other languages then saw untranslated.

= 1.1.1 =
* The sidebar upgrade promo now follows the same dismissal as the banner. Dismissing the banner used to leave a full-height advert on the settings screen for good, which is not what the WordPress.org guideline on upgrade prompts means by used with moderation.

= 1.1.0 =
* Renamed to Bundaro. The WordPress.org review team asks a plugin name to lead with a distinctive, coined identifier rather than a generic descriptive word. Bundaro is Esperanto for a bundle. The text domain follows the name; the stored data, the settings and every hook are unchanged.

= 1.0.11 =
* Fixed: the PRO upgrade promo kept selling to people who had already bought the paid edition. Only the banner could be dismissed, so the sidebar promo and the locked feature cards followed a paying customer around for good. The promo now checks whether the paid edition is active and steps aside when it is.
* Fixed: arrow glyphs in the admin menu paths, and in the strings handed to translators. An arrow inside a translatable string makes the glyph every translator's problem and changes the layout in any locale that drops it.

= 1.0.10 =
* Fixed: deleting the plugin left the per-user "dismiss" flag from the PRO notice in the database. Uninstall now removes it for every user, not just the one who dismissed it.

= 1.0.9 =
* Fixed the bundle box wording never being translated. The box title, the add-to-cart button label, the cart discount line label and the "could not be added" notice were plain English text in a config file, so they were missing from the translation template and every shop showed them in English no matter which language pack was installed. They are now translatable, so they follow the site language as soon as a translation exists. Translations arrive as WordPress.org language packs rather than in this download, so until a pack is published the wording stays English. If you had saved the settings screen at least once, the English wording had also been written into your database: that copy is cleared automatically on update, but only when it is still word for word the packaged English, so your own wording (including your own translation of it) is left alone.

= 1.0.8 =
* Renamed to Plogins Bundle - Product Bundles for WooCommerce so the name leads with the brand rather than a generic word, which is what the WordPress.org plugin review team asks for. The plugin slug is unchanged.

= 1.0.7 =
* Tested against WordPress 7.1. Verified by activating this build on a clean 7.1 install with WooCommerce 11.1, not by editing the header.

= 1.0.6 =
* Fixed the PRO promo on the settings screen quoting a price in PLN. PRO is priced and charged in EUR, so an admin on a Polish site was shown a zloty amount and then billed in euro, and the zloty figure was a fixed conversion that drifted from the real charge as the rate moved. The promo now shows the euro price that is actually taken.

= 1.0.5 =
* Clearing the box title, the button label or the discount line label now really restores the packaged default, instead of quietly bringing your previous wording back.
* Bundles are offered on simple products only. A variable product cannot reach the cart until the shopper picks its options, so the "Bundle" tab no longer shows on variable products and the box no longer renders on them.
* Putting a variable product ID in the bundled list is refused when you save, with a notice naming the dropped IDs, instead of leaving shoppers with a cart missing those products.

= 1.0.3 =
* Translations: completed Polish, German and Spanish for the PRO upgrade panel.

= 1.0.2 =
* Added bundled Polish, German and Spanish translations for the plugin interface.

= 1.0.1 =
* First stable release.

= 0.2.1 =
* Renamed to Plogins Bundle for WooCommerce for a more distinctive plugin name.

= 0.2.0 =
* Settings page laid out as cards, with a "?" help bubble explaining each option.
* Storefront box restyled: fluid sizing, dark-mode support, reserved image space so it does not shift the layout, and a savings line that spells out the amount saved.
* Accessibility: keyboard-operable help bubbles, visible focus styles and reduced-motion support.
* Deleted or missing bundled products are skipped, and the box hides itself when nothing is left to bundle.
* New: `[bundle]` shortcode to render the bundle box anywhere, with an optional `id` attribute to target a specific product.
* New: "Show savings" option that displays the bundle total and the amount saved on the box.
* New: the admin-saved box title, button label and discount-line label are now used by the bundle box (previously the box ignored them).
* New: clean uninstall removes the plugin's options and all stored bundle definitions.
* I18n: regenerated the translation template with the new strings.

= 0.1.0 =
* Initial release.

== Upgrade Notice ==

= 1.1.5 =
The bundle discount now applies to complete bundles only, and the box offers only products that can be bought.

= 1.1.4 =
Security release. Not exposed to visitors: only a user who can write posts could show the name and price of an unpublished or password-protected product through the bundle shortcode. Update, nothing else to do.
