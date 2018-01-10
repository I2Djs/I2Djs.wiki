API
---
#### i2d.SVGLayer(config)/CanvasLayer(config):
Creates SVG/Canvas layers respectively.
SVGLayer takes only container CSS [[selector|https://github.com/I2Djs/I2Djs/wiki/API-Reference#selector]] as an input, where as CanvasLayer takes additional [[Canvas Layer]] config object as an input parameter, and returns [[renderer|https://github.com/I2Djs/I2D/wiki/API-Reference#element]] instance.

SVG Layer
```Javascript
   var SVGLayer = i2d.SVGLayer('#containerId')
```
Canvas Layer
```javascript
   var canvasLayer = i2d.CanvasLayer('#containerId',config)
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
                  style:{
                    fill:'red' //if its Canvas renderer, then it will be canvas style attr 'fillStyle'
                  }
              })
```

#### renderer.createEls(dataArray, config)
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
#### renderer.fetchEl([[selector|https://github.com/I2Djs/I2Djs/wiki/API-Reference#selector]][,dataObject])
Fetches one node from parent. It takes simple CSS-[[selector|https://github.com/I2Djs/I2Djs/wiki/API-Reference#selector]] as a input and returns [[Element||https://github.com/I2Djs/I2D/wiki/API-Reference#element]] instance.
It also accepts data as an optional param. If specified, element binded with same dataObject will be retrieved. 
```Javascript
   var node = renderer.fetchEl(selector)
```
#### renderer.fetchEls([[selector|https://github.com/I2Djs/I2Djs/wiki/API-Reference#selector]][,dataArray])
Fetches nodes from parent. It takes simple CSS-[[selector|https://github.com/I2Djs/I2Djs/wiki/API-Reference#selector]] as a input and returns [[Elements|https://github.com/I2Djs/I2D/wiki/API-Reference#elements]] instance.
It also accepts dataArray as an optional param. If specified, elements binded with dataArray will be retrieved.
```Javascript
   var nodes = renderer.fetchEl(selector)
```
#### element.setAttr()
Sets attribute to the element. It takes either single key,value or an object with multiple key-value pairs.
```Javascript
   var nodes = element.setAttr(key,value);
```
#### element.setStyle()
Sets style to the element. It takes either single key,value pair or an object with multiple key-value pairs.
```Javascript
   var nodes = element.setStyle(key,value);
```
#### element.getAttr()
To fetch DOM attribute value. It takes attribute name input, gives value as an output.
```Javascript
   var value = element.getAttr(key);
```
#### element.getStyle()
To fetch DOM style value. It takes style property input, gives value as an output.
```Javascript
   var value = element.getStyle(key);
```
#### element.on(eventType,eventHndlr)
To attach event handlers on elements. More details [[on|https://github.com/I2Djs/I2Djs/wiki/Events#oneventtype-eventhandler]]
```Javascript
             element.on('click',function(data, event){ // if no data binded, then only event object.
                this //this refers to the element context.
             })
```

Join - Actions
---

#### element.join()
Join functionality lets you perform Datajoin between Data objects and Dom elements. It lets you defineEnter, exit, update actions for a given array. 
It returns a join handler, using which you can perform Push, Pop , remove operations. Every operation triggers corresponding actions.
 
<b> joinHndlr.Push(newDataArray) </b> It triggers Enter action

<b> joinHndlr.pop() </b>  It triggers exit action for the poped data object

<b> joinHndlr.remove(DataArray) </b>  It triggers exit action for the set of data nodes to be removed.


```Javascript
                #.join(data,'circle',{
                         joinCond:function(d){
                             return d.id;
                         },
                         action:{
                             enter: function(data){
                                 this.createEls(data.circle,{
                                          el:'circle',
                                          attr:{
                                                 cx:function(d){return d.id*10},
                                                 cy:function(d){return d.id*10},
                                                 r:5
                                          },
                                          style:{
                                                 fillStyle:'red'
                                          }
                                }); 
                             },
                             exit: function(nodes){
                                 nodes.circle.remove();
                             },
                             update: function(nodes) {
                                 //nodes.circle
                             }
                     }
                })
```

#### element.animateTo()
Api to perform transition from current state to targeted state. It accepts config object with multiple parameters.

* [[Duration]] - in milliseconds to perform the transition
* [[easy]] - easing the transition
* [[loop]] - Number of times animation should repeat.
* [[direction]] - you can invert the transition i.e.. from specified Target to current state.
* [[attr]] - Object with attribute key, value pairs.
* [[styles]] - Object with styles key, value pairs.
* [[end]] - call back function, will be called on completing the transition.

```Javascript
          circle.animateTo({
               duration : 1000,
               ease : 'easeInOutSin',
               loop : 10,
               direction : 'alternate'
               attr : {
                   r: 100
               },
               style : {
                   opacity: 0
               },
               end: function(){
                   this.remove();
               }
           })
```

#### element.node()
Api to fetch Dom node. Returns Dom object(SVG) and VDom node(Canvas).
```Javascript
   var node = element.node()
```

#### element.remove()
Api to remove current element from the parent element.
```Javascript
       element.remove()
```
#### element.removeChild()
Api to remove child from the parent element. Takes node instance as an argument.

```Javascript
       element.removeChild(elementChildInstance)
```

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

