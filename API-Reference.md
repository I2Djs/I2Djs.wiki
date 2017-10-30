API
---
#### renderer.SVGLayer(config)/.CanvasLayer(config):
Creates SVG/Canvas layers respectively.
SVGLayer takes only container CSS [[selector]] as an input, CanvasLayer takes [[Canvas Layer]] config object as an input, and returns [[Element|https://github.com/I2Djs/I2D/wiki/API-Reference#element]] instance.
```Javascript
   var SVGLayer = renderer.SVGLayer('#containerId')
   var canvasLayer = renderer.CanvasLayer('#containerId',config)
```

#### renderer.createEl(config): 
Creates element specified in the config. Takes [[config|https://github.com/I2Djs/I2D/wiki/API-Reference#config]] as an input and returns [[Element|https://github.com/I2Djs/I2D/wiki/API-Reference#element]] instance.
```Javascript
   var node = renderer.createEl({
                  el:'rect',
                  attr:{
                      height:100,
                      width:100,
                      x:0,
                      y:0
                  },
                  styles:{
                    fill:'red' //if its Canvas renderer, then it will be canvas style attr 'fillStyle'
                  }
              })
```

#### renderer.createEls(dataArray, config)
Creates elements, each for one data object, does not perform any join. Takes Config object, values can be access function which receives data object as argument ,index and returns [[Elements|https://github.com/I2Djs/I2D/wiki/API-Reference#elements]] instance.
```Javascript
   var data = [1,2,3]
   var node = renderer.createEls({
                  el:'rect',
                  attr:{
                      height:100,
                      width:100,
                      x: function(d,i){return d*100},
                      y: function(d,i){return d*100}
                  },
                  styles:{
                    fill:'red' //if its Canvas renderer, then it will be canvas style attr 'fillStyle'
                  }
              })
```

#### renderer.fetchEl(elementSelector)
Fetches one node from parent. It takes simple CSS-Selector as a input and returns [[Element||https://github.com/I2Djs/I2D/wiki/API-Reference#element]] instance.
```Javascript
   var node = renderer.fetchEl(selector)
```

#### renderer.fetchEls(elementSelector)
Fetches nodes from parent. It takes simple CSS-Selector as a input and returns [[Elements|https://github.com/I2Djs/I2D/wiki/API-Reference#elements]] instance.
```Javascript
   var nodes = renderer.fetchEl(selector)
```


#### Element
Element Instance is a virtual representation of single vDom node. It is an API interface to interact with vDom node.
Element Instance has the following methode's defined.
* [[setAttr]]
* [[setStyle]]
* [[fetchEl]]
* [[fetchEls]]
* [[join]]
* [[on]] //for Events
* [[animateTo]]
* [[node]] // to access dom
* [[remove]]
* [[removeChild]]
* [[getAttribute]]
* [[translate]]
* [[rotate]]
* [[scale]]

#### Elements
Elements Instance is a virtual representation of collection of one or more vDom nodes. It is an API interface to interact with vDom nodes collection.
In addition with Element Instance methods, below methods are defined.

* [[forEach]]

#### Config
Below is the sample config object for creating Element.
```
                {
                  el:'rect',
                  attr:{
                      height:100,
                      width:100,
                      x:0,
                      y:0
                  },
                  styles:{
                    fill:'red' //if its Canvas renderer, then it will be canvas style attr 'fillStyle'
                  }
              }
```
###Selector
I2D supports simple css sectors.
```
eg..: .className, #Id, elementName
```

