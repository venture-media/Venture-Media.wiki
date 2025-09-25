Our site supports embedding saved Elementor templates into any page, post, or WooCommerce product page using a shortcode. This lets you reuse sections (like banners, call-to-actions, or forms) without rebuilding them every time.

## Creating or editing templates

1. In the WordPress dashboard, go to **Templates → Saved Templates**.  
2. To create a new one:  
   - Click **Add New** → choose **Section**.  
   - Design your content in Elementor.  
   - Click **Publish** to save.  
3. To edit an existing one:  
   - Hover over a template and click **Edit with Elementor**.  
   - Make changes and update.  

## Finding the template ID

- In **Saved Templates**, hover over the template name.  
- Look at the link in your browser’s status bar or click into the editor.  
- The URL will look like:  https://yoursite.com/wp-admin/post.php?post=1234&action=elementor

- The number after `post=` is your template ID. Example: `1234`.

## Adding a template to a page

1. Open the page or post in Elementor.  
2. Add a **Shortcode widget** where you want the template to appear.  
3. Paste the shortcode:  [elementor_template id="1234"]

Replace `1234` with the template ID you copied earlier.  

## Examples

- `[elementor_template id="101"]` → Hero banner section  
- `[elementor_template id="202"]` → Newsletter signup block  
- `[elementor_template id="303"]` → Call-to-action section  

You can use multiple shortcodes on the same page.  

## Notes for editors

- **Editing content:** To update a section that’s used in multiple places, edit the saved template directly. All pages using its shortcode will update automatically.  
- **Avoid duplicates:** If you only need a section once, build it directly in Elementor. Use a saved template only if you want to reuse it in multiple locations.  
- **Safe to use:** The shortcode won’t break a page if the ID is missing — nothing will display until a valid ID is provided.  