<pre>
// human controlled dancer pseudocode
// suggested workflow: paste this into a C# script, translate line by line

// outside Update, declare a Vector3 called "targetPosition", initialized at (0,0,0)

// then, inside Update:

// DETECT HORIZONTAL MOUSE MOVEMENT
// declare a float "targetX", initialize to targetPosition's X
// add [current mouse X axis value] to existing targetX
// clamp targetX between -5f and 5f using Mathf.Clamp() (google how to use it)

// DETECT VERTICAL MOUSE MOVEMENT
// declare a float "targetZ", initialize to targetPosition's Z
// add [current mouse Y axis value] to existing targetZ
// clamp targetZ between -5f and 5f using Mathf.Clamp() (google how to use it)

// ACTUALLY MOVE THE OBJECT NOW
// set targetPosition equal to (targetX, 0, targetZ)
// move current transform's position 10% of the way towards targetPosition
// HINT: the formula looks like: [position] += ([destination] - [position])*0.1f;  
// HINT: fill-in [position] and [destination] with your own variables... what are they?

// TEST YOUR SCRIPT TO MAKE SURE IT WORKS
// when it works, tune it and personalize it:
// - make the movement framerate-independent?
// - halve the mouse sensitivity?
// - double the allowed movement range?
// - make it move twice as fast?
</pre>