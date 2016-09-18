# About

Pluginは3 filesからなります。

| file name | detail |
|:----------|------------:|
| index.js  | Server-side entry point |
| bundle.js | Client-side entry point |
| style.css | Client-side style file |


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

# Client Side

idがmainのDomが初めから設定されています。

```document.getElementById('main')```

```
var React = require('react');
var ReactDOM = require('react-dom');


window.clooca = window.parent.window.clooca;

var ExplorerComponent = require('./components/explorer');

var mainEl = (<div><ExplorerComponent></ExplorerComponent></div>);
ReactDOM.render(mainEl, document.getElementById('main'));
```

モデルインターフェースについて。

```
var modelInterface = clooca.getModelInterface();
modelInterface.on('update', function(e) {
　　var model = e.model.get('contents').first();
 var resourceSet = e.model.get('resourceSet');
});
```

モデルの変更イベントについて。

https://github.com/emfjson/ecore.js/blob/master/examples/events/main.js