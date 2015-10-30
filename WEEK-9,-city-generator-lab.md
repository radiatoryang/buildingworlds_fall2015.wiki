### lab summary

You will build a "city generator".

* A "City" will be made of "Streets"
* Each "Street" is made of 2 rows of buildings flanking it on left and right sides, made by a StreetMaker
* A StreetMaker will have a random __% chance of making buildings, or a random __% chance of making more StreetMakers
* Every StreetMaker will self-destruct after X steps, or if it touches a building

# SAVE OFTEN! there is technically a chance of this code causing an infinite loop / freezing Unity (why?)

***

# make a "skyscraper" model placeholder in Maya

* in Maya, make a Cube that is 5 x 5 x 5
* move the cube's pivot point to the CENTER OF ITS BOTTOM FACE (double-click on Move Tool button, click "Edit Pivot" in left sidebar)
* save in a Unity assets folder, bring into Unity
* IMPORTANT: put a Box Collider on your Maya model, save as a separate prefab

***

# prototype the StreetMaker

create a Sphere
* put a Rigidbody on it, set Rigidbody to Kinematic
* set Sphere Collider to be a trigger
* make it into a Prefab

translate the following pseudocode into C#, and put it on the sphere:

<pre>
Streetmaker.cs:

declare a private var, of type int, called stepCount, starting at 0
declare a public var, of type Transform, called streetMakerPrefab (+ assign in inspector)
declare a public var, of type Transform, called buildingPrefab (+ assign in inspector)

UPDATE:
declare a float called "randomNumber", set it equal to a random float between 0f and 1f

set [current position] equal to: [current position] + [current forward direction] * 5f

if "randomNumber" is less than 0.98f, then:
	instantiate a clone of buildingPrefab at [current position + current left direction * 5f] with rotation of [current rotation]
	set that clone's localScale to (1f, [random number between 1 and 3], 1f)
	instantiate a clone of buildingPrefab at [current position + current right direction * 5f] with rotation of [current rotation]
	set that clone's localScale to (1f, [random number between 1 and 3], 1f)
else:
	declare a float called "anotherRandom", set it equal to a random float between 0f and 1f
	if "anotherRandom" is less than 0.5f:
		instantiate a clone of streetMakerPrefab at [currentPosition] with [current rotation + 90 degrees left on Y axis]
	else:
		instantiate a clone of streetMakerPrefab at [currentPosition] with [current rotation + 90 degrees right on Y axis]

add 1 to "stepCount"
if "stepCount" is greater than or equal to 25
	destroy [this gameObject]

END UPDATE!

ON TRIGGER ENTER:
destroy [this gameObject] (this happens when StreetMaker runs into a building)
</pre>

* IMPORTANT: assign your prefab references! click on the Sphere, and assign "Streetmaker Prefab" to be the Sphere's prefab, and assign "Building Prefab" to be the building prefab you made before, with the Maya model
* TEST TEST TEST! make sure it works!

***

# tune the prototype
* randomize the maximum amount of steps allowed (replace the "10" near the end of the Update with a var you randomize in Start)
* randomize at least one other variable
* OPTIONAL: add a random chance to make 45 degree diagonal intersections instead of 90 degree intersections

# art / usability pass
* change all the default Unity colors, do NOT use default skybox and default Unity gray
* add a Text UI element to name your randomized city: for example, "New Robert City"
* add code to let us press [R] to regenerate a new city...

<pre>
Restart.cs

UPDATE
if player presses R on keyboard
	then load current scene again (hint: use Application.LoadLevel() and Application.loadedLevel !!!)
</pre>

* add a TextUI element that tells us we can press [R] to generate a new city