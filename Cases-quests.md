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


***


## Extra info
- The following data is located in core/ under their respective files:
  - The quest progress bar
  - The quest location in the file result screen
  - Some finishing parameters, such as the scoring for each quest
- Usually, "case" quests only contain talking data if it is contained within that quest; otherwise, the game will usually store dialogue in the area's main `q1XXX` quest.