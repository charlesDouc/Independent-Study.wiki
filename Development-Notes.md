Welcome to my development notes. Every week, I write down some thoughts about the process and evolution of the game. I sometimes will elaborate on codes and new solutions to deal with various problems. I’ll be noticing each good and bad decisions that were taken in the progression of the project.

Here’s a list of special topics that will occur during the game’s production :
* Prototypes
* [MMDA method](https://github.com/charlesDouc/Independent-Study/wiki/MDMA-Method)
* Useful Links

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