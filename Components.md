## Component Support

### SVG: 
I2D exposes all **native SVG capabilities** through its intuitive and easy to use APIs. I2d completely honors the **SVG Web Specifications**.
```Javascript
   var node = SVGLayerInstance.createEl({
                  el:'rect',
                  attr:{
                      height:100,
                      width:100,
                      x:0,
                      y:0
                  },
                  style:{
                    fill:'red',
                    stroke: 'green'
                  }
              })
```

### Canvas:
I2D Canvas has an internal pseudo-DOM implementation of almost all basic elements supported by SVG. It follows the **SVG specification** of Elements and their properties. However, **Styles are as per CANVAS specifications**.
It also provides pixel manipulation capabilities on images. Events have also been supported to create more interactive canvas visualizations.
```Javascript
   var node = CanvasLayerInstance.createEl({
                  el:'rect',
                  attr:{
                      height:100,
                      width:100,
                      x:0,
                      y:0
                  },
                  style:{
                    fillStyle:'red',
                    strokeStyle: 'green'
                  }
              })
```

### WebGL:
I2D WebGL also has an internal pseudo-DOM implementation of almost all basic elements supported by SVG. Pixel manipulation and events will be added in the future.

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