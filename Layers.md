## Layers:
I2D provides a set of layer creation API's to create contextual instances for **SVG**, **Canvas** & **WebGL**. API accepts containerId and config as an input. A layer will be created under the provided Div #containerId.

Multiple layers of different contexts can be combined to build composite scenes. Layers will be arranged on top of each other in the creation order. I2d implements **mini Virtual Dom** for each layer. All the API interactions will be carried out on V-Dom, the same will be reflected in the Dom in the respective **FrameRefreshCycle**.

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

## Destroy
**#.destroy()** method destroys the layer instance by removing the respective Layer DOM along with the removal of mini V-Dom from the V-Dom pool.
```javascript
canvasLayerInstance.destroy()
```

[[Selector|https://github.com/I2Djs/I2Djs/wiki/API-Reference#selector]] and [[Config|https://github.com/I2Djs/I2Djs/wiki/API-Reference#config]] as an input and returns [[renderer|https://github.com/I2Djs/I2D/wiki/API-Reference#element]] instance.