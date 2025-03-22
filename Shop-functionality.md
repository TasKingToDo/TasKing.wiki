The shop page allows the user to customize the character's appearance by purchasing and equipping different pieces of clothing and other accessories. The user earns coins to unlock items and graphics levels by completing tasks. These coins are displayed above the menu of the shop page.  
  
The top half of the shop page displays the character as customized by the user. This half of the screen is visible on the [home screen](https://github.com/ZB103/TasKing/wiki/Home-Screen). The bottom half of the page is a multi-tab, scrolling menu in which the player can purchase and equip items. The items are organized by type: body, shirt, pants, shoes, hat, and accessories. This half of the screen is not visible until the home screen is pulled down to reveal it. Accessories (except for body) have a "blank" option that allows it to be removed.  
  
Sprite art is created in six categories. For the purposes of this project, five options were created for each category. In a larger-scale project, more would be made for variety and interest. The thirty items are the same for each level of pixelation, only increased in detail with larger pixel counts. The thirty items for this demo consist of the following:  
Bodies - peach skin, tan skin, brown skin, black skin, and blue skin  
Shirts - dark pink peekaboo shoulder blouse, block color blue shirt, black sleeveless shirt with white splotch, light pink flowy blouse, bi-color pink poncho  
Pants - black ripped jeans, gray shorts/knee-length skirt, gradient pink midi skirt, dark blue pants w/ bright seam, light pink pants/knee-length skirt  
Shoes - black shoes w/ silver accents, black-and-white checkered converse, gray sneakers, pink flats, gray shoes  
Hats - black tophat w/ yellow ribbon, raccoon skin hat, green-and-blue checkered baseball cap, mouse/bear ears, pink-and-blue jester hat  
Accessories - dark purple cane (right side), green forearm crutches (both sides), black-and-white dog with blue leash (left side), white coffee cup black lid (left side), blue ball/sphere (left side)  
Items are created in Pixel Studio to-scale and scaled up to 128x128 for consistency in programming. Due to limitations in canvas shape, hats are given a custom style in shop screen code such that they are placed on the character's head. If images were stacked without this adjustment, the hat would end up too low. Everything else was drawn to be in-place without need for adjustment.  
  
Installation packages:  
* npm install @react-navigation/native @react-navigation/native-stack  
* npm install react-native-screens react-native-safe-area-context  
* npm install react-native-tab-view  