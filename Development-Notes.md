Welcome to my development notes. Every week, I write down some thoughts about the process and evolution of the game. I sometimes will elaborate on codes and new solutions to deal with various problems. I’ll be noticing each good and bad decisions that were taken in the progression of the project.

Here’s a list of special topics that occur during the game’s production :
* [Prototypes](https://github.com/charlesDouc/Independent-Study/wiki/Prototypes)
* [MMDA method](https://github.com/charlesDouc/Independent-Study/wiki/MDMA-Method)
* [Useful Links](https://github.com/charlesDouc/Independent-Study/wiki/Useful-Links)

The Fall 2018 dev notes have been moved here : 
* [Fall 2018 Dev Notes](https://github.com/charlesDouc/Independent-Study/wiki/Fall-2018-Development-Notes)

# Rough prototype // 09.16.18

For the first week of development, I focused on setting up the project in Unity. From downloading a bunch of useful assets (Standard Assets, Post Processing Profile, Shader graph, volumetric lighting) that will be employed in the final game. 

I then started to implement some core mechanics that will be evolving in the next weeks. The goal was to set all the tools to be ready for experimentations. I don’t want to look too much on the design aspect of the game for now. I desire to focus on establishing solid mechanics before thinking too much about narrative and art style. 


![](https://charlesdoucet.com/wp-content/uploads/2018/09/greybox-light.jpg)
![](https://charlesdoucet.com/wp-content/uploads/2018/09/greybox-dark.jpg)

To do so, I created a simple grey box scene in Unity, that will behave as an arena for testing different mechanics. I’ve used meshes from other projects to operate as placeholders for foreseen art work. A first person camera view is also integrated from the standard assets. It will serve me as a template for future modifications over the player’s controls. Since lighting will be playing an important role in the mechanics (switching reality), I decided that it was crucial to put in place some lamp effects on the scene, with some volumetric lighting.

The next step I took after the creation of my grey box scene was the assembly of a UML diagram for my main mechanics. Of course, this serve only as an introduction map for dominant classes, but it helps to organize the development process. This UML will grow as the complexity of the project evolve.

![](https://charlesdoucet.com/wp-content/uploads/2018/09/uml-basic.jpg)

For now, it is possible two switches between two realities with a left click. The method to do so is quite simple. There’s first a bool to check which materiality the player is standing in. For the visual aspect of switching, I created two different post-processing profiles. One of the two is colourful and bloom while the other is black and white and dark. It’s a basic effect, but it will do for now and will help understand the two realities while testing. 

I’ve also included a first nav mesh for AI. Agents have been placed on a simple object (vases) and would stick on the premade map (dodging models and obstacles). They, in addition, only begin to move towards the player when the stop reality is active. They don’t travel otherwise.

Now that I have a rough prototype, everything is in place to start building mechanics and try iterations. For the next week, I’m going to work on developing mechanics more in depth. I have different ideas of how I want to approach some game aspects. For example, I still don’t know how I wish my AI to move. Slowly towards the player? Or shifting frame by frame in space? I’ve also not yet decided how I desire the clock device to appear on screen. As a traditional watch on the wrist? Or more like a pocket watch in the hand (always visible)?

That’s why as at this moment, I’ll begin using the MMDA method for my commits. I’ll have several branches, each testing something different. It would be easier for me to merge ideas and backtrack without any problems. A short description of how I’m introducing the MMMDA method can be found [here](https://github.com/charlesDouc/Independent-Study/wiki/MDMA-Method).

# In preparation for the first prototype // 09.23.18

This week, I mainly work on designing new aspect for the gameplays and the mechanics of the game. They're still a *work in progress* statue, so I won't talk too much about them here. Check out the GDD for more updated information about them. I'll focus more this week on the preparation for the first prototype and what I added in the current project state.

I first added a simple counter that works in the back-end to record how much time the user stays in the stopped reality. The counter is reset once the player returns into normal time. This system will help in the future to trigger elements to become more chaotic depending on how much time the stopped reality is used. For now, you can't really see the effect of this counter, but it will appear in the console. 

The biggest integration this week was time. Since it's playing an important role into the game, I needed a good time reference that would be present in all scenes. I also knew that I desire clocks to be important props in the scenery of my game. I'm not planning on putting UI elements on the front end of the screen like many popular games. I'm opting to have a more integrated UI inside the game itself so it don't break the immersion. 

![](https://charlesdoucet.com/wp-content/uploads/2018/09/clock-testing.jpg)

That said I created a first testing clock model. I'm still not sure although if I want the needle to be actual 3D models or 2D textures that will be handle by a specific shader. For now, I tested with 3D needles that are living in the scene's space. One choice or the other will reside on the same time system anyway.

Building a clock system in Unity was more complecating then I thought, but it was an interesting challenge. For me, it was important that the function to calculate time was individual and public. I didn't want every clock in the same scene to calculate time simulteanasly. 

Creating a *clock* counter was fairly easy. We just need to use the build in function **Time.DeltaTime** in Unity to calculate seconds. Each 60 second, restart the counter and add one minute (to another float variable). Every 60 minutes, add an hour and so on. 

The main challenge was to visualize that time on a clock. Since I don't want to use digital clock (for esthetic reason), I needed to convert my data on a standard 12 hours process. In other words, I had to take time information and represent it with angles on a 360 degrees. 

After doing some math I succeed to have a working clock in game with the correct angles for each seconds, minutes and hours. It can sounds easy to do at first, but I didn't want my minutes and hours needles to jump value dratisticly. I wanted them to always move slowy depending on their proper timing. This code bellow is my equation I integrated to solve the problem. 

```csharp
    // For Clocks (angles on a 360 degree)
	hourAngle = ((seconds/60f + minutes)/60f + hour) * 30f;
	minuteAngle = (seconds/60f + minutes) * 6f;
	secondAngle = seconds * 6f;
```

Of course, the time stop when the player decides to do so. That means every clock in the scene will stop working at the same time. For the future, I want animations to go on on those clocks, to show the consequences to stay to long in the stopped reality.

As I said earlier, the working clock in the scene works for now with actual 3D model for the needles. Integrating their new angles was straight forward, but needed a bit of management since they are child of a bigger object. I will try in the future using shader, so I can have more interesting animation to go on.

```csharp
    // Change angle of needles (3D models)
	m_hourNeedle.localRotation = Quaternion.Euler(0, 0f, m_angleHour);
	m_minuteNeedle.localRotation = Quaternion.Euler(0, 0f, m_angleMinute);
	m_secondNeedle.localRotation = Quaternion.Euler(0, 0f, m_angleSecond);
```

For next week, I'll be going away from the greybox scene. I'll begin working on a prototype level that will be easier to test for an external viewer and player. Next week, I'll have my first feedback from others so I can continue after working on the actual final scene. The first prototype won't have an artistic value to it, it will still be raw and just the mechanics. 

The AI is still in development and should be ready for the first prototype. I also have too many questions about the look of the special watch that the player will wear.

# The Alpha Prototype // 09.30.18

This week marks the release of the alpha prototype. A first version that has for goal to reflect the base mechanics of the game. No art style has been integrated to this prototype, only working mechanics inside a greybox scene. This development notes focus on new systems and production challenges that had been integrated in the game. Click [here](https://github.com/charlesDouc/Independent-Study/wiki/Prototypes) for more information about the prototype itself and the play testing sessions.

![](https://charlesdoucet.com/wp-content/uploads/2018/10/alpha-prototype-fromUnity.jpg)

Lots of new systems and scripts were written this week. First of all, it’s important to mention that the whole project moved into a new render pipeline. Indeed, since the shader graph tool is compatible since last month with the new High Definition Render Pipeline (HDRP), I had no excuses not to try the new HD system. 

The transition was relatively smooth. Although, many Unity’s based systems needed some adaptation. Of course all materials needed to be changed in HDRP. The Post-Processing is no more an asset to import in the project. You need now to integrate the new Post-Process Stack from the package manager. All the lighting works differently now and general settings must be passed by a volume systems (Skybox, fog, baking...)

After a little time of adaptation, the project was ready to move forward. Already, I was able to see a huge difference in quality from the basic render system to the HDRP.  

This week I’ve also found a nice mechanic that can become a core element in the game. Indeed, I found that the AI elements weren’t unique if it was a place everywhere. I then started thinking on diverse new mechanics that I can add to the game. I often end up with complex mechanics that would have required lots of explanation to prove their credibility in the context of the game.

I found what I want while developing a simple pick up script. The player can throw objects, then stop time. The object would stay in the air. Its sound simple and elegant. I found the effect satisfying and applied it to the game.

![ALT TEXT](https://media.giphy.com/media/fnlSAm0cLC4otek6yD/giphy.gif)

One problem although it was that once time stopped, the velocity of thrown objects was equal to *Vector 3(0,0,0)*. That said, when time restarted, the object was only falling down, due to the normal force of gravity. I needed to create two simple functions (that would apply to any pickable object) so objects can remember their past velocities before time stopped. 

```csharp
	/* --- Where m_rb = gameObject.GetComponent<Rigidbody>(); ---*/
    public void catchVelocity() {
		// Catch current velocity of the object
		if (m_rb != null)
			m_currentVelocity = m_rb.velocity;
	}

	public void returnVelocity() {
		// Return the correct velocity to the object
		if (m_rb != null)
			m_rb.velocity = m_currentVelocity;
	}
```

With this system, the object will remember the velocity given by the throwing force or other sources. I’ve also decided that stopped object can’t be picked up and moved. It makes more sense since no motion is allowed unless the player itself. Moving objects in the stopped reality will only be possible through AI interaction (strongly linked with narrative elements). On the same topic, player can’t stop time while holding an object.

I’ve also integrated a rotating system by dragging right mouse if the player is holding a pickable object. That way, it’s easier to manage the orientation when an object is thrown. 

For the other objects in the scene that are moving, I decided to fake their physics. This is due to past projects and recommendations that when you can fake physics, you must fake physics. The subject is finicky and even if Unity has solid physics systems, it’s sometimes hard to get what you want. I have more control over objects’ properties when I code every movement and motions.

# The Context Rooms 10.07.18

This week, I did come back working on the alpha prototype. Something was missing for my play testers. Context. Even if I didn’t want to focus on art style and design aspects, I felt like I needed to include some context area where mechanics would make sense. That way it would be more playful and interesting for my play testers. 

![](https://charlesdoucet.com/wp-content/uploads/2018/10/context-room-button.jpg)

So, by still using cubes inside Unity, I created diverse rooms that can reflect mechanics in unique ways. Players would need to cross each room and I estimated the time of completion to be approximately 5 to 10 min. I found this scale of time more credible for collecting important data from players’ experience. 

This evolution of the prototype also gave me the chance to develop new systems like triggers and respawning. Indeed, from past experience, I use trigger collider quite often. Although, I wanted this time to have one efficient script that would handle all the triggers. I used to have many code sheets for each individual trigger in a scene (which is counterproductive). 

This time, the trigger script is populated by different public bools, each representing a specific function (respawn, kill, checkpoint, etc). It’s then easier to specify the role of each triggers by selecting the correct bool in the inspector directly. Each bool is then managed by **OnTriggerEnter()**, where the script filters every bool until it finds what function it needs to interact with the object. 

The rooms themselves introduced some neat idea. For instance, the second room requires players to grab a platform, and throw it in the air, then stop time after climb on it and jump to the other side. Another idea that came up was to have a lot of falling objects, that the player could stop to naviguate directly on the objects to find a way out. 

The result of those rooms proved to me that even without AI, a simple time stopping mechanic can bring a lot of unique gameplay scenarios. Of course, once AI will merge in the next prototype, everything will feel different. 

![](https://charlesdoucet.com/wp-content/uploads/2018/10/discord-screenshot.jpg)

This week also marked the creation of a Discord server, dedicated to people who want to play test the game. It can be a really good platform for me to post updates on prototypes, find bugs and mostly, interact directly with players who experienced the game/prototype. I hope that I’ll be able to create a really small community of core play testers that would give me honest and specific opinion on the development of the game. If that’s the case, it can help me a lot in my research and documentation to make the game more coherent and playful.

# Time for narrative 10.14.18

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

Of course, I developed some narrative aspects for the final prototype. Everything new can be found [this](https://github.com/charlesDouc/Independent-Study/wiki/Story-and-Gameplay) page.

# World Building // 10.21.18

This week, I mainly work on asset creation and world building. I defined a method to construct my levels and scenes in Unity. It’s the first time I’m building a world on this scale, so I had to find a method that would be efficient and productive. I decided to go with the snapping tool and using my standard walls (2.5m X 3m). 

![](https://charlesdoucet.com/wp-content/uploads/2018/10/alley-scene-preparation.jpg)
![](https://charlesdoucet.com/wp-content/uploads/2018/10/alley-scene-building.jpg)

The first scene, I decided to build, was the *Dark alley*, the first scene of the game. The player would navigate in a dirty and claustrophobic alley to get in the research lab. The place is unusual for a research lab, and the architecture is contrasting. This scene requires a lot of details and technic, but it’s a good start point to achieve an efficient building method. 

For now, the *Dark alley* scene has more than a dozen unique models, sketched in *Blender* and textured in *Substance*. I’m also working with shader graph in Unity to reach some effects like water puddles on the floor. Here’s a quick list of new 3D models:

* Alley Stairs 
* Antenna
* Electric Pole
* Garage Door
* Lamps
* Metal Door
* Roof and Corners
* Windows
* Fire Exit Stairs

Again, this week I did not focus on the mechanics. I think I really needed to start my assets and I know that my main scripts for the mechanics are written and functional. 

The second big aspect of this week's progress goes into the world lore and narrative elements. I started writing about the different component living in a fictional context. I created a fake company named *Chronos Technologies*, responsible for the creation of the watch. They are primarily studying the effect of time and the stopped reality that I now call, the *interval* (easier to say and more symbolic).

Of course, creating a company requires me to also create an image for that company. After numerous iterations and feedback, I finally end up with a final logo. I needed that logo to be easily redoubled in 3D and could also use neon. The final look of the logo also let me animate the lights to create a passing time effect (in the *hourglass*).

![](https://charlesdoucet.com/wp-content/uploads/2018/10/chronosLogoConstruction.jpg)

The name *Chronos* comes, of course, from the Greek Mythology. Chronos was the god of Time and Destiny. It fits exactly the focus researches of the centre.

# Details // 10.28.18

This week again, I focused on the design aspect and the world building. I decided to add details to the alley scene before going on with the rest of the game. I know that this single phase is probably the most detailed environment that will be in the final prototype. The majority of the other scenes will be taking places inside the research lab.

I spent some time rethinking the layout of the alley scene. Where do I want the research centre? At first, it was supposed to be discrete and emerge between other simple buildings. Although, I find having the research lab centred down the alley road to have more impact. While the player needs to walk some distance to get inside it, you always see it on the screen and the design of the building with its lights and concrete material contrasts with the general atmosphere of the sene. 

Talking about the Chronos building, I integrated an animated version of the logo inside the scene. The animation is coded in C#, and do not come from Blender directly. In fact, the animation is simply a switch of materials on separate game objects. I wanted the animation to work with neon lights (emission materials). It replicates the movement of an hourglass. The *sand* seems to flow from the top to the bottom section of the clock. Once all the sand moved down, the hour glass rotates, and repeat its loop animation. 

![](https://charlesdoucet.com/wp-content/uploads/2018/10/alleyScene-update.jpg)
![](https://charlesdoucet.com/wp-content/uploads/2018/10/Chronos-logo-inGame.jpg)

A major improvement that happened in my world building workflow is the use of external resources for generic materials. I used to do them myself in *Substance Painter* (for bricks, asphalt, concrete, etc.). Although, it required me a lot of time to produce them and I wasn’t satisfied with their end results.

That’s why, from a colleague’s suggestion, I started using the materials available on *[Poliigon](https://www.poliigon.com)*. With a freelancer subscription, it gives me access to many HD materials for commercial usage. Of course, all the unique meshes that I create in Blender are still textured by me in Substance. Most of the *Poliigon* materials are applied for standard objects (walls, pavement, ground, etc.). Each material comes with a high map, which is good for adding dimensions and relief to the scene. 

Now, I started adding water puddles to the scene with reflection and all. But it started to act a buggy. I decided at this point that I passed enough time on the alley scene and that my workflow for building levels was now well established. 

That said, even if the alley scene is still missing details, I’m going forward with the actual **Beta Prototype**. This prototype will be a part of the final prototype. I want to introduce to my player some of the puzzles and gameplay that will be kept for the last version. I’ll try to have this prototype ready as soon as possible (even if some props are missing). 

I think the world I’m trying to illustrate have more and more context. I think it’s time to return into the coding and start building playable levels and puzzles.  

# Lights problems // 11.04.18

This week was a struggle. I began to work on the interior levels (inside the lab), but I wanted to decide the type lighting of those scenes before starting building them. The thing is, lighting in Unity is kind of my “bête noire” of the software (with animations). I’ve always been confused with the baking process and the light probes for instance.

Lucky for me, my recent subscription to Unity, provided access to complete classes on different topics. I jumped in the two hours complete tour of lighting to get my difficulties out the way. While the class was useful and quite interesting, the main problem when I got back into my project, is that I use the high-definition render pipeline. Like skyboxes, post processing and shaders, lights and probes are also managed differently in HDRP.  

This means that all the stuff I learned, needed to be converted into a new workflow, that doesn’t have a lot of documentation on it (since HDRP is still in preview). I struggled a lot with the reflection probe and bake lights that don’t look good. 

After too many tests, I decided to go on with a mixed setup. While some lights are emissive and baked, other lights in the scene will be in real time (spotlights and point lights). Many objects are also baked for the reflection probes, but not for light maps. This working process also helps me build stuff faster and gives a preview on how it’s going to look like, since it’s not always baking in the background (even in low details).

Working with real-time lighting won’t be much of a problem for my game. I don’t think the configuration will affect the performance of the game on the long shot. Maybe if I have more complicated meshes and more detailed environment, I’ll provide more places for baked lights, but for now, real-time will be more productive and should not interfere with the general performance of the game. 

I feel this week I past too much time on the question. In the end, I’m a bit irritated by the lighting system in Unity. I need to focus more, for now on, on the **Beta Prototype**, to deliver it in less than two weeks.

# Level Design // 11.25.18

I combined this week notes with the last two weeks since they are all talking about the same subject. Levels (or gameplay). At first I wanted the test subject to complete different rooms, puzzles. By passing a room, the player would be granted a score (on 100%) depending on its performance. This can be calculated by speed, reflexes, errors and missteps. After a series of room, creating a stage, the player will be taking back to a waiting room. I’ll talk later about this specific room, but for now, what’s important to remember, is that if you failed a stage (below the passing score) you need to retake, or leave the lab (end of the game). 

By this notion, I decided not to include death into my game. The reason is that it doesn’t fit the context. Why the lab would set up death threat in their test? They don’t want to scare their subjects (yet). Also, as mentioned in the narratives, the real purpose of research for the lab is the study of the supernatural effect in the interval (manifestation of nature). Again, why the lab would try to kill you before you access to the point where nature begins to appear. That said, the passing score was an idea to integrate a failing aspect, while letting the player alive. The score would be visible in every room, via old dial panels. It will go up and down in real time so the player can always look up on how they are doing. 

The waiting room would be the place between stages. The player will find in that room information about the next stage, a computer where he can register how he is feeling and in the centre an apple. The fruit can be eaten or not. The point of having an apple is to monitor nature forces coming closer to the player. Since it would be the only pure natural object in the scene, it would be affected by supernatural forces first. The more stages the player completely, the more corrupted the apple becomes. This also explains the purpose of the passing score. If the score is too low, the player’s interaction with the Interval wouldn’t be powerful enough to get nature attention. That’s why a passing score is important to the research of the lab, to be sure that nature will manifest at one point. 

![](https://charlesdoucet.com/wp-content/uploads/2018/12/original-level.jpg)

While all that sounds good on paper, the application of it was different. After many iterations of building something, then immediately throw it away, I found the progress aspect of the game to be uninteresting. It felt too much like a Portal game, with different mechanics. You’re in a lab, testing a device and pass multiple rooms with different challenges. It wasn’t weird and unique enough. 

Then, I suddenly got inspired by listening to the music of Alon Mor, [Presudeos](https://www.youtube.com/watch?v=RiJMwKdFJTI), and got a vision of dystopia. The mysterious sounds that merge and fall like water in the song made me put more chaos in the navigation through the lab.

That’s when the idea of Little Town came to life. A hub that gets modified between stages. It would be a small representation of a fake town where puzzles will occur in “common day life” scenarios. The relaxation room would still be there and would act as the entrance to the town. The village itself will consist of only one main street, proposing a perfect American dream vision. It would have the same fake feel as a theme park like Disney, and I like that. I’ve always found fascinating how those magic places are mainly made of facades, but no ones really see behind it. I think it fits perfectly in the context of my lab.

![](https://charlesdoucet.com/wp-content/uploads/2018/12/little-town.png)

The existence of Little Town is also a perfect excuse to integrate some mannequins. Since everything about that place is fake and far from natural, mannequins would not appear to be out of context. Then, later in the game, I can make those mannequins come to live with the supernatural force that hunts the player. I think it gives me the possibility to make some creepy and intense moment, while staying out of the horror scope. 

The town will also have multiple ads panel, where I can display player score and the current time in the scene. I picture a town hall at the end of the street, with a tower clock overlooking the village. Other special buildings would include a theatre, a market, a bank and multiple other apartments. Depending on the current stage player is doing, the access to those buildings would change as for the objective you need to complete.

An example scenario would be the *Mail Stage*, where different boxes would stand in the middle of the street. On each box, a name would be marked and correspond to an apartment’s occupant. The player would have to deliver the boxes under an impossible limit of time (forcing him to use the watch device to stop the time). The trick is, you need to ring at each door and wait until the door opens to successfully deliver the package. Plus, not everyone will open the door immediately (players would be able to hear footsteps inside, approaching the door). That said, the player would need to synchronize himself on the package delivery and the moment the occupants’ door open.

I think that’s all about the rethinking of the level design and progress. I’ll try to give some life to Little Town over the next week, and complete the relaxation room as well.

# Fall 2018, That's a Wrap // 12.02.18

This week, I focused on integrating elements in Little Town. Most of the work was made in Blender, since I needed to create a lot of 3D assets and tracing their specific UVs. The scene is also now lighted up with street lights. You can also find ring buttons beside each apartment door present in the scene. A glowing fake moon is also standing in the sky.

I placed for now some generic materials on the buildings (mostly bricks), but I find it cheap. The general look of the main street is still too bland for me. I think it’s nice to have access to Poliigon’s textures, but I need to find a more unique art style. Since I’m alone in the development of the game, most of my meshes are made quickly to improve the production’s progress.

![](https://charlesdoucet.com/wp-content/uploads/2018/12/little-town-lit.jpg)
![](https://charlesdoucet.com/wp-content/uploads/2018/12/relaxation-room.png)

That said, my 3D models end up looking blocky and sharp on their corner. Which is fine by me, knowing that I’m not an experienced 3D artist (only one year since my introduction on the topic). I think I can exploit this aesthetic and assume it 100% when it comes to the texturing. If my meshes are flat and simple, my textures should feel the same. I find it odd to have some high resolution and photorealistic maps put on forms with no details to them. Anyway, I will experiment on the matter during the holiday.

The relaxation room has been updated as well. There’s now an exit door, where the player will be able to exit the lab, and at the same time, finish his current game (roll credit). Why should you stay in the lab if you’re not comfortable with the lab’s experiments? There’s also a huge map on a wall where the plan of Little Town will stand on. A mirror was also put there to give the impression of being observed. The apple sits on a pedestrian looking like the Chronos Technologies logo.      

Now that the fall semester is over, I think it's important to list down some important aspects that need to be answered next Winter.

### To do list for next Winter (Not in priority)

* **Sound design**— Including music, ambient and voices (if needed). We’ll see what’s possible to do during the short time of production. 
* **Building levels**— I plan to have 3 distinct stages counting the *Mail* one detailed in last week’s note.
* **Polish mechanics**— Some scripts need to be revised. Also, I think about writing a unique fps controller, not using the Unity Standard Asset one.
* **Get some attention**— This one is easier said than done, but needs to be tried. I need to start publishing articles on the game and reach an audience.

### Holiday list (Needs to be done before next semester)

* **Original Art Style**—Revisit some textures and find a way to give more personality to the visual aspect of the game.
* **Reorganized the project**— The asset folder needs to be reorganized. Also, I need to ask myself if the HDRP is still relevant for my project and not just another layer of complexity.
* **Reorganized the wiki**— Documentation of this project is crucial, but some aspect of it doesn’t work. For instance, the assets lists became obsolete due to the exponential number of creation that was made on the go. Same for the schedule, it would be useful in a team project, but in a solo project, it becomes inefficient compared to the good and old paper list. I’ll also add a *reference* section to list down inspirations and readings relevant to the production.

### Wishlist (What would be awesome to have)

* **A solid intro**— I have in mind a great introduction for the game before the player starts to do the levels (lab entrance, getting the watch, lab history ride).
* **Voice acting**— Because why not? 
* **Adapting environment**—Depending on the player’s score for instance, the lab could reward him or punish him in some ways (mainly around the relaxation room).
* **Splash Screen**— Underrated in many games, I think it would be cool to integrate the unity logo in the game context at the launch of the app.

That’s it for now. I will integrate a dev notes for what happened during the holidays, but as for the fall 2018 production, it’s a wrap. 