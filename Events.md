## .on(eventType, eventHandler)
Accepts eventType and eventHandler as an arguments. Eventhandler receives data object, if there is any data binded, and/or event object.

```Javascript
   element.on('click',function(data, event){ // if no data binded, then only event object.
                this //this refers to the element context.
             })
```

### SVG Events
SVGrenderer supports all events supported by the Dom.

### Canvas Events
CanvasRenderer as of now only supports only below mentioned events. Will extend to support other Dom based events.
#### Mouse events
* click - To handle click events
* dblclick  - To handle double click events
* mouseover  - To handle mouseover events
* mouseout  - To handle mouseout events
* mousemove  - To handle mousemove events
* mousedown  - To handle mousedown events
* mouseup - To handle mouseup events

