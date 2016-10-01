# About

Pluginは3 filesからなります。

| file name | detail |
|:----------|------------:|
| index.js  | Server-side entry point |
| bundle.js | Client-side entry point |
| style.css | Client-side style file |



# Client Side

idがmainのDomが初めから設定されています。


エントリポイントの例

```
var React = require('react');
var ReactDOM = require('react-dom');


window.clooca = window.parent.window.clooca;

var ExplorerComponent = require('./components/explorer');

var mainEl = (<div><ExplorerComponent></ExplorerComponent></div>);
ReactDOM.render(mainEl, document.getElementById('main'));
```

モデルインターフェースについて。

### Get Current ResourceSet

```
var modelInterface = clooca.getModelInterface();
var resourceSet = modelInterface.getResourceSet();
```


### Get Current Resource

```
var modelInterface = clooca.getModelInterface();
var model = modelInterface.getCurrentModel()
model.on('change', function(f) {
  //change event
});
```

### Recieve Resource Selected Event

```
var modelInterface = clooca.getModelInterface();
modelInterface.on('model.change', function(resource) {
  //resource was selected
  model.on('change', function(changed) {
    //model changed
    console.log(changed);
  });
});
```


オブジェクトの取得。

```
var elasses = resourceSet.elements('EClass')
```


モデルの変更イベントについて。

https://github.com/emfjson/ecore.js/blob/master/examples/events/main.js


# Server Side

```
function MyPlugin() {
}

MyPlugin.prototype.hasMethod = function(methodName) {
	return !!this[methodName];
}

MyPlugin.prototype.recvRequest = function(methodName, params) {
	return this[methodName](params);
}

module.exports = new MyPlugin();
```
