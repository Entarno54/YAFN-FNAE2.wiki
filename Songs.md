# Adding songs

## Adding song chart

Add a MOD folder in game.ReplicatedStorage.Modules.Songs

Add a SONG folder in game.ReplicatedStorage.Modules.Songs."your mod"

In song folder, you make a ModuleScript with contents
```lua
return [==[ --Paste stuff after this line

]==]
```

Then you get chart from mod files, usually its in ModFolder\assets\data\SONGNAME\SONGNAME.json and paste it after the "return [==[" 

![image](https://github.com/user-attachments/assets/cddf1a10-b389-4a32-9ccd-8108f3033b4c)

Also make sure there arent any syntax errors! If there are, its gonna show up in output. It can be fixed if you use some online json validator to find the problem.

## Adding music

Upload music to roblox on [audio dashboard page](https://create.roblox.com/dashboard/creations?groupId=16805209&activeTab=Audio) and then its gonna show up under the file selector. You press "..." and select Copy Asset Id
![image](https://github.com/user-attachments/assets/82f6a730-52f8-4855-84c5-07c01db34860)

With that ID, you go to game.ReplicatedStorage.SongIds module and paste make a song entry.
Example of song entry:

```lua
["example"] = {
	Instrumental = _; -- Paste music id here!!!!
	Voices = _; -- (Optional) Paste voices id here if you published it as a separate soundtrack!!!
	InstrumentalVolume = 2; -- (Optional) Sets the volume for the instrumental (default: 2)
	VoiceVolume = 2; -- (Optional) Sets the volume for the voices (default: 2)
        InstrumentalSpeed = 1; -- (Optional) Sets speed for the instrumental, meant for songs that dont break TOS but roblox AI still sees them as a threat
	Offset = 0; -- (Optional) Applies an offset to the chart
	EventOffset = 0; -- (Optional) Applies an offset to the events
	BFAnimations = _; -- (Optional) Set Boyfriends animation
	BF2Animations = _; -- (Optional) Adds a secondary Boyfriend with said animation
	DadAnimations = _; -- (Optional) Set Dads animation
	Dad2Animations = _; -- (Optional) Adds a secondary Dad with said animation
	ExtraAnimations = { -- (Optional) Adds extra characters ordered as (BF, Dad, BF, Dad)
		"Character Animation Name",
	};
	AnimOffsets = { -- (Optional) Defines the CFrame offset for (BF, DAD, BF2, DAD2) all the CFrames do not have to be defined.
		CFrame.new(),
		CFrame.new(),
		CFrame.new(),
		CFrame.new()
	};
	NoteGroup = ''; -- (Optional) Defines which notegroup to use inside of the NoteGroups folder
	NoteSkin = ''; -- (Optional) Sets the noteskin for the song
	NoteSplashSkin = ''; -- (Optional) Sets the notesplash skin for the song
	Script = ''; -- (Optional) Option to change the script that the song will use [Uses scripts from modcharts folder]
	defaultCamZoom = 0; -- (Optional) changes the default zoom/FOV of the camera when the song starts
	mapProps = ''; -- (Optional) Adds the map to the game using the name of the map in the ReplicatedStorage.Maps Folder
	ClockTime = 0; -- (Optional) Sets the time of day
	hideProps = boolean; -- (Optional) Tells whether or not to hide props in the map
	hideBox = boolean; -- (Optional) Hides all boomboxes
	PreloadSounds = { -- (Optional) Plays the sound at a very low volume so that the game forces it to load
		"rbxassetid://" -- sound id
	};
	PreloadImages = { -- (Optional) Prechaches images for the song
		"rbxassetid://" -- image id
	};
	countdownImages = { -- (Optional) you could just make it equal false for it to be nothing
		0; -- image of 3
		0; -- image of the 2
		0; -- image of the 1
		0; -- image of the go!
	};
	IntroSounds = { -- 
		"rbxassetid://"; -- Voice for 3 -- If you want there to be silence just make it blank like "";
		"rbxassetid://"; -- Voice for 2
		"rbxassetid://"; -- Voice for 1
		"rbxassetid://"; -- Voice for Go
	};
	RatingSet = { -- (Optional) Changes the images for the ratings
		sick="rbxassetid://10849280164",
		good="rbxassetid://10849281330",
		bad="rbxassetid://10849282992",
		trash="rbxassetid://10849284734"
		};
	};
```