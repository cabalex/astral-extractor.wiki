*Note: Cutscenes are referred to internally as "events".*

Events are held in many different places; the main cutscenes (ones you can skip) are held in `event/event.pkz`, but many of the game's scripted animated segments (ones you can't skip) are also held inside environment phases in their own .EVN files (e.g. Zone 36's are held in `ph1/ph1.pkz/p100.dat/p100.evn`).

Each event is a DAT with the file type .EVN, and follows the format of `evXXXX.evn`. The complete list of events are documented [here](https://docs.google.com/spreadsheets/d/1qTOnFUdTfPtXfizpqoj2IbcLhTCJWRiF9MI3N8wiP3U/edit?usp=sharing).

Inside each event .EVN are many files, mainly BXM/SEQ (binary XML), CSV (Comma-separated values), or MOT (animations). Note that not all files are in all EVNs. XXXX is always equal to the filename's event ID (evXXXX.evn). Generally, all cutscenes require CutList.bxm, ObjList.bxm, and CameraList.bxm, but not all cutscenes follow this pattern (e.g. cutscenes that are purely video files, like the prologue cutscene).

|File |Purpose|
|-----|-------------|
|CutList.bxm|Holds "cuts", or the main sections in the cutscene that are used in every other file. Each cut has a set frame start and a set length.
|ObjList.bxm|The list of every object in the cutscene and each of their arguments.
|CameraList.bxm|The list of cameras in the shot, usually just a single camera with SubNo 0.
|ObjSubInfo.bxm|Other info about the objects in the scene.
|StateData.bxm|Misc. arguments?
|evXXXX_VibSeq.seq|Holds vibration data to be launched at a set cut/frame.
|evXXXX_GraphicSeq.seq|Holds parameters for playable video data.
|evXXXX_UiSeq.seq|UI? Included in animated video cutscenes.
|evXXXX_SubSeq.seq|Holds dialogue to be played during the cutscene, and when to play them.
|evXXXX_ModelControlSeq.seq|Sets parameters for when model animations and movements should occur (?).
|evXXXX_ControlSeq.seq|Sets parameters for player control, e.g. if the cutscene is skippable, if the player has control, etc.
|evXXXX_MoveSeq.seq|Sets movement parameters, most likely for ingame models
|evXXXX_CameraSeq.seq|Sets parameters for the camera, including its target position, artificial camera shake, length of the shot, etc.
||
|{ObjId}\_{SubNo}\_{Animation #}.mot|Animation file (MOT).

## General terminology
* SubNo - the number of an object, should there be more than one. (E.g. if there are two em0000s, one would have SubNo 00 and the other would have SubNo 01.)
* CutNo - The cut number, defined in `CutList.bxm`. Each cut number plays sequentially and has a set length.


