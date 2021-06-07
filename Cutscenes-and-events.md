*Note: Cutscenes are referred to internally as "events".*

The data for events are located in the event/ directory, inside quest.pkz. Each event is a dat file in .EVN, and follows the format of `evXXXX.evn`.

The complete list of events are documented [here](https://docs.google.com/spreadsheets/d/1qTOnFUdTfPtXfizpqoj2IbcLhTCJWRiF9MI3N8wiP3U/edit?usp=sharing).

Inside each event .EVN are many files, mainly BXM/SEQ (binary XML), CSV (Comma-separated values), or MOT (animations). Note that not all files are in all EVNs. XXXX is always equal to the filename's event ID (questXXXX.evn)

|File |Purpose|
|-----|-------------|
|CutList.bxm|Holds "cuts", or the main sections in the cutscene that are used in every other file. Each cut has a set frame start and a set length.
|evXXXX_VibSeq.seq|Holds vibration data to be launched at a set cut/frame.
|evXXXX_GraphicSeq.seq|Holds parameters for playable video data.
|evXXXX_ModelControlSeq.seq|Sets parameters for when model animations and movements should occur (?).
|evXXXX_ControlSeq.seq|Sets parameters for player control, e.g. if the cutscene is skippable, if the player has control, etc.
|evXXXX_MoveSeq.seq|Sets movement parameters, most likely for ingame models
|evXXXX_CameraSeq.seq|Sets parameters for the camera, including its target position, artificial camera shake, length of the shot, etc.
|ObjList.bxm|The list of every object in the cutscene and each of their arguments.
|StateData.bxm|Misc. arguments?
|CameraList.bxm|The list of cameras in the shot, usually just a single camera with SubNo 0.

## General terminology
* SubNo - the number of an object, should there be more than one. (E.g. if there are two em0000s, one would have SubNo 0 and the other would have SubNo 1.)
* CutNo - The cut number, defined in `CutList.bxm`. Each cut number plays sequentially and has a set length.


