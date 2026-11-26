=== Binge Reading Archive Page ===
Contributors: Eric1985
Tags: archive, posts listing, binge reading, all themes
Donate link: http://narrowbridgemedia.com/
Requires at least: 6.4
Requires PHP: 8.0
Tested up to: 7.2
Stable tag: 0.71
License: GPLv2 or later
License URI: http://www.gnu.org/licenses/gpl-2.0.html

A plugin to create an "all posts since this site started by month" listing. Works on all themes with a shortcode.

== Description ==
This plugin displays all posts by month in a chronological format for easy binge reading. You can simply add the shortcode `[binge_archive]` anywhere on your site to create a month-by-month archive of every post. It's a great way for new readers to dive into your entire blog history!

Requires WordPress 6.4+ and PHP 8.0+ (WordPress 6.5+ and PHP 8.2+ recommended). Tested up to WordPress 7.2 and PHP 8.5.

For more details, visit the official plugin page here:
[https://ericrosenberg.com/binge-reading-archive-page-template-for-wordpress/](https://ericrosenberg.com/binge-reading-archive-page-template-for-wordpress/)

== Installation ==
From the WordPress Plugin Repository:
1. Search for "Binge Reading Archive Page"
2. Click "Install," then "Activate"

Manually Using The WordPress Dashboard:
1. Download `all-posts-archive-page.zip` to your computer
2. Navigate to the 'Add New' Plugin screen in WordPress
3. Choose the upload option, and select `all-posts-archive-page.zip`
4. Activate the plugin on the WordPress "Plugins" screen

Using FTP:
1. Download `all-posts-archive-page.zip` to your computer
2. Extract `all-posts-archive-page.zip` to your computer
3. Upload the `all-posts-archive-page` directory to your `wp-content/plugins` directory
4. Activate the plugin on the WordPress "Plugins" screen

== Frequently Asked Questions ==
= How do I display the archive? =
Just insert `[binge_archive]` into any page or post using the block editor or classic editor. That’s it! The plugin automatically creates a listing of all posts by month.

= Does the plugin add any settings to the dashboard now? =
Yes, there is a settings page under "Settings" → "Binge Reading Archive" where you can:
- Choose the post type (posts, pages, or a custom type) and sort order (newest or oldest first)
- Toggle year headings on/off and choose the heading size (H1–H6)
- Toggle month headings on/off and choose the heading size (H1–H6)
- Pick how months and years are formatted (e.g., `Jan 2023` or `01 23`)
- Choose whether each month heading includes the year (e.g., `January 2026` or just `January`)
- Add post counts and a jump-to-year navigation list
- Set a custom post date format and a date/title separator
- Filter standard posts by category
- Decide whether to remove the plugin’s database table when uninstalling

== Screenshots ==
1. Front-end archive output, grouped by month and year and styled by your theme.
2. The settings page under Settings → Binge Reading Archive.

== Upgrade Notice ==
= 0.71 =
Confirms compatibility with WordPress 7.2.

= 0.70 =
Fixes settings saving on some hosts and the uninstall option, which now keeps your settings unless you tick the removal box.

= 0.69 =
Adds a Details link on the Plugins screen and a short list of the author's other plugins on the settings page.

= 0.68 =
Major architecture change: settings moved to a single consolidated option for faster saves and better multisite compatibility. Existing sites are migrated automatically. Updated minimum requirements to WordPress 6.4 and PHP 8.0. Settings page now uses POST-redirect-GET to prevent form re-submission on refresh.

= 0.66 =
Now requires PHP 7.4+ (up from 7.0, which has been unsupported since 2019). Also fixes a cache edge case around renamed/deleted categories and confirms compatibility with WordPress 7.1.

= 0.65 =
Scheduled posts now appear in the archive as soon as they go live. Recommended update if you publish posts on a schedule.

= 0.64 =
Fixes a fatal error ("Cannot load all-posts-archive-page") that could appear on translated, non-English sites after updating to 0.63. Please update.

= 0.63 =
This release adds post type and sort-order options, post counts, jump-to-year navigation, a custom date format and separator, and a security fix that keeps private posts out of cached output. Tested up to WordPress 7.0 and PHP 8.5.

= 0.50 =
Significant improvements have been introduced, including year/month heading controls and formatting options. Please visit the new settings page under "Settings" → "Binge Reading Archive" to configure or update your preferences. You can also choose whether to remove plugin data from your database upon uninstall.

== Changelog ==
= 0.71 =
* Tested up to WordPress 7.2.
* Set the minimum WordPress version in the readme to 6.4, matching the plugin header.
* Removed the duplicate "Tested up to" line from the plugin header.

= 0.70 =
* Fixed: settings are now saved before the page loads, so the redirect after saving works on every host.
* Fixed: uninstalling no longer deletes settings when "remove data" is unchecked.
* Replaced the deprecated get_terms() call and removed unused code.

= 0.69 =
* Added a Details link on the Plugins screen.
* Added an "Other WordPress Plugins" section to the settings page.
* Updated the author link.

= 0.68 =
* Architecture: settings migrated from individual options (or the old custom table) to a single consolidated `brap_settings` option for one DB write per save. Existing sites migrate automatically on first load.
* Multisite: single-option approach eliminates sub-site settings save failures.
* Performance: settings save is now one DB write instead of 19. Settings read is one DB read instead of ~20 (with in-request memoization).
* Security: settings page now uses POST-redirect-GET pattern to prevent form re-submission on page refresh. Cache key uses `wp_hash()` instead of `md5()`.
* Compatibility: raised minimum WordPress to 6.4 and minimum PHP to 8.0. Updated "Tested up to" to WordPress 6.8.
* Deprecated the `get_categories()` alias in favor of `get_terms()` for the categories dropdown.
* Fixed: removed redundant heading-level validation now shared via `BRAP_ALLOWED_HEADING_LEVELS` constant.
* Removed unused `brap_update_setting()` helper (settings save is now bulk via `update_option('brap_settings', ...)`).

= 0.67 =
* Fixed: multisite settings save error ("لا يمكن فتح الإضافة"). Migrated from custom table to WordPress options table for full multisite compatibility.

= 0.66 =
* Fixed: renaming or deleting a category no longer risks serving a stale, category-filtered archive from cache. Category term changes now bump the cache version, the same way post and settings changes already did.
* Performance: when output caching is turned off in Settings, the archive no longer builds and hashes a cache key it will never use.
* Reviewed against the WordPress 7.1 field guide. This plugin has no block editor integration, admin JavaScript, or bundled scripts, so the 7.1 editor/toolbar/SVG-icon/jQuery UI changes don't apply. Tested up to WordPress 7.1.
* Raised the minimum required PHP version from 7.0 to 7.4. PHP 7.0 has been unsupported since 2019, and the plugin already recommended PHP 8.1+; the code itself needed no changes to make the jump. "Recommended" PHP bumped to 8.2+ to match currently supported PHP branches.

= 0.65 =
* Fixed: scheduled posts now clear the archive cache when they go live. The cache now keys off post status changes (transition_post_status) instead of save_post, so a post published by WordPress cron shows up right away instead of waiting for the cache to expire.
* Accessibility: the settings page now suggests heading levels that keep a logical outline (for example, year H2 and month H3) so screen readers can follow along.
* Added a hyphenated CSS class (binge-archive-post-date) alongside the original archive_post_date class for easier, consistent styling. Existing styles keep working.
* Housekeeping: the settings table now uses a proper PRIMARY KEY and a dbDelta-friendly schema. No action needed on existing sites.

= 0.64 =
* Fixed a fatal error ("Cannot load all-posts-archive-page") that could appear on translated, non-English sites after updating to 0.63. A translation with a mismatched placeholder could crash the plugin and pause it. Formatted strings are now mismatch-proof, and the archive and settings page are wrapped so a bad translation can no longer disable the plugin. Thanks to tompasworld for the report.

= 0.63 =
* Added a sort order option (newest first or oldest first), with an `order` shortcode attribute
* Added support for any public post type (posts, pages, custom types), with a `post_type` shortcode attribute
* Added a custom post date format (defaults to the site format) and a configurable date/title separator
* Added optional post counts next to year and month headings
* Added an optional jump-to-year navigation list for long archives
* Security: the archive query now restricts to published posts, so private posts cannot appear in cached output
* Fixed cache invalidation to use a version-based key that works with external object caches (Redis, Memcached)
* Performance: settings now load in a single query, and the archive query no longer loads unused post meta
* Tested up to WordPress 7.0 and PHP 8.5

= 0.62 =
* Added an option to leave the year off each month heading. Turn it off to show just the month name (for example, “January” under a “2026” year heading instead of “January 2026”). Thanks to Thomas for the suggestion.

= 0.61 =
* Added a Settings link on the plugin list page for quicker access
* Updated the plugin icon and branding

= 0.60 =
* Added performance caching with a configurable duration for faster page loads
* Cache now clears automatically when posts are published, updated, or deleted
* Added an option to show or hide post dates in the archive list
* Improved input validation and sanitization
* Added WordPress 5.0+ and PHP 7.0+ requirements
* Optimized database queries
* Tested up to WordPress 6.8

= 0.56 =
* Added an option to show or hide post dates in the archive list

= 0.55 =
* Added option to filter by category using a shortcode or plugin settings
* Added month text formatting options for M and MMMM

= 0.50 =
* Added optional year headings (with selectable H1–H6 size)
* Added optional month headings (with selectable H1–H6 size)
* Added date formatting options for months (MM or MMM) and years (YY or YYYY)
* Created a new database table for plugin settings
* Option to remove or retain the plugin settings table on uninstall
* Ensured compatibility with WordPress 6.2

= 0.4 =
* Rebuilt to use a shortcode instead of a theme-specific page template
* Removed Genesis framework requirements
* Verified compatibility with WordPress 6.2
* Ensures headings, lists, and text follow your active theme’s styling

= 0.3 =
* 10/23/2016
* Remove extra blank lines from code
* Add WordPress administration menu
* Remove unneeded breaks “\” from readme.txt
* Remove unused development file ‘binge-reading-category.html’

= 0.2 =
* 10/21/2016
* Add Genesis theme check and warning message
* Added new name for “PageTemplater” function to avoid conflicts

= 0.1 =
* 10/17/2016
* Initial version