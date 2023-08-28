# How To Configure

## How to enable discount labels
*  ```Store -> Configuration -> BPerevyazko -> Product Labels -> General -> Enable Discount Label = Yes```
*  ```Mask for discount``` - provides possibility to change discount text. By default `-{D}%`, where `{D}` as discount value. 
*  ```Discount Label position``` - display position at image area. Available options:  
   * top left, 
   * top right, 
   * bottom left, 
   * bottom right
*  ```Background Color``` -  background Conor for discount area
![](https://github.com/boris1988/module-product-labels/blob/d2e78a067870b43df67d2c7f52f755e2ba9afe5b/assests/general.png)

## How to enable Product Attribute labels
*  ```Store -> Configuration -> BPerevyazko -> Product Labels -> Product Attribute labels -> Enable = Yes```
*  ```Position``` - display position at image area.  Available options:  
   * top left, 
   * top right, 
   * bottom left, 
   * bottom right
*  ```Background Color``` -  background color 
* ```Product attributes``` - select product attributes, can be multiple. Type of attributes: 
   * varchar, 
   * text, 
   * static, 
   * int
Next list of attributes excluded from the list:
       - `sku`,
       - `description`,
       - `short_description`,
       - `meta_title`,
       - `meta_keyword`,
       - `meta_description`,
       - `image`,
       - `small_image`,
       - `thumbnail`,
       - `media_gallery`,
       - `gallery`,
       - `visibility`,
       - `custom_design`,
       - `custom_design_from`,
       - `custom_design_to`,
       - `page_layout`,
       - `category_ids`,
       - `image_label`,
       - `small_image_label`,
       - `thumbnail_label`,
       - `created_at`,
       - `updated_at`,
       - `custom_layout`,
       - `url_key`,
       - `url_path`,
       - `lifetime`,
       - `email_template`,
       - `allow_message`,
       - `swatch_image`
![](https://github.com/boris1988/module-product-labels/blob/d2e78a067870b43df67d2c7f52f755e2ba9afe5b/assests/labels.png)