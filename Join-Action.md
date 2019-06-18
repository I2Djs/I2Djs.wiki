Join-Action
---
I2D provides a unique way of performing a join between **data array** and **Elements**. Using **Join-Actions** one can define a set of actions **enter(New), exit(Obsolete), update** that needs to be performed on the given data set(Array).

  Join API returns an [handle](https://github.com/I2Djs/I2Djs/wiki/Join-Action/_edit#join-handle) to interact with the Data. Using handle one can **push** the new data or **pop** data or **remove** specific data/Data array, which internally triggers the respective actions. This mechanism boosts the application performance by avoiding unnecessary join executions.

### .join(dataArray, selector, joinActionObject);

#### #dataArray
 Data is specified as an array of values.
```javascript
var data = [{id:1, label: 'First'},{id:2, label: 'Second'},{id:3, label:'third'}]
```

#### #Selector
Selector is a valid CSS selector string - <b> (.)Class, (#)Id, NodeName </b>. It supports multiple selectors, comma separated, to perform join across DataArray and the individual selectors.
In the below-specified example, 2 joins take place. One between DataArray - 'circle' Elements and another one between DataArray - 'text' elements.

This approach helps in keeping the logic compact by eliminating redundant Join code.

#### #ActionsObject
ActionsObject is where actions <b>(Enter, Exit, update)</b> are defined along with Join clause(joinOn).

#### * JoinOn [optional]:
Access function to specify the joinKey. If not specified, join-by-index takes place. Once the join is performed, the below actions will be triggered in the following order - Enter, Exit, update.

Each below action method gets invoked with the composite object as an argument. The composite object will have 'Selector' properties with the respective data/NodeCollection.

#### * Enter [optional]:
Accepts function as a value. Composite Object with new data array for which corresponding elements are missing. New Data array has to be used with **createEls()** to create Elements and bind the data.

In the below example, Enter action creates new Circle and Text elements for the new Data.

#### * Exit [optional]:
Accepts function as a value. Composite Object with **Nodes collection** for which respective data is missing.
Node collection can be later used to perform respective actions.

In the below example: NodeCollection.circle will have obsolete circle elements for which data is missing.

#### * Update [optional]:
Accepts function as a value. Composite Object with final set of **Nodes collection** on which update has to be performed.


### Example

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
In the above example, we have a data array with 3 items uniquely identified by the id field. Using join() we are performing a join between data and circle element and between data and text (label) element. We have defined the actions that need to be performed on enter (new data), on exit (obsolete data) and on update(existing data) which will be triggered accordingly when doing a complete join. Below are the execution handlers that trigger the appropriate actions without performing the complete join.

### Join Handle:

Join API returns a handle to interact with the Data. Using handle one can **push** the new data or **pop** data or **remove** specific data/Data array, which internally triggers the respective actions. This mechanism boosts the application performance by avoiding unnecessary join executions.

#### #join():
Accepts Data Array and Performs complete join-actions.
```javascript
joinRef.join(data)
```

#### #push():
Accepts Data Value or array of values. New Data will be pushed into the data array and Enter action will be triggered for the new Dataset.

```javascript
joinRef.push({id:100}) // triggers enter action
```

#### #pop():
Pop data from the Data Array and triggers Exit action with the obsolete Nodes.

```javascript
joinRef.push({id:100}) // triggers enter action
```

#### #remove():
Accepts Data Value or array of values. Respective data will be removed from the Data array and Exit action will be triggered with obsolete Nodes.

```javascript
joinRef.remove([{id:50},{id:20}]) // removes 2 data elements from array, triggers exit action
```

#### #update():
Executes update action.

```javascript
joinRef.update()
```