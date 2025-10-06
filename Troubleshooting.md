## WooCommerce text colors changed or disappeared

The WooCommerce colors are linked to Elementors colors in the WooCommerce.css stylesheet (manually). If you have changed the Global colors on Elementor, you will have to make sure the colors are correctly linked. Below is the excerpt that you will have to modify:

generatepress-child/css/11-woocommerce.css

<img width="100%" height="auto" alt="Screenshot" src="https://github.com/venture-media/Venture-Media/blob/182e2efa04f0fdef4f63672eed11c8f91cac9759/docs/Screenshot-From-2025-10-06-22-16-26.png" />

- On the left, *--color-primary* is the color set on the WooCommerce stylesheet. - **Don't modify**
- On the center, *--e-global-color-primary* is the Elementor colors.
- On the right, *#221f21* is the fallback color (when Elementor colors are not found). - **Don't modify**

Only modify the Elementor colors.

## Server Error 500

If you encounter a Server Error 500 while saving/updating on Elementor, it means the php memory limit is too low.

- The default php memory limit is usually 128M.
- Elementor recommends a php memory limit of 512M.
- You can check the limit via */wp-admin/site-health.php?tab=debug* under the *'Server'* dropdown.

To increase the php memory limit, you have the following options:

1.  Contact you hosting provider and ask them to increase the php memory limit to 512M.
2.  Install the *'File Manager'* plugin to gain access to your site files. Then add this line into your wp-config.php file just above the line that says; /* That's all, stop editing! Happy publishing. */

* `define('WP_MEMORY_LIMIT', '512M');          // Frontend memory limit`
* `define('WP_MAX_MEMORY_LIMIT', '512M');      // Admin/dashboard memory limit`