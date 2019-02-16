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

# Tutorial Stage // 02.06.19

The grey boxing continued this week. I focused on the *tutorial* part that I consider to be right before the real beginning of the game. The player would go quickly over a few rooms to understand the mechanics, right after getting the watch device. 

It will also be the path to access the *Relaxation Room* and where levels will start from. Working on this tutorial part also helps me to nailed down more responsive interactions, has stated last week for instance with the enhancement of the pick up mechanics. 

My goal, gameplay-wise, is to find a way to push players to switch between reality and the Interval, without having to put a timer on how much time you can stay in the interval. The second room in the tutorial is quite representative of this aspect. While there are platforms activating and deactivating quickly, you need to jump on them to reach the exit door. The thing is, while you can enter the Interval to get on a platform, the door is synchronized to be closed at the same time the platforms are activated. That way, the player needs to come back in reality to pass the exit door. It’s a simple trick, but I think it can be applied to much more complex situation in other levels.

![](https://charlesdoucet.com/wp-content/uploads/2019/02/tutorialStage.jpg)
![](https://charlesdoucet.com/wp-content/uploads/2019/02/stageTutorial_canon.jpg)

The same kind of trick is used for picking up objects. To create a platform by throwing in the air an object, you need to enter the interval while the object is in mid-air. Although, you can’t interact with the world (pushing buttons, hold objects) while you are in the Interval. Making it impossible to stay in that state since the game needs interactions in reality to go forward.

Another mechanic is the *surfing platform* which is a bit more complicated. Not that it’s rocket science to understand, but it’s more difficult to implement code-wise. The pitch is that if the player return to reality while standing on a platform (normally moving by force or through gravity) it will get the same velocity as the platform, creating the effect of surfing/moving with the platform. This idea can bring a lot of possible scenarios. In the tutorial, I integrated a sample projector for instance. If the player push a button, a platform is thrown. The player then needs to stop time, get on the platform, and return to reality to travel with the platform towards a higher platform.

While this idea sounds good on paper, I couldn’t find a way to properly integrate in the code, yet. I tried giving the velocity to the player directly through the rigidbody. It seems pretty simple and straightforward. However, Physics is not that easy in Unity. The engine has some issue with the transform of velocity on the player, primarily because there’s a character controller on the player object. This component cancels the rigidbody velocity when inputs are made. 

I’ve also tried with parenting. When the player is on a platform while being in the Interval, the Player object would then become a child of the platform object and move in relation to the platform’s position. Again, looks fine on paper, but parenting the player enable some weird effects. The directional inputs given by the user still mess up. The player will start to spin, and ends up in the air. Sometime, it will just fly away to infinity and beyond. 

That said, I didn’t want to pass too much time trying to find another solution. I decided to move on with other levels so I could get more work done. If I have an idea to implement the *surfing mechanic* in one of the first levels, I’ll rework the code and make it work.

# The Office Stage // 02.13.19

This week, I got back on paper to sketch down some level ideas. While I already have my gameplay theme for each of the 3 levels (clock perfect, lights/colours and sounds), I didn’t have the context quite right. I’m still using Little Town idea, that is, making experiment looks like you are doing everyday tasks. 

On that I brainstormed on each level purpose. I decided that the goal of those experimentations on the test subject (from the perspective of the lab) is to make them feel like a better citizen, or *how* they could be a better citizen with the device watch. This would make the watch device feels more like a future market product available to the general public. It will also aboard the theme of identity towards the test subject since, in this game, test subject should be representing an ordinary citizen. 

From there, I found some catch phrase that could be a focus for each level:

1. Be a boss (Clock perfect)
2. Be a hero (Lights and colours)
3. Be a star (Sounds)

Each of the levels is happening in a different building in Little Town (hub). For now, let’s concentrate on the first level, *Be a Boss*. In this level, everything is a question of timing. The challenge won’t be demanding, but the flow will be the main interest of this level. I want it to be fast paced. 

The events would take place in a typical office. The player would have a list of task to do:

* Go to a meeting
* Take a coffee and great with coworkers
* Go to your desk
* Pitch an idea
* Get a promotion (or get fired)

Basically this list of tasks would need to be complete inside an out of measure short time. That said, the player would have to navigate the office, mostly in the Interval, to access the tasks at the precise moment on the clock. 

Since all interactions seems to be having some sort of interactions with other NPC, let’s clarified that it is not the case. All other coworkers are mannequins. Everything is artificial. I imagine each interaction to get activated by pushing a button. Mannequins would then move, in a minimal way, like animatronic.

If the player gets to his objective under the right times, he would get a *promotion* when visiting the boss. If not he would get *fired* and receive a bad score for the experiment, given by the lab. Gameplay-wise, the player would need to use its environment to get to his objectives faster. I’m trying to make those objectives accessible in reality too, so the player can see easily the profit of using the watch device. For instance, while going to your desk, you need to pass a section of offices (in line and separate by doors). You can either traverse the area normally to get to your desk, or you can use props (chairs, plants, table) to make your way above the sea of offices, by creating platforms and by switching in the Interval.

I don’t know if that makes sense.

![](https://charlesdoucet.com/wp-content/uploads/2019/02/layout_paper_stage1.jpg)

Moving on, the layout of the level. I first sketched down a map of the area. The player begins in the hall, with his list of tasks well in view (it will be present in each room like current time). The hall has a big clock in the centre. The office has two main branches. One is where the player will find the meeting rooms and the employees’ room. On the other branch, it’s where all the offices are and where your desk is. At the back is the presentation room, where the pitch will be held. It’s a small theatre with PowerPoint projected. 

The boss office is on the second floor, but in the centre of the building. That said, each room has windows given to the boss office. I wanted to recreate some sort of prison esthetic, with an effect of the panopticon. That way the player would always sense to be seen by a higher presence. This a feature of this level, but it’s also there everywhere in the game. Technically, the player is observed by the lab all the time, as well as by nature each time he goes into the Interval. Of course all that won’t be felt promptly in the first stage. That’s why I decided to have the boss office overseeing what the player is doing, just to get a preview of one major theme used in the game.

The boss would also be a mannequin, I might change his position depending on where the player is in the office. That way, the player could look up and see through the office’s windows a shadowy figure, no matter where he stands in the office.

I know I know. This feels like a lot for one level. But I rather create an interesting level with context than an empty space with moving platforms and some puzzles. I now want to try to implement gameplay directly in Unity and see what happens. It will be a prototype after all! Some ideas might work like a charm, others might crash instantly. 

![](https://charlesdoucet.com/wp-content/uploads/2019/02/stage1_blockout.jpg)
![](https://charlesdoucet.com/wp-content/uploads/2019/02/stage1_presentionRoom1.jpg)
![](https://charlesdoucet.com/wp-content/uploads/2019/02/stage1_presentionRoom2.jpg)

The layout has already been transferred to Unity. Even the presentation has been already furnished. I hope to finish the level over the next week and have the layout of level 2 (*Be a Hero*) complete on paper and even put in blockout.

I’m a bit behind schedule now, because of the time I attributed to the theme of each level. But if I have the time, a wish list item for level 1, would be that if you are promoted, you’ll have time to get to your *daughter’s* dance show across the street. Making allusion to another catch phrase *Be a Better Father*. Of course, if you get fired, you can’t get there in time. Making you, a failure, in your attempts of becoming a better citizen. That’s a bit of a stretch to realize, but man, it would help in getting that utopia/dystopia feeling.