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

Join - Actions
---

#### #.join()
Join functionality lets you perform Datajoin between Data objects and Dom elements. It lets you defineEnter, exit, update actions for a given array. 
It returns a join handler, using which you can perform Push, Pop , remove operations. Every operation triggers corresponding actions.
 
```Javascript
                #.join(data,'circle',{
                         joinOn:function(d){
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
### Action Methods

<b> joinHndlr.Push(newDataArray) </b> It triggers Enter action

<b> joinHndlr.pop() </b>  It triggers exit action for the poped data object

<b> joinHndlr.remove(DataArray) </b>  It triggers exit action for the set of data nodes to be removed.

<b> joinHndlr.update(DataArray) </b>  It triggers update action for rest of the nodes.



Animation
---

## #.animateTo()
Api to perform transition from current state to target state. It accepts config object with multiple parameters.

### Duration [optional] -
   The number of milliseconds animation takes place to complete. Default is 0
### Ease [optional] - 
   The rate of the animation's change over time. Accepts the predefined values - <b> 'easeOutQuad', 'easeInQuad', 'easeInOutQuad', 'easeInCubic', 'easeOutCubic', 'easeInOutCubic', 'easeInSin', 'easeOutSin', 'easeInOutSin'
      'bounce', 'linear', 'elastic' </b> and custom. Defaults to 'linear'.
### Loop [optional] -
 The Number of times animation should repeat. Defaults to 1.
### Direction [optional] -
 Animation direction can be controlled based on the following values - <b>'normal'</b> (forward) , <b>'reverse'</b> (backward) and <b>'alternate'</b> (direction changes after every iteration)
### attr [optional] -
 The object to specify the target state of the attributes. Every attribute will be animated from the current state to the specified state in the specified duration. Object with attribute (key, value) pairs.
### Style [optional] -
The object to specify the target state of the Style properties. Every style property will be animated from the current state to the specified state in the specified duration. Object with attribute (key, value) pairs.
### end [optional] -
The specified function will be called on completion of the animation.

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

#### #.animatePathTo()
API to perform Path Animations.

Examples:
* [Path Animator](https://i2djs.github.io/I2Djs/examples/canvas/pathAnimator.html)

#### #.morphTo()
API to perform Path Morph.

Examples:
* [Path Morph Animator](https://i2djs.github.io/I2Djs/examples/canvas/pathMorph.html)

Animation-Chaining
----
#.sequenceChain()


#.parallelChain()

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

