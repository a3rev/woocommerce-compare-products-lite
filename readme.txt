=== Compare Products for WooCommerce ===
Contributors: a3rev, nguyencongtuan
Tags: WooCommerce, WooCommerce Plugins, WooCommerce compare products, compare products plugin, compare products
Requires at least: 6.0
Tested up to: 7.2
Stable tag: 3.3.3
License: GPLv3
License URI: http://www.gnu.org/licenses/gpl-3.0.html

Add a World Class Compare Products Feature to your WooCommerce store today with the Compare Products for WooCommerce plugin.

== DESCRIPTION ==

The Compare Products extension for WooCommerce gives a product comparison feature that you'd only expect to find on the big corporate e-commerce sites.

Compare Products allows users to firstly add products to a compare widget basket, then at the click of a mouse the chosen products can be viewed in a state-of-the-art comparison table.

Chosen products are compared side-by-side, feature by feature, price-by-price. Discard products from the table at the click of a mouse as you hone in on the product that is the one for you. Save the comparison as a PDF or print it.

= KEY FEATURES =

* First launched in March 2012 and continually upgraded, tweaked and improved See [Changelog](https://wordpress.org/plugins/woocommerce-compare-products/changelog/)
* The compare products feature is proven to increase store sales
* Fully configurable - add any feature or specification you want to be compared for your products
* Add the compare feature on a product by product basis
* Full support for comparing product variations
* Option to show or don't show compare feature on product cards or product pages - very versatile
* Compare Widget - add items to the widget that works just like the WooCommerce Product Cart Widget
* Compare Widget and Compare Table pop-up fully synched. Remove an item from the compare table and it is auto removed from the widget 
* Compare table with horizontal scrolling comparison table allows many products to be compared at once.
* Save and Print options from the Compare table
* Full support for all modern browsers in desktop, laptop, tablet and mobile
* Works with any Theme that has the WooCommerce plugin installed and activated.
* Lightweight plugin - scripts only load on pages where the Compare feature is active


= PREMIUM VERSION =

If you require more features than the Free version has please checkout the Premium version

* [Premium Compare Products for WooCommerce](http://a3rev.com/shop/woocommerce-compare-products/)

= CONTRIBUTE =

When you download Compare Products for WooCommerce, you join our the a3rev Software community. Regardless of if you are a WordPress beginner or experienced developer if you are interested in contributing to the future development of this plugin head over to the Compare Products[GitHub Repository](https://github.com/a3rev/woocommerce-compare-products-lite) to find out how you can contribute.

Want to add a new language? You can contribute via [translate.wordpress.org](https://translate.wordpress.org/projects/wp-plugins/woocommerce-compare-products)


== Screenshots ==

1. screenshot-1.png

2. screenshot-2.png

3. screenshot-3.png

4. screenshot-4.png

== Installation ==

= Minimum Requirements =

* PHP version 7.4 or greater is recommended
* MySQL version 5.6 or greater is recommended

= Automatic installation =

Automatic installation is the easiest option as WordPress handles the file transfers itself and you don't even need to leave your web browser. To do an automatic install of WooCommerce Compare Products, log in to your WordPress admin panel, navigate to the Plugins menu and click Add New. Search Compare Products for WooCommerce and click install. Or download the plugin from wordpress.org and click the upload sub nav item and use the WordPress plugins uploader to upload the plugin from your computer and unpack it and install it for you.

= Manual installation =

The manual installation method involves downloading our plugin and uploading it to your web server via your favourite FTP application.

1. Download the plugin file to your computer and unzip it
2. Using an FTP program, or your hosting control panel, upload the unzipped plugin folder to your WordPress installations wp-content/plugins/ directory.
3. Activate the plugin from the Plugins menu within the WordPress admin.


== Usage ==

1. On your WordPress admin dashboard find the WC Compare menu item.

2. Go to the Settings & Style sub menu and set up how the Compare feature shows on your Product Pages.

3. Go to the Category and Features tab and Assign the Features to a Compare category.

4. Go to each Product and activate the Compare feature and set it.

5. Edit or deactivate the Compare feature for any products edit page.

6. Celebrate the extra sales Compare Products brings you !

== Frequently Asked Questions ==

= When can I use this plugin? =

You can use this plugin when you have installed the WooCommerce plugin.


== Changelog ==

= 3.3.3 - 2026/12/22 =
* This maintenance release has security hardening improvements plus compatibility with WordPress 7.2 and WooCommerce 11.4
* Security - Tightened permission checks on product comparison and product edit requests
* Security - Tightened input checks on compare categories and compare features
* Security - Improved output escaping of compare feature values, product names and the Compare button block
* Tweak - Embedded frames (iframe) are no longer shown in compare feature values
* Fix - A checkbox or multi select feature with no value saved no longer stops the product page from loading
* Fix - The page links under a feature search now keep the search word
* Tweak - Tested for compatibility with WordPress 7.2
* Tweak - Tested for compatibility with WooCommerce 11.4

= 3.3.2 - 2026/12/10 =
* Fix - WordPress 7.2: the a3 menu icon in the admin sidebar now lines up with its label instead of sitting too high
* Tweak - The admin menu stylesheet now loads with the plugin version, so browsers fetch the updated file after each update
* Tweak - Tested for compatibility with WordPress 7.2
* Tweak - Tested for compatibility with WooCommerce 11.3

= 3.3.1 - 2026/07/04 =
* This maintenance release has security hardening improvements
* Security - Added capability checks to admin AJAX and CSRF protection to admin form actions
* Security - Improved database query preparation and output escaping throughout the admin interface
* Security - Removed insecure TLS handling on outbound API requests
* Tweak - Removed dead code

= 3.3.0 - 2026/04/09 =
* This maintenance release has bug fixes and compatibility with WordPress 7.0, WooCommerce 10.6
* Tweak - Tested for compatibility with WordPress 7.0
* Tweak - Tested for compatibility with WooCommerce 10.6
* Tweak - Update Blocks for compatibility with WordPress 7.0 Block Editor
* Tweak - Improved plugin initialization sequence for better reliability
* Tweak - Update meta box for compatibility with WordPress 7.0 Block Editor
* Fix - Resolved PHP warnings on image size registration when settings are not yet saved
* Fix - Resolved admin interface loading issue on taxonomy edit pages
* Framework - Updated LESS compiler for compatibility with PHP 8.2 onwards

= 3.2.4 - 2025/06/21 =
* This maintenance release has 1 bug fix
* Fix - Correct product variable is WC_Product class object type

= 3.2.3 - 2025/06/14 =
* This maintenance release has 2 bug fixes and compatibility with WordPress 6.8.1 and WooCommerce 9.9.3 
* Tweak - Tested for compatibility with WordPress 6.8.1
* Tweak - Tested for compatibility with WooCommerce 9.9.3
* Fix - Validate product variable is instance of WC_Product classic
* Fix - Validate array data of sidebar_options variable

= 3.2.2 - 2024/12/31 =
* This release has Security Patch plus compatibility with WordPress 6.7 and WooCommerce 9.5. Please upgrade now to secure your install. 
* Security - Replace json_encode/json_decode with serialized/unserialized
* Security - sanitization/escaping all input data and output data
* Tweak - Tested for compatibility with WordPress 6.7
* Tweak - Tested for compatibility with WooCommerce 9.5

= 3.2.1 - 2024/07/13 =
* This release has various tweaks for compatibility with WordPress 6.6 and WooCommerce 8.9.3. Also a couple of bug fixes.
* Tweak - Tested for compatibility with WordPress 6.6
* Tweak - Tested for compatibility with WooCommerce 8.9.3
* Tweak - Validate and correct block.json based schema from WordPress Block
* Fix - Validate post variable
* Fix - Correct postId variable

= Earlier versions =

The full changelog, back to 1.0.0, is in [changelog.txt](https://plugins.svn.wordpress.org/woocommerce-compare-products/trunk/changelog.txt).

== Upgrade Notice ==

= 3.3.0 =
This maintenance release has bug fixes and compatibility with WordPress 7.0, WooCommerce 10.6

= 3.2.4 =
This maintenance release has 1 bug fix

= 3.2.3 =
This maintenance release has 2 bug fixes and compatibility with WordPress 6.8.1 and WooCommerce 9.9.3

= 3.2.2 =
This release has Security Patch plus compatibility with WordPress 6.7 and WooCommerce 9.5. Please upgrade now to secure your install. 

= 3.2.1 =
This release has various tweaks for compatibility with WordPress 6.6 and WooCommerce 8.9.3. Also a couple of bug fixes.

= 3.2.0 =
This feature release adds a Compare Block for full compatibility with Block Themes FSE and WooCommerce 8.4.0

= 3.1.4 =
This mainetnace release has a bug fix for the Compare Feature tab on Product Page Block Template

= 3.1.3 =
This maintenance release has plugin framework updates for compatibility with PHP 8.1 onwards, plus backward compatibility to WooCommerce 6.0.

= 3.1.2 =
This maintenance release has a Code Tweak for compatibility with WordPress 6.4 and WooCommerce 8.2

= 3.1.1 =
This maintenance release has a fatal error fix that came in with the 3.1 release

= 3.1.0 =
This feature release adds a "Product Compare" Button Block for use with Gutenberg templates. Also compatibility with WooCommerce 8.0.3 and WordPress 6.3

= 3.0.2 =
This maintenance release has a bug fix for compatibility with WooCommerce 7.9 and WordPress 6.2.2 or higher.

= 3.0.1 =
This maintenance release has a bug fix for compatibility with WooCommerce 7.9.0

= 3.0.0 =
This release has compatibility with WordPress 6.2.0, WooCommerce 7.6.0 plus declared compatibility with WooCommerce HPOS.

= 2.9.0 =
This feature release removes the fontawesome lib and replaces icons with SVGs plus adds Default Topography option to font controls and has compatibility with WooCommerce 7.2

= 2.8.3 =
This maintenance release has a security vulnerability patch, plus compatibility with WordPress major version 6.1.0 and WooCommerce version 7.0

= 2.8.2 =
This release fixes a bug with the just released version 2.8.1

= 2.8.1 =
This maintenance release is for compatibility with WordPress major version 6.0 and WooCommerce version 6.5.1. It and includes various code tweaks and tweaks to harden security.

= 2.8.0 =
This release has a new Google Fonts API Validation feature plus compatibility with WordPress 5.9 and WooCommerce 6.1.1

= 2.7.10 =
This maintenance release has check for compatibility with PHP version 8.x and WooCommerce 5.9

= 2.7.9 =
This maintenance release has code tweaks for compatibility with WordPress Major version 5.8, WooCommerce version 5.5.1 and some Security Hardening.

= 2.7.8 =
This maintenance release updates 23 deprecated jQuery functions for compatibility with the latest version of jQuery in WordPress 5.7

= 2.7.7 =
This maintenance release has tweaks for WordPress 5.7 and WooCommerce 5.1 plus it adds a classname to compare product image classname for excluding images from lazy load if there is a conflict with image load.

= 2.7.6 =
This maintenance release is for compatibility with WooCommerce major version 4.9.0

= 2.7.5 =
This is an important maintenance release that updates our scripts for compatibility with the latest version of jQuery released in WordPress 5.6

= 2.7.4 =
* This maintenance release is for compatibility with WooCommerce 4.8.0

= 2.7.3 =
This maintenance release has tweaks and a fix for compatibility with WordPress major version 5.6, WooCommerce 4.7.1 and PHP 7.4.8

= 2.7.2 =
This maintenance release is for compatibility with WordPress major version 5.5 and WooCommerce 4.3.1.

= 2.7.1 =
This maintenance release is for compatibility with WordPress 5.4, WooCommerce 4.0.1, Travis CI build unit test for compliance with WordPress PHP coding standards and PHP tweaks for compatibility with PHP v 7.0 to 7.4

= 2.7.0 =
This feature release has a lot including compatibility with WooCommerce 3.8.0, WordPress 5.3 PHP upgrade to Composer PHP Dependency Manger, a full security review and update and a new compare table shortcode feature.

= 2.6.8 =
This is a maintenance upgrade to fix a potentially fatal error conflict with sites running PHP 7.3 plus compatibility with WordPress v 5.2.2 and WooCommerce 3.6.4

= 2.6.7 =
This maintenance update has tweaks for compatibility with WordPress 5.2.0 and WooCommerce 3.6.0 major new versions whilst maintaining backward compatibility

= 2.6.6 =
This maintenance update is for compatibility with WordPress 5.0.2, WooCommerce 3.5.3 and PHP 7.3. It also includes performance updates to the plugin framework.

= 2.6.5 =
This maintenance update comprises code tweaks and 2 bug fixes for compatibility with WooCommerce 3.4.4, WordPress 4.9.8 and WooCommerce Quotes and Orders 3.x

= 2.6.4 =
This maintenance update fixes a bug with image display in compare pop up plus compatibility with WooCommerce v 3.4.4 and WordPress v 4.9.7

= 2.6.3 =
Maintenance Update. Compatibility with WooCommerce 3.4.0, WordPress 4.9.6 and the new GDPR compliance requirements for users in the EU

= 2.6.2 =
Maintenance Update. This version updates the Plugin Framework to v 2.0.2, adds full compatibility with a3rev Dashboard, WordPress v 4.9.4 and WooCommerce v 3.3.1

= 2.6.1 =
Maintenance Upgrade. Tweaks for compatibility with WooCommerce 3.2.0 and WordPress 4.8.2

= 2.6.0 =
Feature Update. 2 code tweaks for compatibility with WordPress major version 4.8.0 and WooCommerce version 3.0.7 plus launch of public Github repo for source code

= 2.5.4 =
Major Maintenance Update. 6 major code tweaks and 2 bug fixes for compatibility with WooCommerce 3.0.4 and backwards to v2.6.0 and WordPress 4.7.4

= 2.5.3 =
Maintenance Update. 2 code tweaks, 4 plugin framework developer tweaks and 2 bug fixes for full compatibility with WooCommerce version 2.6.8

= 2.5.2 =
Maintenance Update. 1 Tweak and 1 bug fix for full compatibility with WooCommerce version 2.6.6

= 2.5.1 =
Maintenance Update. 1 tweak for text domain for translations plus 1 bug fix and full compatibility with WordPress v 4.6.1 and WooCommerce v 2.6.4

= 2.5.0 =
Major Feature Upgrade. A complete rebuild of the plugins Settings & Style admin interface to bring the Free version into line with the premium version. 9 new features and 6 Tweaks

= 2.4.2 =
Maintenance Update. 1 Bug Fix and 1 Tweak for full compatibility with WooCommerce version 2.6.1 and WordPress version 4.5.3

= 2.4.1 =
Maintenance Upgrade. 1 Tweak and 2 bug fixes for full compatibility with WooCommerce v 2.5.5 and WordPress v 4.5.2

= 2.4.0 =
Feature Upgrade. 3 new features, 6 Tweaks and 2 bug fixes for full compatibility with upcoming WordPress major version 4.5.0 and WooCoomerce 2.5.5

= 2.3.1 =
Maintenance Update. 1 bug fix for sites that have large nested WooCommerce Product Categories

= 2.3.0 =
Feature Upgrade. 1 new feature plus 6 code tweaks and 1 bug fix for compatibility with WordPress major version 4.4 and WooCommerce Version 2.4.12

= 2.2.11 =
Maintenance Upgrade. 3 bug fixes for full compatibility with WooCommerce version 2.4 attributes and variations tags and WPML version 3.2.7 (Pro Version)

= 2.2.10 =
Maintenance Upgrade. Tweaked for full compatibility with WooCommerce 2.4.6

= 2.2.9 =
Major Maintenance Upgrade. 5 Code Tweaks plus 4 bug fixes for full compatibility with WordPress v 4.3.0 and WooCommerce v 2.4.4

= 2.2.8 =
Maintenance Upgrade. One custom permalinks tweak plus and full compatibility with WooCommerce 2.3.10 and WordPress 4.2.2

= 2.2.7 =
Important Maintenance Upgrade. 2 x major a3rev Plugin Framework Security Hardening Tweaks plus 1 https bug fix and full compatibility with WooCommerce 2.3.10 and WordPress 4.2.2

= 2.2.6 =
Maintenance Update. 1 Bug fix for full compatibility with PHP caching plugins and full compatibility with WordPress version 4.2.1

= 2.2.5 =
Important Security Patch! - please run this update now. Fixes XSS vulnerability declared and patched in WordPress Security update v 4.1.2

= 2.2.4 =
Maintenance upgrade. Code tweaks for full compatibility with WordPress 4.2.0 and WooCommerce 2.3.8

= 2.2.3 =
Upgrade now for full compatibility with WooCommerce Version 2.3.7 and WordPress version 4.1.1

= 2.2.2 =
Upgrade now for full compatibility with WooCommerce major version release 2.3.0 with backward compatibility to WooCommerce v 2.2.0

= 2.2.1 =
Important Upgrade. Please upgrade now for full compatibility with WooCommerce 2.2.10 and WordPress 4.1 including an important plugin database upgrade.

= 2.2.0 =
Major Version upgrade! Full front end conversion to Sass #dynamic {stylesheets}. Admin panel full conversion from CSS to Sass.

= 2.1.9.6 =
Upgrade now for full compatibility with WordPress v4.0 and WooCommerce v2.2.2

= 2.1.9.5 =
Upgrade now for full compatibility with soon to be released WooCommerce Version 2.2 backwards to version 2.1

= 2.1.9.4 =
Update your plugin now with tweaks for full compatibility with WooCommerce Version 2.1.12

= 2.1.9.3 =
Upgrade now for 10 code Tweaks and 100% Compatility with WooCommerce version 2.1.11 and WordPress version 3.9.1

= 2.1.9.2 =
Upgrade now for Tweaks that prevent caching plugins caching Compare Widget and Comparison table content. Also 100% Compatility with WC v2.1.8 and WP 3.9

= 2.1.9.1 =
Upgrade now for undefined index bug fix that surfaced in version 2.1.9

= 2.1.9 =
Update now for full compatibility with soon to be released WooCommerce version 2.1 - backward compatible to version 2.0

= 2.1.8 =
Major Upgrade. Plugin converted to the a3rev plugin framework. 100% WP 3.8.0 and Woo 2.0.20 compatible. 14 x new * Features, 7 x * Tweaks.

= 2.1.7 =
Upgrade now for full compatibility with WP 3.7.1 and WooCommerce 2.0.19 plus 2 bug fixes.

= 2.1.6 =
Upgrade your plugin now for full compatibility with WordPress 3.6.0

= 2.1.4 =
Install this upgrade to fix colour picker bug in your plugin

= 2.1.3 =
Upgrade now to fix a backward compatibility issue with External / Affiliate Links.

= 2.1.2 =
This update includes 1 new activation feature and 2 fixes.
