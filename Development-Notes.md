Welcome to my development notes. Every week, I write down some thoughts about the process and evolution of the game. I sometimes will elaborate on codes and new solutions to deal with various problems. I’ll be noticing each good and bad decisions that were taken in the progression of the project.

Here’s a list of special topics that occur during the game’s production :
* [MMDA method](https://github.com/charlesDouc/Independent-Study/wiki/MDMA-Method)
* [Useful Links](https://github.com/charlesDouc/Independent-Study/wiki/Useful-Links)

The Fall 2018 dev notes have been moved here : 
* [Fall 2018 Dev Notes](https://github.com/charlesDouc/Independent-Study/wiki/Fall-2018-Development-Notes)

# Cleaning the Project // 01.06.19

This Holiday season, I took the time to let all my previous ideas from last semester to rest a bit, and rethink about them. The good news is, I’m still pretty confident with the way the project is going on. To help me be sure about all my decisions, design and technical wise, I decided to integrate into my WIKI a reference section.

The reference section will hold a bunch of resources that will solidify my research. Some of them are visual inspirations and other games, but I’ll also mark down any relevant readings that I crossed.

I got rid of the task schedule and the assets lists since I’m the only one working on the project. At this point, it’s more efficient writing down a list on paper and adding and checking elements. Completing those two sheets was unnecessary time consuming, since I never relied on them directly.

To begin this semester, I decided to get into a new and fresh Unity project to redo the global organization of the project. Nothing from *Little Town* or the *Alley Scene* has been lost, I just wanted to revisit the structure of my repository and my scene management.

I started to work on a new art style to make it easier in the future to create coherent assets. I began working on the revamp of the relaxation room only, since it's one of the most important scenes in the game (central point).

This week, I hope to find a definitive art style, plus integrating a new fps controller is also something I want to rework. From the beginning, I was using a slightly modified version of the first person controller provided by Unity. As suggest by a previous play tester, I want now to write my own controller before going further with more play testing session.

# Rough beginning // 01.16.19

This week was not a good one. While, yes, I achieved to modify the FPS controller (even if it’s not perfect yet), I struggled to make the project move forward. It seems like there’s a flaw in my creation workflow.

The working sessions on Interval can be summarized with two words: creating and deleting. There’s nothing more frustrating than allocating a lot of time to something for ultimately, no result.

This dead-end situation gave me plenty of stress, knowing that my schedule with other classes and office hours is pretty tight. Interval is high up there in my priority list, but I also have to deliver in my other courses and respect deadlines at work. 

It’s my last semester, my last sprint in an academic context, and I want Interval to be the most important and impressive project as the outcome of my CART progression. Although, during the previous weeks, I started to question if the task is realistic and mostly, if I have the skills to make it (in the scope that I first imagined). 

Because in truth, I’m not a 3D modeller. I just got an interest in learning how to model and texture stuff. I’m not a programmer. I didn’t follow any serious computation science class. I just, again, got an curiosity in developing software and learned by myself how to do it while taking basic lectures of math and physics. I’m not a writer, yet I try to build a narrative and a world without any knowledge on the subject, except from some readings and documentation. As for level design, I only have a handful of experimentations and a few generic books to guide me on what makes a good interaction between a game and players.

So when April 2019 is going to come in less than 3 months, how can I value my abilities without having a specific degree in any of my multidisciplinary area? Notably when, from previous experience, employers don’t want to hear that you don’t have a speciality because you like to get involve in everything.

I think that’s why Interval is so important to me and why I’m putting a lot of pressure on my shoulders to get the demo done. I desire the game to be a showcase on what I’m capable of doing. 

This note is getting long now and is turning more personal than I want it to be. Over the next week, I’ll try to concentrate on something else than the art style since it led me nowhere this time. Probably on building levels with placeholder meshes would be a good start.

# Changing the workflow // 01.23.19

This week, I decided to change my workflow and my approach to the creation of levels. I think I tried too much in getting answers and results without asking the questions first. 

Something was missing. A real objective maybe, or a concrete reason why the player should progress in a level. I started exploring different aspects of my game that would be coherent in the world, all to find interesting situations. So far, I ended too much time with moving objects around as a principal goal. While yes, this can work on one level, I don’t think I want the whole game to be about moving boxes. I decided to list down the features of each world (Interval and Reality). That’s when I found out that I can play on so many more levels than just stopping motion. 

One layer of possibilities is colours. I design the Interval to be only black and white and rather dark compared to the popping colours of the reality. I saw this effect even back at the Alpha Prototype and forgot about the potential of gameplay this aspect has.

Another one is the absence of sound. Since nothing is moving in the Interval, you shouldn’t be able to hear anything (except maybe for nature’s manifestations). Again, lots of possibilities here and it could be weird, for instance, if there’s a dialogue in reality that gets paused all the time by the player going into the Interval.

With the absence of sounds and colours, that means the player has a handicap of going into the Interval. The player becomes colour blind and deaf. Which is a big price to pay for stopping motion. 

One last idea that came out is events that occur only when the clock is pointing at a specific moment. Knowing that clock are omnipresent in the game and can be found in all rooms the player is standing in, I decided why not getting a mechanic out of it. If we can synchronize specific events to occur at a specific moment (each quarter of the clock for example), we can create some chain reaction puzzle/level. 

That said, with colour, sounds and clocks, I had my theme for the 3 levels I tried so hard to build in the past weeks. Of course, each level will also emphasize in the absence of motion, but I needed a reason to force the player to get out of the Interval, without having to put a lame time limit to stay in there. I want the Interval to appear like a non-consequence state, like what the fictional lab tries to make believe to its test subject. But at the same time, if everything can be achieved in the Interval with minimal effort in reality, I think the levels will not have any challenge or will not make the player feel satisfied with the use of the two dimensions.

Working on levels’ theme was part of my work this week, but I also wanted to have some fun in the world building, and to be more specific, on characters. I decided to go down that road primarily because I attended an interesting class (animation) about the fundamentals in what makes a good character. Basically, it needs to be thriving by clear intentions, clear objectives. Why would a character goes left instead of, right? I decided to put in practice the theory on my 3 main characters in Interval and what’s the synergy that linked them all together. 

So we have the Test-Subject (player/protagoniste), the CEO/Scientist (antagoniste) and Nature (symbolic). Each of these characters has effects and visions on each other. I illustrated this relation on a triangle showing the basic links between each of them. 

![](https://charlesdoucet.com/wp-content/uploads/2019/01/charactersRelation.jpg)

Let’s begin with the CEO/Scientific since he’s the reason why there is a story in the first place. Without him, there would have been no research, no Test-Subject, thus, no interactions with natures. Of course, that’s not the case. While studying the Interval, he encountered Nature’s forces and became fascinated by it. He tries to understand who’s pulling the string behind those manifestations and is, in a way, the incarnation of man’s curiosity. He seeks the power of Nature. Although, Nature is not that easily approachable. 

Indeed, Nature does not care about anyone who’s breaking her rules. Anyone entering the Interval is not respecting reality ground rules. She does not care who you are or what you are doing in the Interval, but she’ll come against anyone setting foot in this abstract reality. Nature is not *human* or *animal*. She’s just there. Making sure nobody is cheating, the establish rules of reality. That’s why Nature is dangerous for the CEO/Scientific. That’s why he needs a Test-Subject that can lure Nature while he’s leading the studies.

Because the Test-Subject, controlled by the player, is only there at first to try out the watch device and feel how it is to live in the *present*. He has no idea at the beginning that he’s only serving as a puppet for the CEO/Scientific. He became conscious of the situation only when Nature started to manifest her presence and began to pursue him. While he understands the danger linked to Nature, he also knows about the bad intentions that the CEO/Scientific has in mind for his research on Nature. That’s why, in a way, even if Nature is a danger for him, he tries to protect it from the hand of the CEO/Scientific. 

To summarize all that: 
* Test-Subject wants to stop CEO/Scientific and tries to protect Nature at the same time.
* CEO/Scientific is using Test-Subject as a lure to get closer to Nature.
* Nature is pursing Test-Subject and CEO/Scientific since both are breaking the rules by entering the Interval. 

![]()

Maybe this sounds complicated, but I hope not! I’m trying to get the narrative elements as simple as possible, knowing that I’m already evoking a complicated theme of time (it’s always a mess). I’m trying to get a new perspective on the matter without touching any of the time travel cliché.

That said, working on the characters also helped as a good starting point for the general art style. Knowing that, I’m not that good for modelling characters, we can forget about the realistic graphics (they can still have realistic lighting and effect tho). I’m at the moment experimenting in Blender in the creation of those characters and should have something to show on the subject next week. I’ll also present each character more in depth in the narrative section of the wiki once they are complete.

For now, I’m looking forward to having a load of materials, including at least one level, to present over next week. So far, so good.

# New Tools and Mechanics Review // 01.30.19

This week was productive on a lot of aspects. Let’s begin by talking about two new tools that helped me a lot into my grey boxing of scenes and levels. Unity sends me an email last week promoting two packages available in the software, **Pro Builder** and **Pro Grid**. Basically, they enable you to create meshes and edit them directly in the editor as well as snapping them easily on a grid. 

This is a big-time saver. Normally, even for basic shapes, I needed to pass in Blender before assembling stuff in Unity. Working with Pro Builder helps me grey boxing efficiently without worrying with Blender imports settings and proportions. The best thing about it is that, once a grey boxing is done, I can just export it to Blender and start adding details to the level over the basic meshes. 

That said, I started building levels using this tool and only focused on level design while doing it.

![](https://charlesdoucet.com/wp-content/uploads/2019/01/pro-grid-interval.jpg)

Getting back in the construction of actual gameplay, I polished the interactions/mechanics already coded. For instance, now, when the player is hovering an intractable object, there is a cursor animation to give feedback that you can do something with an object (pick up/pressed). 

The pickup mechanic has been enhanced. While holding, the object won’t pass through other colliders. This required me to rewrite the majority of the code, but it works pretty well now. If the object gets stuck behind an obstacle, it will always find its way back (quickly) to the initial pick up area position. 

I’m experimenting with different feelings for the fps controller. I’m trying to make it as responsive as possible, but also, as conceptual as possible. That said, I think the fps controller will be tweaked again for a couple of weeks, after behind test by players and put into more context. 

Finally, I put some time into the art style, because sometimes, I just have an idea that I need to try out. I’m pretty happy with my research on the subject this week. I developed a pair of glasses that would be worn by the CEO/Scientist character. The glasses have displays for lenses, giving me the ability to put and animate anything on them. 

![](https://charlesdoucet.com/wp-content/uploads/2019/01/glasses-interval.jpg)

The glasses are already in the Unity project, and well implemented with their materials. For now the displays are not interactive, but I will add a canvas on each of them so I could change their visual.

Working on the levels this week made me think of something. Do I want to create puzzles? This is something that I never really thought of. From the beginning, I have scenario ideas, mechanics, but now that I’m putting everything together, what do I want? I think this is a huge mistake on my part, for not prototyping my mechanics enough at the start of the project. 

Puzzles are challenging to make. You need to *catch* player’s attention and make him think. While I’m sure my mechanics can work for a puzzle game, I’m not sure if it’s the best avenue. I think I can implement some puzzle in the gameplay, but my inexistent experience in the matter would make it really difficult for me to develop a whole game (or even only 3 levels), making the development out of scope. 

That’s when the idea of speed came in. I want the game to feel nervous, swift. In the Interval, it should feel oppressing, not safe. That’s why I can go further on the idea of only puzzles. Although, I still need to make the objectives interesting for the players. I’ll continue to experience this week on the matter while continuing to work on the levels.