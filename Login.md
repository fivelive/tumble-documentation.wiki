In order to activate login feature:

1. In ```client/imports/app/webapp/pages/login/login.component.ts```, call ```login()``` instead of ```loginDemo()```.   

2. In ```/Users/mv/Documents/Meteor/tumble-seed/client/imports/app/routes/routes.ts```,    
uncomment ```canActivate``` parameter for ```AuthGuardService```and ```LoginPageGuardService```.