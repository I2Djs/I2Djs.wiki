## element.on(eventType, hndlr)
Accepts eventType and handler as an arguments.
```Javascript
   element.on('click',function(){
                this //this refers to the element context.
             })
```

### SVG Events
All the events supported by the Dom are being supported by this framework.

### Canvas Events
As of now only below events are being supported. Will extend to support other Dom based events.

#### Mouse events
* click
* dblclick
* mouseover
* mouseout
* mousemove
* mousedown
* mouseup