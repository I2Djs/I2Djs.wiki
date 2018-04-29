<p align="center"> 
  <img src="https://avatars0.githubusercontent.com/u/33233302?s=400&u=5fce4d3bd8100ad7ea284d12b948e5f09444dd55&v=4">
</p>

Integrated-2D
----

Integrated-2D is a Javascript framework, for rendering 2D graphics on SVG and Canvas contexts. It's simple syntax and semantics lets you combine the power of Vector graphics and Bitmap to achieve complex visualisations easily.

For efficient rendering I2D creates elements called mini Virtual Doms, virtual representation of rendered graphics.

## Installing
Download source code from below links

* [i2d.js](https://raw.githubusercontent.com/I2djs/I2D/master/dist/i2d.js) 
* [i2d.min.js](https://raw.githubusercontent.com/I2djs/I2D/master/dist/i2d.min.js) 

### npm Installation
```
npm install i2djs
```

### To Begin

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

Resources
---
[API reference](https://github.com/I2djs/I2D/wiki/API-Reference)

### Support & Compatibility

It supports Universal Module Definition(UMD)(AMD,CommonJS and vanilla environments) , based on the environment it can be imported accordingly.
It is compatible with all modern browsers.

### Dependency
I2D is an standalone library, not dependent on any other library.