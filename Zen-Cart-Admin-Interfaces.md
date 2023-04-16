# Database Changes
On the first _logged-in_ admin-page access after the plugin's files have been copied, the plugin's auto-loaded installation script:

1. Creates three new tables in your database:
   1. `favorites_groups` — contains information for each customer-specified favorites' group (Added in v3.0.0)
   1. `favorites` — contains the primary product information for a customer's favorite selection.
   1. `favorites_attributes` — contains any product-related attributes for the customer's favorite selection.
1. Creates the configuration settings for the plugin, accessible via the plugin's configuration (see below), and registers the associated admin page as well as the admin page for `View Favorites Wishlists` reports page.

**Note**: If you are upgrading to _Favorites Wishlist_ v3.0.0 or later from a version prior to v3.0.0, the installation script will create a default, private favorites' group named `My Favorites` for any customer who has preexisting favorites.

# Configuration :: Favorites Wishlist
The following configuration values allow you to customize your store's _Favorites Wishlist_:

Field Name | Field Description
-- | --
Favorites Wishlist: Version | Displays the plugin's version number.
Enable Favorites Wishlist? | This value controls whether or not the Favorites Wishlist is displayed to your customers.  (Default: false)
Shared Wishlist Secret Phrase | Enter the "secret phrase" that is used when customers share  their wishlists.  The value should be cryptographically unique for your  store. (Default: Your secret phrase)
Load Minified Scripts? (Added in v3.0.0) | Instructs the Favorites Wishlist whether to load the minified (true, the default) or full-size (false) versions of any plugin-specific javascript files.
Show Favorites on Add? | This value indicates whether or not the favorites page should be displayed to the customer upon an add-to-favorites button click.  (Default: true)
Icon on Listing Pages (Added in v1.1.0) | Choose whether to display the favorites' icon (Button, the default) or a Font Awesome glyph (Font Awesome)  as the image to click on listing pages and center-boxes. That image,  when clicked, adds the associated product to the customer's favorites  (they might need to log in first).  **Note**: If you choose `Font Awesome`, it is **your responsibility** to ensure that the _Font Awesome_ support is previously loaded!
Add-to-Favorites: Centerboxes (Added in v1.1.0) | This setting chooses the centerboxes (Specials, New and Featured) on which to display the add-to-favorites  link. The value you set (a combination of the letters S, N and F)  identifies those centerboxes.  If you don't want the link to display on  any centerboxes, set this to an empty value. (Default: NSF)
Add-to-Favorites: Listings (Added in v1.1.0) | This setting chooses the listings (Products, Specials, New, All and Featured) on which to display the add-to-favorites  link. The value you set (a combination of the letters P, S, N, A and F)  identifies those listings.  If you don't want the link to display on  any listings, set this to an empty value. (Default: PNSAF). **Note**: Setting **P** enables the favorites' link to be added on the search results page, too!
Show Model? | Identifies whether or not a product's model (if set) should be displayed on the favorites and shopping_cart pages.  (Default: true)
Show Manufacturer Name? | Identifies whether or not a product's manufacturer's name (if set) should be displayed on the favorites and shopping_cart pages. (Default: true).
Enable Debug? | Controls whether (true) or not (false) the store-side processing  should create debug-log files for problem-determination.  If enabled,  the processing will write records to a `myDEBUG-favorites-*.log` file,  present in your store's `/logs` directory.  (Default: false)

# Reports :: View Favorites Wishlist
Starting with v1.2.0 of this plugin, this admin-level tool allows you to view the current contents of your customers' wishlists. That tool displays the most-popular items first, with links to both the associated product and customer pages.

![image](https://user-images.githubusercontent.com/2685585/232323968-4ebcbd86-0271-4e2f-857e-e6ab493aeed8.png)

