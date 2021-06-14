**Quests are the game's way of tracking what the player does throughout the game, and allowing certain things to happen should some requirements be met.** Cases are a subset of quests; some quests are tied to story or area progression. The data for cases are located in the quest/ directory, inside quest.pkz. Each quest is a dat file, and follows the format of `questXXXX.dat`. However, externally they are referred to by `qXXXX`.

The complete list of cases is documented [here](https://docs.google.com/spreadsheets/d/1qTOnFUdTfPtXfizpqoj2IbcLhTCJWRiF9MI3N8wiP3U/edit?usp=sharing), but in general:
|Prefix|Purpose|
|-|-
|q0XXX|Additional area triggers/dynamic elements (gold slimes, axe walls, shops)
|q1XXX|Main area progression (main story)
|q2XXX|Red Cases
|q3XXX|Blue Cases
|q6XXX|Astral Plane Cases [all Red Cases]
|qCXXX|Training / Miscellaneous

Inside each quest .DAT are 14 files, either BXM (binary XML) or CSV (Comma-separated values). Note that not all files are used in all cases, hence why some files are 0 bytes in size. XXXX is always equal to the filename's quest ID (questXXXX.dat)

|File|Type|Purpose
|-|-|-
|QuestData.bxm|BXM|Holds data, flags, and tasks the game must execute during the quest. Must always be defined.
|EnemySet.bxm|BXM|Defines "waves" of enemies, NPCs, or any other objects the game needs for the quest. Must always be defined.
|BezierData.bxm|BXM|Bezier camera data for when the camera forcibly "pans" to certain areas. Must always be defined.
|TalkScript_XXXX.bxm|BXM|The main script the game references for text boxes.
|TalkScript_speech_XXXX.bxm|BXM|Small speech bubbles seen when looking at an NPC (NOT text boxes)
|SubtitleInfo_XXXX.csv|CSV|Extra triggers when showing scripts (e.g. adding to counters, showing the comm animation, etc).
|TalkCondition_XXXX.csv|CSV|Conditions for when scripts should be shown (e.g. checking counters, scenarios, etc)
|TalkData_XXXX.csv|CSV|Outlines the order of talking data for regular textboxes (and also when they end).
|ExData.csv|CSV|Extra data, such as defining the type of quest and enemy groups summoned at each section.
|SignboardData.bxm|BXM|Defines text on in-game signboards. Unsure of use (?)
|ReliefSupplies.csv|CSV|Rarely set; sets a numerical parameter for something (?)
|ResultData.csv|CSV|Only used once in `q2850` (?)
|TalkFlag_XXXX.csv|CSV|Never used in game (?)
|SpeechBalloon_XXXX.csv|CSV|Never used in game (?)

### QuestData.bxm
```
- Quest Root
  - Version [16]
  - QuestData
    - TaskList
      [TaskList parameters]
      - LineListTree
        - LineList
          - CommandList
            [CommandList parameters]
          ...
        ...
    ...
  - QuestSub
  - QuestFlagNameList
  - SaveFlagNameList
  - AreaList
```
#### QuestData and TaskList
QuestData holds a list of tasks, which the game executes under certain parameters. The `TaskName` attribute (in Japanese) can tell you which task does what.
* `TaskEnable` - Declares whether the task is enabled.
* `WorkInAdvanced` - Declares whether the task works in advance.
* `TaskColor` - The "color" of the task. Unsure of use.

#### LineList and CommandList
The `LineListTree` holds an array of `LineList`s, which each declare IF statements and what to execute if the statement is true.

Each CommandList in each LineList of the LineListTree must have `typeIF` and `typeEXEC` defined:

|Type|Description
|-|-
|`typeIF` 0|Disables the IF statement.
|`typeIF` 1|Checks a GroupNo or set of GroupNos.
|`typeIF` 2|Checks a value or command of a GroupNo.
|`typeIF` 3|Checks a hash.
|`typeIF` 4, 7, 28|Checks a quest's flag.
|`typeIF` 5|Checks a counter's value.
|`typeIF` 10|Checks if an [event](https://github.com/cabalex/astral-extractor/wiki/Cutscenes-and-events) has been played (?)
|`typeIF` 11|Checks the value or condition of a certain hash.
|`typeIF` 15|Checks something with AreaGroups/EmGroups.
|`typeIF` 17|Checks a condition of a QuestId.
|`typeIF` 22, 30|Unknown (bCheck?)
|`typeIF` 27|Unknown (bCheck, Type?)
|`typeIF` 26|Unknown (`IsCombatBarrier`?)
|`typeIF` 37|Checks state of an enemy group (?)
|`typeIF` 38|Checks a GroupNo (like `typeIF` 1, but with less arguments)
||
|`typeEXEC` 0|Disables the EXEC statement.
|`typeEXEC` 1|Executes the next command in list (essentially disabling it)
|`typeEXEC` 2|Jumps to a specific line in the LineList.
|`typeEXEC` 3|Identical to `typeEXEC` 2, except `EXECIsNextLine` is 0, not 1.
|`typeEXEC` 4|Sets a timer, in seconds.
|`typeEXEC` 5|Summons an object group by its GroupNo [with a SetMax parameter].
|`typeEXEC` 6, 21, 22|Summons an object group by its GroupNo.
|`typeEXEC` 7|Begins an [event](https://github.com/cabalex/astral-extractor/wiki/Cutscenes-and-events), setting parameters for positions, offsets, and screen fades.
|`typeEXEC` 8|Executes a certain hash.
|`typeEXEC` 9, 12, 49|Executes a certain flag.
|`typeEXEC` 15|Executes a "fade" at a certain position.
|`typeEXEC` 16|Executes a PhaseNo at a certain position.
|`typeEXEC` 20|Sets a the value of a counter via hash.
|`typeEXEC` 23|Calls a subtitle sequence by its `SubTitleNo` and `SubTitleQuestId`.
|`typeEXEC` 30|Runs a task.
|`typeEXEC` 31|Something to do with talking (`ExistSpeaker`, `TalkId`, etc...?)
|`typeEXEC` 35|Unknown (Index and bOn?)
|`typeEXEC` 37, 45, 46, 48, 55, 59|Empty (ends the current command?)
|`typeEXEC` 47|Unknown (something with keys?)
|`typeEXEC` 39|Sets a "Notice" (something to do with Astral Plane gates?)
|`typeEXEC` 51|Summons a "Notice" for a set time and type.
|`typeEXEC` 52|Sets a "mode".
|`typeEXEC` 53|Unknown (Type and bSet?)
|`typeEXEC` 58|Unknown (Type and bFlag?)
|`typeEXEC` 60|Unknown (Type?)
|`typeEXEC` 61|Unknown (bRead and GroupNo?)

Each individual statement in the CommandList:

|Statements|Use|Description
|-|-|-
|`IFHash`|typeIF 11|Unknown.
|`IFValueHash`|typeIF 11|Unknown.
|`IFValueHash2`|typeIF 11|Unknown.
|`IFCondition`|typeIF 11|Unknown.
|||

***


## Extra info
- Parameters specific to cases are not stored in each quest; instead, they are stored in core/core.dat.
- Usually, "case" quests only contain talking data if it is contained within that quest; otherwise, the game will usually store dialogue in the area's main `q1XXX` quest.