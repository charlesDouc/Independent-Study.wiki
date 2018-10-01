Welcome to my development notes. Every week, I write down some thoughts about the process and evolution of the game. I sometimes will elaborate on codes and new solutions to deal with various problems. I’ll be noticing each good and bad decisions that were taken in the progression of the project.

Here’s a list of special topics that will occur during the game’s production :
* Prototypes
* [MMDA method](https://github.com/charlesDouc/Independent-Study/wiki/MDMA-Method)
* [Useful Links](https://github.com/charlesDouc/Independent-Study/wiki/Useful-Links)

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

![](https://charlesdoucet.com/wp-content/uploads/2018/09/alpha-prototype-entry-visual.jpg)

![ALT TEXT](https://charlesdoucet.com/wp-content/uploads/2018/09/trowing-mechanic-testing-velocity-1.gif)

fc