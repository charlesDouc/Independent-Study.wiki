Welcome to my development notes. Every week, I write down some thoughts about the process and evolution of the game. I sometimes will elaborate on codes and new solutions to deal with various problems. I’ll be noticing each good and bad decisions that were taken in the progression of the project.

Here's a list of special topic that will occur during the development of the game:
* Prototypes
* [MMDA method](https://github.com/charlesDouc/Independent-Study/wiki/MDMA-Method)
* Useful Links

# Greyboxes // 09.16.18

For the first week of development, I focused on setting up the project in Unity. From downloading a bunch of useful assets (Standard Assests, Post Processing Profile, Shadergraph, Volumetric lighting) that will be used in the final game. 

I then started to implement some core mechanics that will be evolving in the next weeks. The goal was to set all the tools to be ready for experimentations. I don't want to look too much on the design (art) aspect of the game for now. I want to focus on establishing solid mechanics before thinking too much about narrative and art style. 

![](https://drive.google.com/file/d/16YGDTZQA6ba9DtMQU5UGpjNpeKiBnzX7/view?usp=sharing)
![](https://drive.google.com/file/d/1HIXL5_3zJk6PZH3Sx7D1FC7Pt_1HuHHf/view?usp=sharing)

To do so, I created a simple greybox scene in Unity, that will serve like an arena for testing different mechanics. I've used meshes from other project to serve as placeholders for future art work. A firs person camera view is also integrated from the standard assets. It will serve me as a template for future modifications over the player's controls. Since lighting will be playing an important role in the mechanics (switching reality), I decided that it was important to put in place some lights effects in the scene, with some volumetric lighting.

The next step I took after the creation of my greybox scene was the cretion of a UML diagram for my main mechanics. Of course, this serve only as an introduction map for main classes, but it helps to organize the development process. This UML will grow as the complexity of the project evolve.

![](https://drive.google.com/file/d/1w3-klHWnPjpf2cwX06ClsXpuK2A7xwUL/view?usp=sharing)

For now, it is possible two switch between two realities with a left click. The method to do so is quite simple. There's first a bool to check in which reality the player lies. For the visual aspect of switching, I created two different post processing profiles. One of the two is colourful and bloomy while the other is black and white and dark. It's a simple effect, but it will do for now and will help understand the two realities while testing. 

I've also included a first nav mesh for AI. Agents have been place on simple object (vases) and would stick on the premade map (esquiving other mesh and obstacles). They also only start to move towards the player when the stop reality is active. They stand still otherwise.

Now that I have a rough prototype, everything is in place to start building mechanics and try iterations. For next week, I'm going to work on developping mechanics more in depth. I have different idea to how I want to approach some aspect of the game. For example, I still don't know how I want my AI to move. Slowly towards the player? Or moving frame by frame in space? I've also not yet decided how I want the watch device to appear on screen. As a traditionnal watch on the wrist? Or more like a pocket watch in the hand (always visible)?

That's why from this moment, I'll began using the MMDA method for my commits. I'll have different branches, each testing something different. It would be easier for me to merge ideas and backtrack without any problems. A short description of how I'm introducing the MMMDA method can be found [here](). 

