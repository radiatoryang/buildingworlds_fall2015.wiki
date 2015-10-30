### EXAMPLE: https://dl.dropboxusercontent.com/u/19887116/cityGeneratorLabDemo/cityGeneratorLabDemo.html

### lab summary

You will build a "city generator".

* A "City" will be made of "Streets"
* Each "Street" is made of 2 rows of buildings flanking it on left and right sides, made by a StreetMaker
* A StreetMaker will have a random __% chance of making buildings, or a random __% chance of making more StreetMakers
* Every StreetMaker will self-destruct after X steps, or if there is a building in its way

### SAVE OFTEN! there is technically a chance of this code potentially making a million buildings / freezing Unity (why?)

***

# make a "skyscraper" building model placeholder in Maya

* in Maya, make a Cube that is 5 x 5 x 5
* move the cube's pivot point to the CENTER OF ITS BOTTOM FACE (double-click on Move Tool button, click "Edit Pivot" in left sidebar)
* save in a Unity assets folder, bring into Unity
* IMPORTANT: put a Box Collider on your Maya model, save as a separate prefab

***

# prototype the StreetMaker

create a Sphere
* REMOVE the Sphere Collider component on the Sphere
* rename the Sphere to "StreetMaker"
* make it into a Prefab (drag it from Hierarchy tab into the Project tab)

translate the following pseudocode into C#, and put it on the sphere:

<pre>
Streetmaker.cs:

declare a private var, of type int, called stepCount, starting at 0
declare a public var, of type Transform, called streetMakerPrefab (+ assign Prefab in inspector)
declare a public var, of type Transform, called buildingPrefab (+ assign Prefab in inspector)

UPDATE:
// MOVEMENT: always move forward, relative to the direction I am facing
set [current position] equal to: [current position] + [current forward direction] * 5f

// BUILDING GENERATION: usually instantiate buildings, but sometimes instantiate StreetMakers perpendicular
declare a float called "randomNumber", set it equal to a random float between 0f and 1f

if "randomNumber" is less than 0.9f, then:
	declare a Transform variable called "leftBuilding", and set equal to instantiated clone of buildingPrefab at [current position + current left direction * 5f] with rotation of [current rotation]
	set "leftBuilding"s localScale to a new vector3 (1f, [random number between 1 and 5], 1f)
else:
	declare a Transform variable called "rightBuilding", and set equal to instantiated clone of buildingPrefab at [current position + current right direction * 5f] with rotation of [current rotation]
	set "rightBuilding"s localScale to new vector3 (1f, [random number between 1 and 5], 1f)
else:
	declare a float called "anotherRandom", set it equal to a random float between 0f and 1f
	if "anotherRandom" is less than 0.5f:
		... then instantiate a clone of streetMakerPrefab at [currentPosition] with an euler rotation (0, current Y euler angle - 90 degrees, 0)
	else:
		... then instantiate a clone of streetMakerPrefab at [currentPosition] with an euler rotation (0, current Y euler angle + 90 degrees, 0)

// SELF-DESTRUCTION: self-destruct this StreetMaker if it has made enough buildings OR there is a building in front of it
add 1 to "stepCount"
declare a var of type Ray called "forwardRay", set it equal to "new Ray( [current position], [current forward direction] )"
if ["stepCount" is greater than or equal to 15] OR [raycast with forwardRay for 5 units returns TRUE]
	... then destroy [this gameObject]
</pre>

* IMPORTANT: assign your prefab references! click on the Sphere, and assign "Streetmaker Prefab" to be the Sphere's prefab, and assign "Building Prefab" to be the building prefab you made before, with the Maya model
* TEST TEST TEST! make sure it works!

***

# tune the prototype
* randomize the maximum amount of steps allowed (replace the "10" near the end of the Update with a var you randomize in Start)
* tune the probability of creating more StreetMakers... what is too low, what is too high?
* randomize at least one aspect or variable?
* OPTIONAL: add a random chance to make 45 degree diagonal intersections instead of 90 degree intersections

***

# art / usability pass
* OPTIONAL: replace your placeholder model with something more detailed from Maya
* change all the default Unity colors, do NOT use default skybox and default Unity gray
* add a Text UI element to name your randomized city: for example, "New Robert City"
* add code to let us press [R] to regenerate a new city...

<pre>
SimpleRestart.cs

UPDATE
if user presses R on keyboard
	then load current scene again (hint: use Application.LoadLevel() and Application.loadedLevel !!!)
</pre>

* add a TextUI element that tells us we can press [R] to generate a new city