## Demonstration Video
[![Demonstration Video](https://img.youtube.com/vi/LCAnFOfH33A/0.jpg)](https://www.youtube.com/watch?v=LCAnFOfH33A)

## Page Designer
![](https://github.com/roy-tan/sfra_personalization/blob/master/wiki/SFRA%20Content%20Personalization%20-%20Page%20Designer.png)
## Content Slots
![](https://github.com/roy-tan/sfra_personalization/blob/master/wiki/overview.png)

## Configuration
### Site Preferences Metadata
1. From Administration >  Site Development >  Import & Export, upload [personalization.xml](https://github.com/roy-tan/sfra_personalization/meta/personalization.xml) 
2. Import personalization.xml
3. Under Merchant Tools > Site Preferences, for personalization field, enter the category ids for personalization

### Customer Groups
Create the dynamic customer group for each category id for personalization based on below example
![](https://github.com/roy-tan/sfra_personalization/blob/master/wiki/sessionCustomAttribute.png)

### Content Slots
Create content slots on home page for the customer groups for personalization

## Extending to other pages besides home page
Currently the personalization works only on home page as the following is called in cartridge/controllers/Home.js:

`    var personlization = require('*/cartridge/scripts/helpers/personalization'); 
    personlization.processClickStream();`

This can be extended to other pages by including the above helper method in respective controller classes
 

