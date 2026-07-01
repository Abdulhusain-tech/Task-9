

There are four types of transform property:
scale, skew, translate, rotate


1. Scale property:

transorm: scale(1)   // by default the value of scale is 1.
if we change 1 to 0.5 then its size becomes half from the previous size and if we change 1 to 2 then its size becomes double from the previous size.

without specifying in which direction we want to scale container, by default it scale in both direction.
if we specify scalex then it specifically scale on x axis, and same for y.

if we want to scale differently in both direction then we can give two values seperated by comma.
eg: transform: scale(1.5,2)   // in this our container will scale 1.5 on x-axis and 2 on y-axis.


2. Skew property:

transorm: skew(25deg)   // by default the value of skew is 0deg.
if we change it to 25deg then the container gets skew/tilted by 25 degree.

if we want to skew our container to both direction then we give it two values seperated by comma same as scale property.
eg: transform: skew(25deg, 50deg)    // it will get skewed in both the direction


3. Translate Property:

transorm: translate(20px)   // by default the value of translate is 0.
if we change it to 20px then the container gets shift by 20px from its base or say from its origin.

By default if we provide only one value then it only gets shift to the left position.

if we give two values then it gets shift by first value to left and second value from the top.
eg: tranform: translate(20px, 60px)    // it gets shift 20 px to left and 60 px from top of its parent container.

we can also give values in negative (-ve), if we give values in negative, then it gets shift outer to its parent container.
eg: tranform: translate(-20px, -60px)    // it gets shift -20 px to left, i.e. outwards from parent container and -60 px at top of its parent container.

it is not compulsary to write the values in only px values, we can also mention it in different units i.e. %, rem, vh, vw, etc.


4. Rotate property:

transorm: translate(20deg)   // by default the value of rotate is 0deg.
from the name only it suggests that by using this propety we can rotate our container by any degree.

in this property also, we can rotate our container in all 3 directions.



To change the origin of the box we have a property called as transform-origin. in that also we can declare what area we want as our origin of the boc.. By default center is origin of the container.
if we want to change origin from center to top left corner then we can simply write:  transform-origin: top left.
we can also change origin by any unit like px, %, rem, vh, vw, etc.


to make any transformation slowly and animated we can use property called as "transition".

in that property we have to declare time and effect.
eg: transition: 1s ease