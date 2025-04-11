The shop page allows the user to customize the character's appearance by purchasing and equipping different pieces of clothing and other accessories. The user earns coins to unlock items and graphics levels by completing tasks. These coins are displayed above the menu of the shop page.  
  
The top half of the shop page displays the character as customized by the user. This half of the screen is visible on the [home screen](https://github.com/ZB103/TasKing/wiki/Home-Screen). The bottom half of the page is a multi-tab, scrolling menu in which the player can purchase and equip items. The items are organized by type: body, shirt, pants, shoes, hat, and accessories. This half of the screen is not visible until the home screen is pulled down to reveal it. Accessories (except for body) have a "blank" option that allows it to be removed. Background is displayed as three images at different times of day, depending on the time of the machine being used. Between 10pm and 5am is night, between 8am and 6pm is day, and the other times are the golden hour.  
Item prices are as follows:  
* Body: free (all bodies owned at account creation)  
* Shirt: 20 coins  
* Pants: 20 coins  
* Shoes: 25 coins  
* Acc: 35 coins  
* Hats: 35 coins  
  
Items in the shop display all available items in the currently selected resolution. Owned items are listed first, in order of purchase. Unowned items are listed second and are overlayed with a red X symbol. Clicking an owned item equips it. Clicking an unowned item prompts an alert that asks the user to confirm purchase. If purchase is cancelled, nothing happens. If purchase is confirmed, user's balance is checked. If user's balance is insufficient for purchasing the item, it prompts an alert that says the user has insufficient funds. If user's balance is sufficient, price is removed from the balance and the item is moved from the unowned items to the owned items in the database. This is automatically reflected on the screen. This item can then be tapped to equip as an owned item.  
  
Background sky changes based on user device time of day using the Date function. Daytime shows a day sky, sunrise/sunset shows a golden hour sky, and nighttime shows a night sky.  
  
Installation packages:  
* npm install @react-navigation/native @react-navigation/native-stack  
* npm install react-native-screens react-native-safe-area-context  
* npm install react-native-tab-view  