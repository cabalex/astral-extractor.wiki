![Intro image](https://i.imgur.com/2gpd6yt.png)

The editor can be a bit daunting to use at first glance, as Astral Chain cases have a *lot* of features. Hopefully this should help!

## Loading your first file
When you first load into [the editor](https://cabalex.github.io/astral-extractor/quest-editor/), you'll see two buttons on the sidebar: Upload a quest .DAT file, and create one from scratch.
* Drag and drop a single quest .DAT file to load it, or click it to open the file picker.
* Alternatively, you can upload quest.pkz, to see all the cases easily. Their case names will also show up here.
  * Left click to open a case from the PKZ selector, or right click to download an individual .DAT file.
* "Create one from scratch" coming soon!

## Basic UI and terms
On the top, you'll find:

* **Help / Credits [? icon]** - Find additional help and credits to the libraries and resources used.
* **Report Issue [medicine icon]** - Report a bug on the repository's issues page.
* **EXPORT TO DAT FILE** - Export your current case to a .DAT quest file, saving all your changes. If you're making mods, this will repack it to a useable .DAT you can then put in the romfs/quest/ folder of your LayeredFS mod.
* **Area selector** - Selects the area to be visualized on the map. __This does not modify the case loaded, and does not change the area that File 12 cases load from__. It's purely for visualization.
* **Zoom in/out**
* **X/Y position** - Shows the X and Y position of the mouse cursor on the map. **May not be 100% accurate depending on your window size.**

On the sidebar, once you've loaded a .DAT file, there are a number of different categories you can edit. One by one:

## EmSets and the Map

**Ems** are what the game calls enemies, but they're really any object that's placed for the quest: chests, barrels, chimeras, no-entry walls, etc. These "Ems" are placed into what are called "EmSets", which the game loads collectively. These "EmSets" have in-game Japanese names, which are listed in the header. You can also add an Em to a set by pressing the plus button. [EmSet creation coming soon].

You can also copy the list of Ems by clicking the "copy CSV" and "copy JSON" buttons, which will copy the lists to your clipboard in their selective formats.

Enemies, chimeras, and Legions (emXXXX) will be represented on the map with a rectangle (i.e. the red case icon). Other objects, such as chests, walls, etc. will be represented on the map with a diamond (i.e. the objective marker icon). The objects' secondary positions (listed as the "L" variant in the game) are represented with a circle (i.e. the blue case icon). You can select an individual Em by clicking on them from the sidebar, or clicking on their icon on the map. This will open the Em context menu. You can also right click to view some quick actions.

In this context menu, you can then edit each property about the object.
* **Basic** - A simplified view of the Em.
* **Advanced** - The raw parameters listed for each object. This view is useful if your parameter isn't listed in the "Basic" tab, but may be harder to understand.

## Task Editor
![Task editor image](https://i.imgur.com/LJXesbX.png)
Under the Tasks tab, you'll find the **Task Editor**. "Tasks" are the logic the game runs in each quest to progress the story, spawn enemies, run timers, play cutscenes... really, tasks can do almost everything in the game world. But as such, they're very complex. 

On the left, you'll see the Task List, with the Japanese task names shown. Next to each task name are two quick action buttons:
* **WorkInAdvanced** (The clock icon) - Toggle if the task "works in advance", or if it immediately runs when the quest is called. If this is disabled, it won't run by itself; it must be triggered from another task.
* **TaskEnable** (the check/cross) - Toggle if the task is "enabled", which mainly serves the same purpose as WorkInAdvanced.

Below the tasks, you'll see:
* **Quest Flags** - These flags are specific to each quest, and you can use up to 64 different flags in one quest. EXEC 12 can set these flags. They'll have a Japanese name.
* **Save Flags** - These flags are what triggers the "SAVING" prompt inside quests, where you'll start in a quest when reloading the game, and you can use up to 64 different save flags in one quest. EXEC 49 can set these save flags. They'll also have a Japanese name.
   * The 64 flags are always present in both Quest Flags and Save Flags, just with a default name (QuestFlag01, QuestFlag02, etc). You can still use them in your quests!

## Astral Chain Tasks 101

Tasks are made up of LineLists, which themselves are made up of Commands. When the quest is loaded, LineList 0 of every task will be run (unless that task does not `WorkInAdvanced`).

Each task, when called, is looped indefinitely until the task is unloaded, or another LineList is called (see EXEC 2). Multiple quests and LineLists within quests can be running at a single time.

Tasks are made up of two command types:
* "IF" commands - Blocks that check a certain parameter is true, such as "Did cutscene XXXX play?", "are there <= 0 Ems left alive in this EmSet?", "Has this flag been set to true?", etc.
* "EXEC" commands - Blocks that run a certain command that affects the game, such as "Wait X seconds", "Load EmSet #XX",  "Set flag X to true", etc. It can even do crucial things such as "Load the file result screen" or "Load quest XXXX in environment XXX", and much more!

These two command types make up all of the commands that the game can run. I won't go over every command in the game, but some crucial ones are:
* **IF 11) If Hash [hash] [==] [Hash value 1] or [Hash value 2]** - Checks to see if the value of the hash is a certain value. **IMPORTANT: THIS IS USED FOR CHECKING STORY PROGRESSION!** The main progression hash is `F154745`. In the values, `7B7AD42F` means a null value, e.g. if the values are "`1472FB4C` or `7B7AD42F`", it's the same as only having `1472FB4C`. Hopefully a cleaner UI for this coming soon?
* **EXEC 2) Execute [next LineList in sequence] / Execute [LineList #] [number]** - Executes the next LineList in sequence, stopping the current LineList from running. **This can go across tasks, and even outside the quest itself!** When specifying an "Execute LineList #", these can go outside of the current task as well (e.g. LineList #3 in a task with only tasks #0, #1, and #2 will load LineList #0 of the next task).
* **EXEC 5) Load GroupNo [number] (setMax [false])** - Loads an EmSet by its GroupNo (the number next to the Ems in the set). I still don't know what setMax does. :thinking:
* **EXEC 20) Set counter at Hash [Hash] to [Value] (counter type [number])** - Changes a counter's value by its hash. **IMPORTANT: THIS IS USED FOR PROGRESSING STORY PROGRESSION!** Counter type 0 will increment the counter regardless of the value inputted, while counter type 1 will set it to a specific value. Again, the main progression hash is `F154745`.

### An example of a Quest in action
Let's take R1-1, or `quest2c01.dat`, as an example (since it's the simplest). Names have been translated to English for simplicity.

![task 0](https://i.imgur.com/FOlYAOy.png)
![task 1](https://i.imgur.com/iOnOytx.png)
![task 2](https://i.imgur.com/VfIlb9o.png)

Here's the first few tasks. All these are really saying are:
* Load EmSet 0, 1, and 2.
* Execute the next LineList in sequence (end this task's linelists).

![task 3](https://i.imgur.com/YdO28FB.png)

Here's where stuff gets interesting:
* LineList 0
  * Repeatedly check if the player is in the first Area of GroupNo 0 (check the "Areas" tab). This is the trigger in the game world that will trigger everything after it.
  * Once this succeeds, load EmSet groups #6 and #9.
  * Then, execute LineList 1.
* LineList 1
  * Repeatedly check if player is in Area #5 of GroupNo 0 (see above)
  * Once this succeeds, load groups #5 and #7, increment hash `58C347E4` (the hash used for this specific case's progression)
  * Then, execute LineList 2.
* LineList 2
  * Are all the enemies in EmSet groups #6 and #9 defeated?
  * If so, wait 3 seconds, then call LineList 3.
* LineList 3
  * Increment the case progression hash.
  * Load EmSet groups #11 and #12.
  * Execute the next LineList (end this task's linelists).

![task 4](https://i.imgur.com/YxQLrRj.png)

* LineList 0
  * Are all the enemies in EmSet group #11 defeated?
  * If so, execute LineList 1.
* LineList 1
  * Wait 3 seconds.
  * Then, load EmSet groups #15 and #5.
  * Increment the case progression hash.
  * Then, execute the next LineList (end this task's linelists).

![task 5](https://i.imgur.com/ZGLI68G.png)

This is mostly the same as Task #3, with some notable exceptions.
* EXEC 35 is currently unknown in purpose.
* EXEC 46 removes the "pin" from the map, and with cases, shows the case result screen. In non-File 12 cases, most cases trigger EXEC 45, which triggers the case start animation as well.

This case also has a gold slime:

![task 6](https://i.imgur.com/7AGdMzQ.png)

Since all tasks are loaded at once, this doesn't need to be called from somewhere else. (EXEC 2's wording can be a bit confusing)
* Is the player in Area #0 of Area group #5?
* If so, load EmSet groups #26 and #28.

***Now, notice how the game doesn't check in the tasks to see if the case counter was incremented, or if any flags were set.*** So, technically, if you could sequence break and get to the last area of the case, you could skip the rest of it, right?

As it turns out... **yes!** ([Sequence breaking](https://twitter.com/Cabalex4/status/1434395748838281219) - [Then, having the case end prematurely afterward](https://twitter.com/Cabalex4/status/1434395972050702341))

And that is how you find a sequence break in the game! Sadly, sequence breaks in the real game are few and far in between, but give it a shot and try to find a few!

### Unknown IFs/EXECs?
If a Task has an IF or an EXEC that isn't in the database, it will show up with "Unknown IF XX" or "Unknown EXEC XX". **Tasks with UNKNOWN IF/EXEC blocks will not be saved!** Hopefully you should not run into these very often, but keep this in mind when editing.

Note that some are marked UNKNOWN, but are not "Unknown IF" and "Unknown EXEC" (e.g. EXEC 35). These have been deliberately added but their purpose is unknown; they will save properly.

# Troubleshooting / FAQ
## "This Em/Area isn't referenced in any Task"
This means that the extractor couldn't find any mention of this object in the Task List. This can be for a variety of reasons:
* The object is loaded by other means, like through a cutscene.
* The object is mentioned in a Command type that is not recognized by the parser.
* The extractor can't find the object. This sometimes happens with large projects, or ones that you've modified.
* The object is just unused.
## The Task Editor doesn't show up, just a grey screen
This has to do with how I load the block editor- for some reason, it loads improperly and doesn't display. The only fix I have for this is to **reload the page and try again**, though I am looking into solutions for this problem.
## Miscellaneous
* **Page Google Translate (chrome) is supported in full.** Right click the page and click "Translate to English". It'll only translate the parts in Japanese, so you don't have to worry about it translating everything on the page.
* **X, Y, and Z is determined differently from programs like Blender.** X and Y are the horizontal axes, while Z is the vertical axis.
* **Determining the Z position (vertical height) of Ems can be tricky.** In the future I would like to add height maps for easier placement, but for now it's just trial and error in terms of placement if you're making something from scratch.
* **Thank you for using my Astral Extractor!** It's been a passion project of mine for a long time, and I'm glad someone other than me is finally using it, haha. Enjoy it, and report anything you find that is amiss. Happy modding/exploring!


#### Need more help? [Contact me on Discord `cabalex#1538`](https://discordapp.com/users/226534507883397120/)