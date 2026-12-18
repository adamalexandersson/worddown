=== Worddown ===
Contributors: adamalexandersson
Tags: markdown, export, ai, chatbot, content
Requires at least: 5.0
Tested up to: 7.2
Stable tag: 1.2.6
Requires PHP: 8.1
License: GPL v3 or later
License URI: https://www.gnu.org/licenses/gpl-3.0.html

Export WordPress pages and posts to markdown files for AI chatbots with support for custom page builders and multilingual content.

== Description ==

Worddown is a powerful WordPress plugin that enables you to export your pages and posts to markdown files, making them perfect for integration with AI chatbots and other markdown-based systems.

= Key Features =

* Export pages and posts to markdown files
* Support for custom page builders (ACF Flexible Content, Elementor, Divi classic shortcodes, etc.)
* REST API endpoints for programmatic access
* WP-CLI commands for automation
* Multilingual support
* Background export mode for large sites
* Customizable HTML content filters

= Adapters =

When a supported page builder is installed, enable it under Settings → Adapters:

* **Divi** — Classic Builder shortcode layouts (`[et_pb_*]`, Divi 4 / unmigrated pages). Boots Divi modules during export so shortcodes render to HTML before Markdown conversion. Native Divi 5 block layouts (`<!-- wp:divi/... -->`) use the standard WordPress content pipeline and do not need this adapter.
* **Modularity** — Injects Modularity modules around main content when available.

= Export Methods =

1. WordPress Admin Dashboard
2. WP-CLI Commands
3. REST API Endpoints

= WP-CLI Support =

Export your content directly from the command line:

`wp worddown export`

For large sites, use background mode:

`wp worddown export --background`

= REST API =

Access export functionality programmatically through REST API endpoints:

* GET /wp-json/worddown/v1/files - List all exported markdown files
* GET /wp-json/worddown/v1/files/{post_id} - Get specific file content
* POST /wp-json/worddown/v1/export - Trigger export

= Custom HTML Content Filters =

Customize your markdown output using WordPress filters:

`add_filter('worddown_custom_html_content', function($content, $post_id, $post_type) {
    if ($post_type === 'page') {
        $content .= '<div>My custom HTML for page ' . $post_id . '</div>';
    }
    return $content;
}, 10, 3);`

= Custom Metadata Filter =

Add or override YAML front matter keys after Worddown assembles core metadata (respecting your Metadata to include settings):

`add_filter('worddown_custom_metadata', function($meta, $post_id, $context) {
    $meta['reading_time'] = get_post_meta($post_id, 'reading_time', true);
    return $meta;
}, 10, 3);`

Parameters:

* `$meta` — Front matter array after admin toggles (add keys or overwrite existing ones)
* `$post_id` — Post ID being exported
* `$context` — `Worddown\Export\PostContext` with preloaded post data (read-only)

= Available Translations =

* English
* Swedish (sv_SE)

== Installation ==

1. Upload the plugin files to the `/wp-content/plugins/worddown` directory, or install the plugin through the WordPress plugins screen directly.
2. Activate the plugin through the 'Plugins' screen in WordPress
3. Configure the plugin settings through the 'Worddown' menu item in the WordPress admin panel

== Frequently Asked Questions ==

= Can I use this with my custom page builder? =

Yes! Worddown provides filters that allow you to inject custom HTML content from any page builder before the markdown conversion process.

= Does it support multisite? =

Yes, Worddown works with WordPress multisite installations. You can use the --url parameter with WP-CLI commands to target specific subsites.

= How do I handle large exports? =

For large sites, we recommend using either the background mode via WP-CLI (`wp worddown export --background`) or the REST API with the background parameter enabled.

= How do I update translations or fix missing strings? =

Translations for plugins hosted on WordPress.org are delivered as **language packs** (files under `wp-content/languages/plugins/`). WordPress checks for newer packs when you check for updates.

* **Dashboard:** Go to *Dashboard → Updates* and use **Update translations** (when WordPress offers it), or update plugins/themes and let WordPress refresh translations in the same flow.
* **WP-CLI:** Run `wp language plugin update worddown` (or `wp language core update` to refresh all language data).
* **Automatic updates:** By default, WordPress can install translation updates in the background (`WP_AUTO_UPDATE_TRANSLATION` is true unless your host disables it).

New or changed strings appear in language packs after translators update them on [translate.wordpress.org](https://translate.wordpress.org/). You cannot force that from inside the plugin; releasing a new plugin version makes new strings available for translators, and updated `.mo` files reach sites through the normal translation update process.

If you use **Loco Translate** or placed a **custom** `worddown-*.mo` in `wp-content/languages/plugins/`, that file overrides the pack until you **re-sync** in Loco or **delete** the override so WordPress can download the current pack again.

== Changelog ==

= 1.2.6 =
* Declare WordPress 7.2 support
* Update npm and Composer dependencies
* Use the Worddown icon in the admin header and menu

= 1.2.5 =
* Keep admin styles working when another stylesheet declares CSS cascade layers first
* Update npm and Composer dependencies

= 1.2.4
* Declaring support for upcoming Wordpress 7.1

= 1.2.3
* Add Divi adapter for classic Builder shortcode layouts ([et_pb_*]); skips Divi 5 block content
* Sanitize Divi shortcode artifacts from auto-generated YAML excerpts via the adapter

= 1.2.2
* Extract export metadata into MetaBuilder with PostContext and add worddown_custom_metadata filter for extending YAML front matter

= 1.2.1
* Fix export crash when HTML preprocessing fails on malformed or invalid content

= 1.2.0
* MCP support via Wordpress Abilities API
* Fix admin menu SVG icon for WordPress 7

= 1.1.4
* Added configurable meta data and optional author metadata: Allow per-field toggles for standard YAML keys and an optional nested author block (username, display name, email, roles). Add field_group support in settings UI; merge defaults for REST; keep schema in sync with setConfig.

= 1.1.3
* Add before/after export hooks to adapter. The Modularity adapter now uses these hooks for pre/post processing, reducing coupling and keeping the core exporter generic.

= 1.1.2
* Fixes and improvements
* Added testet up to Wordpress 6.9

= 1.1.1
* Fixes and improvements

= 1.1.0
* Implement atomic export using pending directory
* General improvements

= 1.0.0 =
* Initial release

== Development ==

For development instructions and advanced usage, please visit the [plugin repository](https://github.com/adamalexandersson/worddown).

= Build Process =

The plugin uses Vite for asset compilation. Development requirements:

* Node.js 16.0 or higher
* npm 8.0 or higher
