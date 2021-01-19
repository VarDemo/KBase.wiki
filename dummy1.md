How to change the text and positioning of Wishlist notification?
To change the text of wishlist notification box, please contact the support team.

The positioning of wishlist notification can be changed via browser’s Inspect Element (Mozilla) or Inspect (Chrome). 



Select the HTML element that corresponds to the Wishlist Notification box (ID : “swym-notification”).
![image](https://user-images.githubusercontent.com/76685930/104991762-82e1a000-5a45-11eb-905d-0c5811e625ba.png)





Copy the corresponding CSS class from the Styles pane and add a new style rule by clicking on the (+) button marked in the image below.
![image](https://user-images.githubusercontent.com/76685930/104991817-9f7dd800-5a45-11eb-8909-59932d79eda9.png)
 



 

Paste the CSS class copied earlier and add the attributes to change the position of the Wishlist Notification.

![image](https://user-images.githubusercontent.com/76685930/104991888-cdfbb300-5a45-11eb-83a5-7d5c6c6c981b.png)




For example, add bottom: 200 px and left: 100 px as the new position attributes. Make sure you add “!important” after each attribute value. This overrides the default position attributes. The wishlist notification moves to the new position as shown below.
![image](https://user-images.githubusercontent.com/76685930/104991899-d653ee00-5a45-11eb-8081-cb1959b451a1.png)

