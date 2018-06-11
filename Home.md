I2Djs
----
Resources
---
* [Layers API](https://github.com/I2djs/I2D/wiki/Layers)
* [Elements API](https://github.com/I2djs/I2D/wiki/API-Reference)
* [Animation API ](https://github.com/I2djs/I2D/wiki/Animation)
* [Events API](https://github.com/I2djs/I2D/wiki/Events)
* [Path API](https://github.com/I2djs/I2D/wiki/Path)
* [WebGL-Shaders API](https://github.com/I2djs/I2D/wiki/WebGL-Shaders)

Examples:
---
## CANVAS 
* [Omg Particles ](https://i2djs.github.io/I2Djs/examples/canvas/mouseEvent2.html)
* [Tentacles](https://i2djs.github.io/I2Djs/examples/svg/mouseEvent.html)
* [30000 particle Distortion](https://i2djs.github.io/I2Djs/examples/canvas/distortion2.html)

## SVG 
* [Omg Particles ](https://i2djs.github.io/I2Djs/examples/svg/mouseEvent2.html)
* [Tentacles](https://i2djs.github.io/I2Djs/examples/svg/mouseEvent.html)
* [5000 particle Distortion](https://i2djs.github.io/I2Djs/examples/svg/distortion2.html)

## WebGL
* [Tentacles](https://i2djs.github.io/I2Djs/examples/webGL/mouseEvent.html)
* [I2D Animation](https://i2djs.github.io/I2Djs/examples/webGL/I2dAnimation.html)
* [100000 particle Distortion](https://i2djs.github.io/I2Djs/examples/webGL/distortion2.html)

## To Begin

#### Layer Creation
Lets create SVG Layer using below api. It accepts container ID as an input, gives renderer instance as an output. After the below step, we should see SVG element inside the provided container.

##### SVG Layer
```javascript
var layerRenderer = i2d.SVGLayer('#containerId', Config)
```

##### Canvas Layer
```javascript
var layerRenderer = i2d.CanvasLayer('#containerId', Config)
```

WebGL layer
```javascript
var layerRenderer = i2d.WebglLayer('#containerId', Config)
```

```
Note :- We can create many layers. Every layer internally will be represented as a mini Virtual Dom (For efficient rendering)
```

#### Create Shape
Lets use renderer instance to create shapes, animate attributes.. etc.
```javascript
  layerRenderer.createEl({
                  el:'rect',
                  attr:{
                      //Attributes goes here
                      height:100,
                      width:100,
                      x:0,
                      y:0
                  },
                  style:{
                    //Styles goes here
                    fill:'red' //if its Canvas renderer, then it will be canvas style attr 'fillStyle'
                  }
              })
```
##### WebGL Node creation
```javascript
  // Rects Group - shaderType: 'rects'
  var RectsGroup = layerRenderer.createEl(
                      el: 'group',
                      shaderType: 'rects'
                   )
      // Only rect Elements can be appended to RectsGroup
      RectsGroup.createEl({
                  el:'rect',
                  attr:{
                      //Attributes goes here
                      height:100,
                      width:100,
                      x:0,
                      y:0
                  },
                  style:{
                    fill:'red'
                  }
              })
```
#### Animate Shape
Attribute Animation can be performed easily using animateTo api
```javascript
rect.animateTo({
               duration : 1000,
               ease : 'easeInOutSin',
               loop : 10,
               direction : 'alternate'
               attr : {
                   width: 200
               },
               style : {
                   opacity: 0
               },
               end: function(){
                   this.remove();
               }
           })
```


### Support & Compatibility

It supports Universal Module Definition(UMD)(AMD,CommonJS and vanilla environments) , based on the environment it can be imported accordingly.
It is compatible with all modern browsers.