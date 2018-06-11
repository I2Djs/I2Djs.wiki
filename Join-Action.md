Join-Action
---
I2D provides a unique way for performing join between **data array** and **Elements**. Using **Join-Actions** one can define a set of actions **(enter, exit, update)** that needs to be performed on the given data set(Array). Whenever data is added, removed or updated the respective join action will be triggered. This mechanism boosts the application performance by avoiding unnecessary join executions.

```javascript
var data = [{id:1, label: 'First'},{id:2, label: 'Second'},{id:3, label:'third'}]


var joinRef = renderer.join(data,'circle,text',{
                         joinOn:function(d){
                             return d.id;
                         },
                         action:{
                             enter: function(data){
                                 this.createEls(data.circle,{
                                          el:'circle',
                                          attr:{
                                                 x:function(d){return d.id*10},
                                                 y:function(d){return d.id*10},
                                                 r:5
                                          },
                                          style:{
                                                 fill:'green'
                                          }
                                });
                                this.createEls(data.text,{
                                          el:'text',
                                          attr:{
                                                 x:function(d){return d.id*10},
                                                 y:function(d){return d.id*10 + 20},
                                                 text: function(d) { return d.label }
                                          },
                                          style:{
                                                 fill: 'black',
                                                 text-anchor: 'middle'
                                          }
                                });


                             },
                             exit: function(nodes){
                                 nodes.circle.remove();
                                 nodes.text.remove();
                             },
                             update: function(nodes) {
                                 nodes.circle.setStyle('fill', 'red');
                                 nodes.text.text('fill', function(d){
                                    return d.label;
                                 });

                             }
                     }
                })
```
In the above example, we have a data array with 3 items uniquely identified by id field. Using join() we are performing join between data and circle element and between data and text (label) element. We have defined the actions that need to be performed on enter (new data), on exit (obsolete data) and on update(existing data) which will be triggered accordingly when doing a complete join. Below are the execution handlers that trigger the appropriate actions without performing the complete join.

```javascript
/*********** Join operations *******************/
joinRef.join(data) // Performs complete join and triggers appropriate actions

joinRef.push({id:100}) // triggers enter action
joinRef.pop() // removes last element, triggers exit action
joinRef.remove([{id:50},{id:20}]) // removes 2 data elements from array, triggers exit action
joinRef.update() //executes update action on the remaining data elements
```