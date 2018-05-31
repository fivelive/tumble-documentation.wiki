# Galaxy Deployment

### Compilation

Some third parties don't have a commonjs bundle, and might require a manual compilation.   
In order to solve that issue, compile specific module with babel.   
Lets compile the ```ngx-clipboard``` module as an example:   

1. ```npm install --save babel-cli babel-preset-es2015```
2. Add a npm script in package.json in "scripts" scope.   
```"compile_ngx-clipboard": "babel node_modules/ngx-clipboard -d node_modules/ngx-clipboard --presets es2015"```
3. Run ```npm install``` to install the dependencies.
3. Run ```npm run compile_ngx-clipboard``` and babel will compile the targeted js files.
4. Ready to deploy

### Settings.json
In order to deploy on Galaxy, you will need to configure your MONGO_URL in your settings.json file.
Check out this [guide](https://galaxy-guide.meteor.com/deploy-guide.html#settings-create) to configure your MONGO_URL properly.

### Deployment

#### AOT

In order to deploy in AOT mode run:
```
AOT=1 ROLLUP=1 DEPLOY_HOSTNAME=galaxy.meteor.com meteor [YOUR_DOMAIN].com --settings settings.json
```