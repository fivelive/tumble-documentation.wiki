# App Themes

Tumble theme is totally customizable, here is a guide to build your own theme.

1. Create your own [YOUR_THEME].scss in ```/client/imports/app/layout/themes/```.    
(Copy an existing theme and modify it)   

2. In ```/client/theme.scss```, replace theme import:   
   
   Replace ```@import "imports/app/layout/themes/[CURRENT_THEME]";```    
   by ```@import "imports/app/layout/themes/[YOUR_THEME]";```

# Table Themes

Tables are entirely themeable using a css class.   
Follow steps in order to create your own table theme:

1. In ```/client/theme.scss```, add a new entry to the ```$table-themes``` map.   
   (Copy paste an existing entry and modify it).   

2. Apply class to parent ```<div>``` of ```<p-table>```.   
   (That class must be the key of the theme entry you added in ```$table-themes```).