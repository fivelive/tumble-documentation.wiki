# Galaxy Deployment

### Compilation

Some third parties don't have a commonjs bundle, and might require a manual compilation.
In order to solve that issue, compile specific module with babel as follow:

1. ```npm install --save babel-cli babel-preset-es2015```
2. Add a npm script in package.json in "scripts" scope.   
```"compile_ngx-page-scroll": "babel node_modules/ngx-page-scroll -d node_modules/ngx-page-scroll --presets es2015"```
3. Run ```npm install``` to install the dependencies.
3. Run ```npm run compile_ngx-page-scroll``` and babel will compile the targeted js files.
4. Ready to deploy

### AOT

In order to deploy in AOT mode run:
```
AOT=1 ROLLUP=1 DEPLOY_HOSTNAME=galaxy.meteor.com meteor [YOUR_DOMAIN].com --settings settings.json
```