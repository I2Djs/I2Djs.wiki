API
---
## Layers:
I2D provides set of layer creation API's to create contextual instances for **SVG**, **Canvas** & **WebGL**. API accepts containerId and config as an input. Layer will be created under the provided Div #containerId.

Multiple layers of different contexts can be combined to build composite scenes. Layers will be arranged on top of each other in the creation order. I2d implements **mini Virtual Dom** for each layer. All the API interactions will be carried out on V-Dom, same will be reflected to the Dom in the respective **FrameRefreshCycle**.

#### SVG Layer
```Javascript
   var SVGLayer = i2d.SVGLayer('#containerId',SvgConfig)
```
#### Canvas Layer
```javascript
   var canvasLayer = i2d.CanvasLayer('#containerId',CanvasConfig)
```
#### WebGl Layer
```javascript
   var webglLayer = i2d.WebglLayer('#containerId', WebglConfig)
```
[[Selector|https://github.com/I2Djs/I2Djs/wiki/API-Reference#selector]] and [[Config|https://github.com/I2Djs/I2Djs/wiki/API-Reference#config]] as an input and returns [[renderer|https://github.com/I2Djs/I2D/wiki/API-Reference#element]] instance.

## Element Creation
#### #.createEl(Props): 
**createEl()** creates element of specified 'el' type with 'attr' attributes and 'style' properties. Please refer to the **components** for context based support.

Takes [[Props|https://github.com/I2Djs/I2D/wiki/API-Reference#Props]] as an input and returns [[Element|https://github.com/I2Djs/I2D/wiki/API-Reference#element]] instance.
```Javascript
   var node = renderer.createEl({
                  el:'rect',
                  attr:{
                      height:100,
                      width:100,
                      x:0,
                      y:0
                  },
                  style:{
                    fill:'red' //if its Canvas renderer, then it will be canvas style attr 'fillStyle'
                  },
                  bbox: Boolean // Canvas API special property, to turn ON/OFF bounding box computations
              })
```
Examples:
* [Canvas Shapes](https://i2djs.github.io/I2Djs/examples/canvas/shapes.html) 
* [SVG Shapes](https://i2djs.github.io/I2Djs/examples/svg/shapes.html)
* [WebGL Shapes](https://github.com/I2Djs/I2Djs/tree/gh-pages/examples/webGL)

#### #.createEls(dataArray, Props)
Creates elements, each for one data object, does not perform any join. Takes Config object, values can be access function which receives data object as argument ,index and returns [[Elements|https://github.com/I2Djs/I2D/wiki/API-Reference#elements]] instance.
```Javascript
   var data = [1,2,3]
   var node = renderer.createEls(data, {
                  el:'rect',
                  attr:{
                      height:100,
                      width:100,
                      x: function(d,i){return d*100},
                      y: function(d,i){return d*100}
                  },
                  style:{
                    fill:'red' //if its Canvas renderer, then it will be canvas style attr 'fillStyle'
                  }
              })
```
#### #.fetchEl([[selector|https://github.com/I2Djs/I2Djs/wiki/API-Reference#selector]][,dataObject])
Fetches one node from parent. It takes simple CSS-[[selector|https://github.com/I2Djs/I2Djs/wiki/API-Reference#selector]] as a input and returns [[Element||https://github.com/I2Djs/I2D/wiki/API-Reference#element]] instance.
It also accepts data as an optional param. If specified, element binded with same dataObject will be retrieved. 
```Javascript
   var node = renderer.fetchEl(selector)
```
#### #.fetchEls([[selector|https://github.com/I2Djs/I2Djs/wiki/API-Reference#selector]][,dataArray])
Fetches nodes from parent. It takes simple CSS-[[selector|https://github.com/I2Djs/I2Djs/wiki/API-Reference#selector]] as a input and returns [[Elements|https://github.com/I2Djs/I2D/wiki/API-Reference#elements]] instance.
It also accepts dataArray as an optional param. If specified, elements binded with dataArray will be retrieved.
```Javascript
   var nodes = renderer.fetchEl(selector)
```
#### #.setAttr()
Sets attribute to the element. It takes either single key,value or an object with multiple key-value pairs.
```Javascript
   var nodes = element.setAttr(key,value);
```
#### #.setStyle()
Sets style to the element. It takes either single key,value pair or an object with multiple key-value pairs.
```Javascript
   var nodes = element.setStyle(key,value);
```
#### #.getAttr()
To fetch DOM attribute value. It takes attribute name input, gives value as an output.
```Javascript
   var value = element.getAttr(key);
```
#### #.getStyle()
To fetch DOM style value. It takes style property input, gives value as an output.
```Javascript
   var value = element.getStyle(key);
```
#### #.on(eventType,eventHndlr)
To attach event handlers on elements. More details [[on|https://github.com/I2Djs/I2Djs/wiki/Events#oneventtype-eventhandler]]
```Javascript
             element.on('click',function(data, event){ // if no data binded, then only event object.
                this //this refers to the element context.
             })
```

#### #.node()
Api to fetch Dom node. Returns Dom object(SVG) and VDom node(Canvas).
```Javascript
   var node = element.node()
```

#### #.remove()
Api to remove current element from the parent element.
```Javascript
       element.remove()
```

#### #.removeChild()
Api to remove child from the parent element. Takes node instance as an argument.

```Javascript
       element.removeChild(elementChildInstance)
```
Objects
---

#### Element
Element Instance is a virtual representation of single vDom node. It is an API interface to interact with vDom node.
Element Instance has the following methodes defined.
* [[createEl|https://github.com/I2Djs/I2Djs/wiki/API-Reference#renderercreateelconfig]]
* [[createEls|https://github.com/I2Djs/I2Djs/wiki/API-Reference#renderercreateelsdataarray-config]]
* [[setAttr|https://github.com/I2Djs/I2Djs/wiki/API-Reference#elementsetattr]]
* [[setStyle|https://github.com/I2Djs/I2Djs/wiki/API-Reference#elementsetStyle]]
* [[fetchEl|https://github.com/I2Djs/I2Djs/wiki/API-Reference#rendererfetchelselector]]
* [[fetchEls|https://github.com/I2Djs/I2Djs/wiki/API-Reference#rendererfetchelsselector]]
* [[join|https://github.com/I2Djs/I2Djs/wiki/API-Reference#elementjoin]]
* [[on|https://github.com/I2Djs/I2Djs/wiki/Events#oneventtype-eventhandler]]
* [[animateTo|https://github.com/I2Djs/I2Djs/wiki/API-Reference#elementanimateto]]
* [[node|https://github.com/I2Djs/I2Djs/wiki/API-Reference#elementnode]] // to access dom
* [[remove|https://github.com/I2Djs/I2Djs/wiki/API-Reference#elementremove]]
* [[removeChild|https://github.com/I2Djs/I2Djs/wiki/API-Reference#elementremovechild]]
* [[getAttr|https://github.com/I2Djs/I2Djs/wiki/API-Reference#elementgetattr]]
* [[getStyle|https://github.com/I2Djs/I2Djs/wiki/API-Reference#elementgetstyle]]
* [[translate]]
* [[rotate]]
* [[scale]]

#### Elements
Elements Instance is a virtual representation of collection of one or more vDom nodes. It is an API interface to interact with vDom nodes collection.
In addition with Element Instance methods, below methods are defined.

* [[forEach]]

#### Props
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
                  style:{
                    fill:'red' //if its Canvas renderer, then it will be canvas style attr 'fillStyle'
                  }
              }
```
#### Selector
I2D supports simple css sectors.
```
eg..: .className, #Id, elementName
```

