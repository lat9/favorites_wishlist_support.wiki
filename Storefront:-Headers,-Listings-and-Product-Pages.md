This plugin has been validated using button images as well as CSS buttons. You should review the look-and-feel for both the `favorites` and `shopping_cart` pages and make any necessary CSS and/or language-file adjustments.

# The Header
When the plugin is enabled, a **My Favorites** link appears in the upper navigation header of your store. If the customer is not currently logged in, they'll need to login or create an account prior to the display of the favorites page.

![image](https://user-images.githubusercontent.com/2685585/232316630-ad290fd7-6a7a-4862-bd43-6d9d4d864f3c.png)

# Add to Favorites (Products' Details)
On each of the Zen Cart product and document information pages, the "Add to Cart" block is updated to include an **Add to My Favorites** button — once you've enabled the plugin. If the customer is not currently logged in, they'll need to login before the action is completed. You control whether the customer is taken to the `favorites` page or remains on the product information page, based on the **Show Favorites on Add?** configuration setting.

![image](https://user-images.githubusercontent.com/2685585/232316670-8bbf4323-a8e1-45b5-b07b-103bbbfb27cb.png)

# Add to Favorites (Centerboxes and Listings)
You can configure each of the Zen Cart "centerboxes" and listing pages (products, specials, new, all and featured) to display an _Add to Favorites_ link. That link is identified either by a [Font Awesome](https://fontawesome.github.io/Font-Awesome/) glyph (as shown) or an icon-image.

You can control the image and/or glyph displayed by changing the definitions for **BUTTON_ADD_TO_FAVORITES** or **FA_ADD_TO_FAVORITES**, respectively. Those definitions are present in `/includes/languages/english/extra_definitions/favorites_extra_definitions.php`.

![image](https://user-images.githubusercontent.com/2685585/232317080-eaf8647d-cd5a-45a1-a21e-1e3ee3ae788e.png)
![image](https://user-images.githubusercontent.com/2685585/232318098-e15248af-b260-4be9-942d-a3ebfaa0aa37.png)


