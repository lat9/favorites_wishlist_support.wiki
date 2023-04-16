# Favorites Wishlist v6.0.0 (and later) "Hand-Edits" Required
Starting with _Favorites Wishlist_ v6.0.0, template overrides in your site's default template (i.e. the `/includes/templates/YOUR_TEMPLATE` directory) are no longer required and those files have been removed from the plugin's distribution zip-file. Instead, jQuery modules and an observer-class provided by _Favorites Wishlist_ add the required links, buttons and additional forms as required.

There is _**one possible exception**_: `/includes/templates/YOUR_TEMPLATE/templates/tpl_shopping_cart_default.php`. The version of that module provided by Zen Cart 1.5.8a's built-in templates and supported versions of the [Bootstrap-4 Template](https://www.zen-cart.com/downloads.php?do=file&id=2191), i.e. v3.5.2 and later, already include the code required to enable _Favorites Wishlist_'s additional display on the shopping_cart page. **_If your site's template is based on one of those templates, you're good-to-go_**; otherwise, you'll need to review your version of that module and add the required code, as described in the following sections.

## Initial Installation of v6.0.0 or Later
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