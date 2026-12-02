# Dungeon Defenders Archipelago
An Archipelago randomizer for Dungeon Defenders 1 on Steam.
The mod randomizes available heroes, levels, defenses and abilities.
This mod is for Local play only.

### Current goals
- Defeat a set amount of levels to unlock and beat The Summit
- Defeat a set amount of challenge levels
- Defeat a set amount of bosses
- Collect four eternia shards and beat Crystalline Dimension

### Current location checks
- Complete a wave. One check for each difficulty, from easy to ruthless based on settings. Harder difficulties grants checks for the lower ones.
- Supports all 12 campaign maps, survival, and challenge maps. With CD goal it also supports several bonus maps.
- Shopsanity in the tavern shop

### Current items/rewards
- Level access
- All 17 heroes are supported. DLC heroes require purchased DLC.
- Defenses
- Hero abilities
- Experience points
- Bank mana
- Random gear drop
- Survival mode, challenge mode, difficulties
- Crystal skins
- Hero costumes
- Progressive survival starting wave, defense units, build time

### Download
You can find the [download here](https://github.com/Haywire32/DD1-AP/releases)

# Installation guide
### Requirements
- Dungeon Defenders from Steam
- Archipelago 0.6.7 or newer
- DLC is required if you enable DLC heroes or nightmare/ruthless difficulty

### Mod install
1. Double-click dungeon_defenders.apworld to install it.
   Alternatively put the file into your \Archipelago\custom_worlds folder.
2. Copy the DD1ArchipelagoCurrent folder
   to: \Steam\steamapps\common\Dungeon Defenders\TotalConversions
   Create TotalConversions if it does not exist.
   The final path is ...\TotalConversions\DD1ArchipelagoCurrent.
3. Copy Dungeon Defenders.yaml to the Players folder in your Archipelago installation. Edit its slot name
   and documented options, then generate normally.
   
### Play
Open Archipelago Launcher, select Dungeon Defenders Client, and enter the
server and slot. On your first setup you must select your game folder.
Choose Play Local; online play is intentionally disabled.

# Feedback or questions
I'd love feedback on design choices and bugs in the [Dungeon Defenders channel](https://discord.com/channels/731205301247803413/1328369703810240593) in the [Archipelago discord](https://discord.gg/8Z65BR2)


### AI disclosure
I made the mod as a TotalConversion through the open devkit DDDK. AI has helped reverse engineer features that are missing from the DDDK since some of it is outdated. 

I have used ChatGPT/Codex for the APWorld, UnrealScript code, game integration and debugging. Much of the code was written by AI under my direction.

The gameplay design, options and balancing are directed by me, with feedback from players. I spend many hours playtesting, tweaking and retesting new features between updates.

I review the code, and I always make sure that it does not breach copyright infringement or other legal issues. The mod uses the game's native Steam checks for DLC purchases, and I make sure that there is no way to bypass this. The source is public for anyone to look through. I take responsibility for what I release, helping players and fixing bugs.

