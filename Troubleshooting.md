## WooCommerce text colors changed or disappeared

The WooCommerce colors are linked to Elementors colors in the WooCommerce.css stylesheet (manually). If you have changed the Global colors on Elementor, you will have to make sure the colors are correctly linked. Below is the excerpt that you will have to modify:


<img width="100%" height="auto" alt="Image" src="https://github.com/user-attachments/assets/262bc882-f0fb-47f3-b0a7-d5dace205389" />

- On the left, *--color-primary* is the color set on the WooCommerce stylesheet. - **Don't modify**
- On the center, *--e-global-color-primary* is the Elementor colors.
- On the right, *#221f21* is the fallback color (when Elementor colors are not found). - **Don't modify**

Only modify the Elementor colors.