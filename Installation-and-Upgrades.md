# Favorites Wishlist v6.0.0 (and later) "Hand-Edits" and File Removals
Starting with _Favorites Wishlist_ v6.0.0, template overrides in your site's default template (i.e. the `/includes/templates/YOUR_TEMPLATE` directory) are no longer required and those files have been removed from the plugin's distribution zip-file. Instead, jQuery modules and an observer-class provided by _Favorites Wishlist_ add the required links, buttons and additional forms as needed.

There is _**one possible exception**_: `/includes/templates/YOUR_TEMPLATE/templates/tpl_shopping_cart_default.php`. The version of that module provided by Zen Cart 1.5.8a's built-in templates and supported versions of the [Bootstrap-4 Template](https://www.zen-cart.com/downloads.php?do=file&id=2191), i.e. v3.5.2 and later, already include the code required to enable _Favorites Wishlist_'s additional display on the shopping_cart page. **_If your site's template is based on one of those templates, you're good-to-go_**; otherwise, you'll need to review your version of that module and add the required code, as described in the following sections.

## Initial Installation of v6.0.0 or Later
### Check Your Template's `tpl_shopping_cart_default.php`
Find the section in `/includes/templates/YOUR_TEMPLATE/templates/tpl_shopping_cart_default.php` that looks similar to:
```php
    <?php
          if (SHOW_SHIPPING_ESTIMATOR_BUTTON == '2') {
    /**
     * load the shipping estimator code if needed
     */
    ?>
          <?php require(DIR_WS_MODULES . zen_get_module_directory('shipping_estimator.php')); ?>

    <?php
          }
    ?>
    <?php
      } else {
    ?>

    <h2 id="cartEmptyText"><?php echo TEXT_CART_EMPTY; ?></h2>

    <?php
    $show_display_shopping_cart_empty = $db->Execute(SQL_SHOW_SHOPPING_CART_EMPTY);
```

Change that section to include two change-marked sections:
```php
    <?php
          if (SHOW_SHIPPING_ESTIMATOR_BUTTON == '2') {
    /**
     * load the shipping estimator code if needed
     */
    ?>
          <?php require(DIR_WS_MODULES . zen_get_module_directory('shipping_estimator.php')); ?>

    <?php
          }
    ?>
    <?php
    //-bof-favorites-lat9  *** 1 of 2 ***
    if (!empty($extra_content_shopping_cart) && is_array($extra_content_shopping_cart)) {
        foreach ($extra_content_shopping_cart as $extra_content) {
            require $extra_content;
        }
    }
    //-eof-favorites-lat9  *** 1 of 2 ***
    ?>
    <?php
      } else {
    ?>

    <h2 id="cartEmptyText"><?php echo TEXT_CART_EMPTY; ?></h2>
    <?php
    //-bof-favorites-lat9  *** 2 of 2 ***
    if (!empty($extra_content_shopping_cart) && is_array($extra_content_shopping_cart)) {
        foreach ($extra_content_shopping_cart as $extra_content) {
            require $extra_content;
        }
    }
    //-eof-favorites-lat9  *** 2 of 2 ***
    ?>

    <?php
    $show_display_shopping_cart_empty = $db->Execute(SQL_SHOW_SHOPPING_CART_EMPTY);
```

## Upgrading to v6.0.0 or Later From a Version Prior to v6.0.0
The majority of the PHP files mentioned in this section will be found in your site's active template's directory; the one class-file is the only exception.
### `includes/classes/observers/FavoritesWishlistObserver.php`
This module is no longer used and should be deleted.
### `common/tpl_header.php`
Find the following two sections and remove them:
```php
<?php
//-bof-favorites-lat9  *** 1 of 2 ***
      if (defined ('FAVORITES_ENABLED') && FAVORITES_ENABLED == 'true') {
?>
    <li><a href="<?php echo zen_href_link (FILENAME_FAVORITES, '', 'SSL'); ?>"><i class="fa fa-heart-o" title="<?php echo HEADER_TITLE_FAVORITES; ?>"></i></a></li>
<?php
      }
//-eof-favorites-lat9  *** 1 of 2 ***
?> 
```
and
```php
<?php
//-bof-favorites-lat9  *** 2 of 2 ***
      if (defined ('FAVORITES_ENABLED') && FAVORITES_ENABLED == 'true') {
?>
    <li><a href="<?php echo zen_href_link (FILENAME_FAVORITES, '', 'SSL'); ?>"><?php echo HEADER_TITLE_FAVORITES; ?></a></li>
<?php
      }
//-eof-favorites-lat9  *** 2 of 2 ***
?> 
```
### `jscript/favorites*.js`
These four (4) files have been moved to `includes/templates/template_default/jscript` and should be deleted from your site's active template's `/jscript` directory.
### `templates/tpl_document_general_info_display.php`
Find the following section and remove it:
```php
<?php 
//-bof-favorites-lat9  *** 1 of 1 ***
  if (!empty($favorites_enabled)) {
      echo '<div id="prod-add-favorite">' . zen_image_submit(BUTTON_IMAGE_ADD_TO_FAVORITES, BUTTON_ADD_TO_FAVORITES_ALT, 'name="add_favorite"') . '</div>'; 
  }
//-eof-favorites-lat9  *** 1 of 1 ***
?>
```

### `templates/tpl_document_product_info_display.php`
Find the following section and remove it:
```php
<?php 
//-bof-favorites-lat9  *** 1 of 1 ***
  if (!empty($favorites_enabled)) {
      echo '<div id="prod-add-favorite">' . zen_image_submit(BUTTON_IMAGE_ADD_TO_FAVORITES, BUTTON_ADD_TO_FAVORITES_ALT, 'name="add_favorite"') . '</div>'; 
  }
//-eof-favorites-lat9  *** 1 of 1 ***
?>
```
### `templates/tpl_modules_products_all_listing.php`
Find the following section and remove it:
```php
//-bof-favorites_wishlist-lat9  *** 1 of 1 ***
                    $zco_notifier->notify('NOTIFY_TPL_MODULES_PRODUCTS_ALL_LISTING_BUTTON', array(), $products_all->fields, $display_products_button);
//-eof-favorites_wishlist-lat9  *** 1 of 1 ***
```
### `templates/tpl_favorites_default.php`
Remove this module _totally_.  It's been replaced with a like-named file in the `includes/templates/template_default` for templates based on the in-built `responsive_classic` template and a like-named file in `include/templates/bootstrap` for templates based on **ZCA Bootstrap**.
### `templates/tpl_modules_favorites_products.php`
Remove this module _totally_.  It's been replaced with a like-named file in the `includes/templates/template_default` for templates based on the in-built `responsive_classic` template and a like-named file in `include/templates/bootstrap` for templates based on **ZCA Bootstrap**.
### `templates/tpl_modules_favorites_shopping_cart.php`
Remove this module _totally_.  It's been replaced with a like-named file in the `includes/templates/template_default` for templates based on the in-built `responsive_classic` template and a like-named file in `include/templates/bootstrap` for templates based on **ZCA Bootstrap**.
### `templates/tpl_modules_products_featured_listing.php`
Find the following section and remove it:
```php
//-bof-favorites_wishlist-lat9  *** 1 of 1 ***
                    $zco_notifier->notify('NOTIFY_TPL_MODULES_PRODUCTS_FEATURED_LISTING_BUTTON', array(), $featured_products->fields, $display_products_button);
//-eof-favorites_wishlist-lat9  *** 1 of 1 ***
```
### `templates/tpl_modules_products_new_listing.php`
Find the following section and remove it:
```php
//-bof-favorites_wishlist-lat9  *** 1 of 1 ***
                    $zco_notifier->notify('NOTIFY_TPL_MODULES_PRODUCTS_NEW_LISTING_BUTTON', array(), $featured_products->fields, $display_products_button);
//-eof-favorites_wishlist-lat9  *** 1 of 1 ***
```
### `templates/tpl_product_free_shipping_info_display.php`
Find the following section and remove it:
```php
<?php 
//-bof-favorites-lat9  *** 1 of 1 ***
  if (!empty($favorites_enabled)) {
      echo '<div id="prod-add-favorite">' . zen_image_submit(BUTTON_IMAGE_ADD_TO_FAVORITES, BUTTON_ADD_TO_FAVORITES_ALT, 'name="add_favorite"') . '</div>'; 
  }
//-eof-favorites-lat9  *** 1 of 1 ***
?>
```
### `templates/tpl_product_info_display.php`
Find the following section and remove it:
```php
<?php 
//-bof-favorites-lat9  *** 1 of 1 ***
  if (!empty($favorites_enabled)) {
      echo '<div id="prod-add-favorite">' . zen_image_submit(BUTTON_IMAGE_ADD_TO_FAVORITES, BUTTON_ADD_TO_FAVORITES_ALT, 'name="add_favorite"') . '</div>'; 
  }
//-eof-favorites-lat9  *** 1 of 1 ***
?>
```

### `templates/tpl_product_music_info_display.php`
Find the following section and remove it:
```php
<?php 
//-bof-favorites-lat9  *** 1 of 1 ***
  if (!empty($favorites_enabled)) {
      echo '<div id="prod-add-favorite">' . zen_image_submit(BUTTON_IMAGE_ADD_TO_FAVORITES, BUTTON_ADD_TO_FAVORITES_ALT, 'name="add_favorite"') . '</div>'; 
  }
//-eof-favorites-lat9  *** 1 of 1 ***
?>
```
### `templates/tpl_shopping_cart_default.php`
Find this section in `/includes/templates/YOUR_TEMPLATE/templates/tpl_shopping_cart_default.php` and _remove it_.
```php
//-bof-favorites_wishlist-lat9  *** 1 of 3 ***
  if (!empty($favorites_enabled)) {
?>
          <a href="<?php echo zen_href_link(FILENAME_SHOPPING_CART, 'action=move_to_favorites&product_id=' . $product['id']); ?>"><?php echo zen_image($template->get_template_dir(ICON_IMAGE_MOVE, DIR_WS_TEMPLATE, $current_page_base, 'images/icons') . '/' . ICON_IMAGE_MOVE, ICON_IMAGE_MOVE_ALT); ?></a>
<?php
  }
//-eof-favorites_wishlist-lat9  *** 1 of 3 ***
```

Next, find this section:
```php
<?php
      if (SHOW_SHIPPING_ESTIMATOR_BUTTON == '2') {
/**
 * load the shipping estimator code if needed
 */
?>
      <?php require(DIR_WS_MODULES . zen_get_module_directory('shipping_estimator.php')); ?>

<?php
      }
?>
<?php
//-bof-favorites-lat9  *** 2 of 3 ***
if (!empty($modules_favorites_shopping_cart)) {
    require $modules_favorites_shopping_cart;
}
//-eof-favorites-lat9  *** 2 of 3 ***
?>
<?php
  } else {
?>

<h2 id="cartEmptyText"><?php echo TEXT_CART_EMPTY; ?></h2>
<?php
//-bof-favorites-lat9  *** 3 of 3 ***
if (!empty($modules_favorites_shopping_cart)) {
    require $modules_favorites_shopping_cart;
}
//-eof-favorites-lat9  *** 3 of 3 ***
?>
<?php
$show_display_shopping_cart_empty = $db->Execute(SQL_SHOW_SHOPPING_CART_EMPTY);
```

Change the two change-marked sections:
```php
<?php
      if (SHOW_SHIPPING_ESTIMATOR_BUTTON == '2') {
/**
 * load the shipping estimator code if needed
 */
?>
      <?php require(DIR_WS_MODULES . zen_get_module_directory('shipping_estimator.php')); ?>

<?php
      }
?>
<?php
//-bof-favorites-lat9  *** 1 of 2 ***
if (!empty($extra_content_shopping_cart) && is_array($extra_content_shopping_cart)) {
    foreach ($extra_content_shopping_cart as $extra_content) {
        require $extra_content;
    }
}
//-eof-favorites-lat9  *** 1 of 2 ***
?>
<?php
  } else {
?>

<h2 id="cartEmptyText"><?php echo TEXT_CART_EMPTY; ?></h2>
<?php
//-bof-favorites-lat9  *** 2 of 2 ***
if (!empty($extra_content_shopping_cart) && is_array($extra_content_shopping_cart)) {
    foreach ($extra_content_shopping_cart as $extra_content) {
        require $extra_content;
    }
}
//-eof-favorites-lat9  *** 2 of 2 ***
?>

<?php
$show_display_shopping_cart_empty = $db->Execute(SQL_SHOW_SHOPPING_CART_EMPTY);
```