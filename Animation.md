Animation
---

### .animateTo()
Api to perform transition from current state to target state. It accepts config object with multiple parameters.

#### * Duration [optional] -
   The number of milliseconds animation takes place to complete. Default is 0
#### * Ease [optional] - 
   The rate of the animation's change over time. Accepts the predefined values - <b> 'easeOutQuad', 'easeInQuad', 'easeInOutQuad', 'easeInCubic', 'easeOutCubic', 'easeInOutCubic', 'easeInSin', 'easeOutSin', 'easeInOutSin'
      'bounce', 'linear', 'elastic' </b> and custom. Defaults to 'linear'.
#### * Loop [optional] -
 The Number of times animation should repeat. Defaults to 1.
#### * Direction [optional] -
 Animation direction can be controlled based on the following values - <b>'normal'</b> (forward) , <b>'reverse'</b> (backward) and <b>'alternate'</b> (direction changes after every iteration)
#### * attr [optional] -
 The object to specify the target state of the attributes. Every attribute will be animated from the current state to the specified state in the specified duration. Object with attribute (key, value) pairs.
#### * Style [optional] -
The object to specify the target state of the Style properties. Every style property will be animated from the current state to the specified state in the specified duration. Object with attribute (key, value) pairs.
#### * end [optional] -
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

#### .animatePathTo()
API to perform Path Animations.

Examples:
* [Path Animator](https://i2djs.github.io/I2Djs/examples/canvas/pathAnimator.html)

#### .morphTo()
API to perform Path Morph.

Examples:
* [Path Morph Animator](https://i2djs.github.io/I2Djs/examples/canvas/pathMorph.html)

Animation-Chaining
----
#.sequenceChain()


#.parallelChain()
