Once you've enabled _Favorites Wishlist_ and a customer is logged in, they can access their favorites page to manage their favorites. This page can display either the currently logged-in customer's favorites or another customer's _public_ favorites.

The text that displays at the top of the page is present in two language-definition pages, present in `/includes/languages/english/html_includes`:

1. `define_favorites.php`. This text is displayed when the currently logged-in customer's favorites are being shown.
1. `define_favorites_other.php`. This text is displayed when the favorites being shown are _another_ customer's Favorites Wishlist items.

**Note**: The page's formatting when displaying another customer's favorites is similar to the screenshots below, with the following exceptions:

1. The Share Your Favorites Wishlist link is not shown.
1. The "Selected Actions" drop-down allows Add to Cart only.
1. The "Other Actions" drop-down includes a Display My Favorites action and does not include a Create a Group action.
1. You cannot "Edit", "Remove" or change the default for any of the other customer's favorites' groups.
1. You cannot change a favorite product's priority.

# Page Display Variants
## Using the `responsive_classic` Template
![image](https://user-images.githubusercontent.com/2685585/232323119-2b6a6d38-0103-4766-b1e6-eec89aeb365b.png)

## Using the `bootstrap` Template
![image](https://user-images.githubusercontent.com/2685585/233050824-b5ab074a-8362-4a64-a03c-5a0c16e1a05b.png)

# Page Elements
## The _Share Your Favorites Wishlist_ Link
Clicking this button results in a CSS-positioned pop-up (or modal) to be displayed. That pop-up includes a link to the currently logged-in customer's Favorites Wishlist, which they can copy from the pop-up display and include in an email to friends and family!

| `responsive_classic` | `bootstrap` |
| --- | --- |
| ![image](https://user-images.githubusercontent.com/2685585/232266780-1de32558-c0d6-4e35-9876-90e18cbee466.png) | |

## The _Sort Groups By_ Drop-down
Changing this selection auto-submits the favorites' form and records the customer's sort-by choice in their login session. That way, the sort-order "sticks" for the customer's visit. The sort-order selection applies to non-default favorites' groups — the customer's **default** favorites' group is _always displayed first_!

## The _With Selected_ Drop-down
Select an action to be performed on all checked-off favorite products, fill in any additional information (see below) and click the `Go` button.
### Add to Cart
This action functions like a multiple add-to-cart button, adding all checked items to the currently logged-in customer's cart. Once all items have been added, the shopping-cart page is displayed if your store's `Configuration :: My Store :: Display Cart After Adding Product` is set to "true"; otherwise, the favorites page is re-displayed.
### Remove from Favorites
This action permanently removes all checked items from the currently logged-in customer's _Favorites Wishlist_. The customer is presented with an "Are you sure?" JavaScript pop-up to confirm the removal.
### Move to Different Group
This action is presented to the customer _if they have multiple favorites' groups_ and allows the customer to move products between their favorites' groups.  When the action is selected, a drop-down selection is presented to the customer to choose the "target" favorites' group.

## The _Other Actions_ Drop-down
Additional actions are provided to enable the customer to manage his/her favorites. Some of the actions (see below) present the customer with additional form fields. In all cases, the customer clicks the Go button to cause the requested action to be performed.
### Display My Favorites
This action, provided _only_ when the customer is viewing a friend's favorites, allows the customer to view _their own_ favorites.
### Find Friends' Favorites
This action allows the logged-in customer to search for their friends' publicly viewable favorites on your site. When the action is selected, additional form fields are presented. The customer provides their friend's first and last names and email address to locate the friend's favorites.  When the site uses a `bootstrap`-based template, the additional form displays in a modal pop-up.

| `responsive_classic` | `bootstrap` |
| --- | --- |
| ![image](https://user-images.githubusercontent.com/2685585/232323279-dedb32e7-43e8-43e3-b686-fec463be6f63.png) | ![image](https://user-images.githubusercontent.com/2685585/233052304-2ae4b8f2-5259-40f4-a667-8f21465e9206.png) |

### Create a Group
A customer uses this action to create a new favorites' group. When the action is selected, additional form fields are presented. The customer supplies a name for the new group (no HTML is allowed), identifies the group's public and default status and supplies an (optional) comment for the favorites' group. When the site uses a `bootstrap`-based template, the additional form displays in a modal pop-up.

| `responsive_classic` | `bootstrap` |
| --- | --- |
| ![image](https://user-images.githubusercontent.com/2685585/232323320-57ac4ff5-734e-4f08-9a2a-a9d4cd545dd0.png) | ![image](https://user-images.githubusercontent.com/2685585/233053856-269fb818-c0d2-450d-9428-890c9eb7024f.png) |

### Favorites' Groups
When a customer is viewing _their_ favorites, each favorites' group's heading contains one or more additional buttons, allowing the customer to make changes to that specific group.

- _Remove_. This button, displayed only when has multiple favorites' groups, removes the associated group and **all its products** from the customer's _Favorites Wishlist_. A JavaScript confirmation is displayed.
- _Edit_. This button enables the customer to make changes to the group's name, public visibility and comments.
- _Make Default_. This button enables the customer to quickly change their default favorites' group.

Each favorites' group that contains at least one product also includes buttons that enable the customer to show or hide all products in that group.
### Favorite Products
When the customer is viewing _their_ favorites, each favorite product includes a drop-down selection identifying the Priority of their "wish". Changing a selection auto-submits the form to make the requested change.
