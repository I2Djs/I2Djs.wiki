## Layers API:
I2D provides API's to create contextual rendering instances for - **SVG**, **Canvas** & **WebGL**. Each layer API accepts respective configurations as specified below.

### SVG Layer
```Javascript
   var SVGLayer = i2d.SVGLayer('#containerId',SvgConfig)
```
SVGLayer API returns rendering instance of SVG context. It accepts containerID as an input along with config object. Please refer to SVGConfig object.

Refer to [[Svg-API|https://github.com/I2Djs/I2Djs/wiki/Svg-API-Reference]] for more Details.

### Canvas Layer
```javascript
   var canvasLayer = i2d.CanvasLayer('#containerId', contextAttrObject, eventsFlag, autoUpdateFlag);
```
CanvasLayer API returns rendering instance of Canvas-2D context. It accepts multiple parameters as specified below.
* containerId - CSS Id selector which uniquely identifies the Container in which Canvas element will be rendered.
* contextAttrObject -Canvas context attribute object, which will be passed to the getContext method.
* eventsFlag - Flag to enable/Disable events for the rendered layer.
* autoUpdateFlag - To disable auto rendering of VDom changes to DOM. Used only in special cases to improve rendering performance.

Refer [[Canvas-API|https://github.com/I2Djs/I2Djs/wiki/Canvas-API-Reference]] for more Details.

### WebGL Layer
```javascript
   var webglLayer = i2d.WebglLayer('#containerId', contextAttrObject, eventsFlag, autoUpdateFlag)
```
WebglLayer API returns rendering instance of WebGL-2D context.It accepts arguments same as CanvasLayer API, except for below one.
* contextAttrObject - WebGL context attribute object, which will be passed to the getContext method.

Refer [[Webgl-API|https://github.com/I2Djs/I2Djs/wiki/Webgl-API-Reference]] for more Details.

** Multiple layers of different contexts can be combined to build composite scenes. Layers will be stacked in the order of creation.

** For performance gain, I2d implements **mini Virtual Dom**. All the API interactions will be carried out on V-Dom, the same will be reflected in the Dom in the respective **FrameRefreshCycle**. VDoms also help in batching the reads and writes.