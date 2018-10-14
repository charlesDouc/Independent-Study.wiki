
To be honest, nothing really changed in the Unity project this week. Although, lots of narrative decisions and level planning took place. Indeed, apart from the reorganization of the **Alpha Prototype** scene, I did not focus on scripting in the last few days. The reason for that is because I wanted to start building the world and the context that my final prototype will be living in. In addition, I hope that the next version, the **Beta Prototype**, starts using some final assets. 

I decided to orient the setting of the game to a futuristic-looking 80s. I think the esthetic of old labs and technologies would fit perfectly with what I had in mind for the scenery. Also, after testing the effect of the first prototype, I find colourful emission material to be efficient to discern the two realities. That’s why neon lights and signalization will, in addition, be an important aspect of the general style.

The first asset that I desired to work was the watch device, carried by the player himself. The pitch for the device is that it is connected biologically to the body, and enables the person attached to it to *feel* time itself like a sensorial sense. It’s by wearing the watch that the holder can stop time at any moment to *live* present.

![](https://charlesdoucet.com/wp-content/uploads/2018/10/specialWatch-1.jpg)

![](https://charlesdoucet.com/wp-content/uploads/2018/10/specialWatch-2.jpg)

Something important to point out at this point is that I don’t want UI elements to sit directly on the screen. In fact, I prefer having UI elements integrated in the game. That’s why the watch will not only show the state of time. By holding a key, the player will be able to look at the watch and see different features: 

* Main case for the clock itself (reacting to time state).
* Blinking red light to announce anomalies/danger coming.
* A second case to inform the player about his health.
* There are two needles under the watch to be connected to the body.  
* The strap has magnets to lock the watch on the wrist.

Now that I have a first iteration of the watch device, I can reflect its design to the rest of the lab it would have been constructed in.

Since I started creating 3D assets, I established a creation workflow for my models. I don’t want to end up with hundreds of **.blend** files (one for each object). I prefer having one file that will regroup one kind of object, for instance, standard wall elements. From there, I can export a specific object from the *Blender* scene in a **.FBX**. It’s easy from there to texture the element in *Substance Painter* and transfer everything in Unity after. 

I try to have the same mesh available in different textures. For example, a standard wall (2.5m X 3m) can be made from brick, concrete, metal, etc. It can also be a bottom wall or iteration of the same materials.
