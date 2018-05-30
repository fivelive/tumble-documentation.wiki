Tumble theme is totally customizable, here is a guide to build your own theme.

1. Create your own [YOUR_THEME].scss in ```/client/imports/app/layout/themes/```.    
(Copy an existing theme and modify it)   

2. In ```/client/theme.scss```, replace theme import:   
   
   Replace ```@import "imports/app/layout/themes/[CURRENT_THEME]";```    
   by ```@import "imports/app/layout/themes/[YOUR_THEME]";```