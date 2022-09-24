# No longer updated
Welcome to the Meteorist Wiki! Here you can find detailed information about Meteorist features _(No pictures yet)_.

# Modules
## Auto Feed
Writes "/feed" command in chat when hunger level is low. This will work if server you are playing on has plugin for this command. Default command is /feed, but you can change it.

Settings:
|Setting|Description|Default|
|--|--|--|
|Feed Command|Command to refill hunger bar.|/feed|
|Hunger Level|Hunger level at which to send the command.|12|
|Delay|Delay after sending a command in ticks (20 ticks = 1 sec).|20|


## Auto Floor

Put blocks under you like "scaffold" module, but in range.

Settings:
|Setting|Description||Default|
|--|--|--|--|
|Blocks|Blocks to place.|Available|Cobblestone|
|Rotate|Rotate head when placing a block.||true|
|Skip|Skip block if impossible to place.||true|
|Check Entities|Check if any entities interfering with block placement. Example - player.|If Skip = true|true|
|Max Blocks Per Tick|Maximum blocks to try to place per tick.||1|
|Delay|Delay after placing block(s) in ticks (20 ticks = 1 sec).||1|
|Range|Range in which block(s) will be placed.||1|
|Vertical Offset|Vertical distance after which blocks will be placed.||1|
|Show|Shows overlay of the blocks being placed.||true|
|Main Side Color|The color of the sides of the blocks being rendered.||rgba(0, 200, 200, 40)|
|Main Line Color|The color of the lines of the blocks being rendered.||rgba(0, 200, 200, 100)|


## Auto Heal
Writes "/heal" command in chat when health level is low. This will work if server you are playing on has plugin for this command. Default command is /heal, but you can change it.

Settings:
|Setting|Description|Default|
|--|--|--|
|Heal Command|Command to refill health bar.|/feed|
|Health Level|Health level at which to send the command.|10|
|Delay|Delay after sending a command in ticks (20 ticks = 1 sec).|20|


## Auto Leave
Automatically leaves if player in range. Can help if you are playing on a semi grief server with a limited world barrier.
_Meteor has Auto Log, but this module has different settings that are better for non-anarchy servers._

Settings:
|Setting|Description|Available|Default|
|--|--|--|--|
|Mode|The mode used.|Logout, Command|Logout|
|Command|Send command in chat.|If Command Mode selected.|/spawn|
|Range|Disconnects if player in range.||5|
|Ignore Friends|Ignore friends?||true|
|Toggle Off|Disables Auto Leave after usage.||true|


## Auto Light
Shows best place to place light source block. It will help if you need to light a long Highway. It can also place light source blocks for you. May not work on some servers.

Settings:
|Setting|Description|Available|Default|
|--|--|--|--|
|Blocks|Light blocks to check.||Torch|
|Place|Place blocks.||true|
|Rotate|Rotate camera.|If Place = true|true|
|Range|Range to light source.||4|
|Grid Range|Grid range in blocks.||13|
|Show|Shows overlay of suggested places for light.||true|
|Dynamic height|Places light source on the ground.||true|
|Main Side Color|The color of the sides of the blocks being rendered.||rgba(255, 0, 0, 40)|
|Main Line Color|The color of the lines of the blocks being rendered.||rgba(255, 0, 0, 100)|
|Hologram Side Color|The color of the sides of the blocks being rendered.||rgba(255, 255, 0, 40)|
|Hologram Line Color|The color of the lines of the blocks being rendered.||rgba(255, 255, 0, 100)|


## Auto Login
Automatically logs in your account. 

### WARNING! АХТУНГ!

Your password will be saved in the Meteor config, so **don't share** it with anyone.

Settings:
|Setting|Description|Default|
|--|--|--|
|Login Command|Command to login.|/login|
|Server Only|Use Auto Login only on server.|true|
|Delay|Delay before send command in ticks (20 ticks = 1 sec).|20|


## Сontainer Сleaner
Throw items from container. May not work on some servers.

Settings:
|Setting|Description|Available|Default|
|--|--|--|--|
|Mode|"Blacklist" - throw items from list; "Whitelist" - keep items from list, throw others.|Blacklist, Whitelist|Blacklist|
|Change Throw Angle|Change throw angle if you want throw items out of the way you're looking.||true|
|Throw Angle|For example, "-30" is throw over container, "90" is throw under your legs.||0|
|Chests|||true|
|Shulker Boxes|||true|


## Item Sucker
Sucks up all items on the ground. Note that it uses Baritone for navigation, so if Baritone is running, pause it.

Settings:
|Setting|Description|Available|Default|
|--|--|--|--|
|Range|Range, in which items will be sucked.||3.5|
|Change Speed|Change player moving speed.||true|
|Speed|Player moving speed.|If Change Speed = true|20|
|Go Back|When all items is picked up, you will return to start position.||true|


## Jump Flight
Flight that using jumps for fly. No fall recommended. This module will help if server you are playing on doesn't allow flying but does allow AirJump. Same as Speed + AirJump, but speed can be changed using scroll wheel.

Settings:
|Setting|Description|Available|Default|
|--|--|--|--|
|Range|Range.||3.5|
|Speed|Flight speed.||5|
|Change Y Axis Force|Force of change y-axis.||1|
|Scroll To Speed|Allows change speed using scroll wheel.||true|
|Scroll Sensitivity|Change speed using scroll wheel sensitivity.|If Scroll To Speed = true|1|


## Jump Jump
Makes you jump higher than normal using multiple jumps.

Settings:
|Setting|Description|Default|
|--|--|--|
|Jumps Number|Number of jumps to be made.|2|
|Delay|Delay between jumps in ticks (20 ticks = 1 sec).|3|


## New Velocity
Velocity that can bypass some anti-cheats. Instead of not pushing, you can push up, but not in sides.


## Slot Click
Automatically clicks on slot. This works on any storage that has slots.

Settings:
|Setting|Description|Available|Default|
|--|--|--|--|
|Mode|The mode used.|Throw, Quick Move, Swap, Pickup|Throw|
|Slot|Slot number to click. For example, in a double chest, "1" is first slot, "54" is last.||1|
|Mouse Button|"0" - left mouse button, "1" - right mouse button.||0|
|Delay|Delay in ticks (20 ticks = 1 sec).||10|


## ZKillaura
`Not Finished`

Killaura.

Settings:
|Setting|Description|Available|Default|
|--|--|--|--|
|Targets|Targets to attack.||Player|
|On Jump|Attack on jump.||true|
|Fall Range|Fall range.|If On Jump = true|0.4|
|Range|Range.||3.5|
|Look Range|Look range.||5|

# Commands
## Coordinates
Copies your coordinates to the clipboard.

Aliases: `/coordinates`, `/coords`, `/position`, `/pos`

`/coordinates share_in_chat` -> Share your coordinates in chat

# Info
## Programs that I used
- [IntelliJ IDEA Community Edition](https://www.jetbrains.com/idea/download) - for creating / editing addon
- [Inkscape](https://inkscape.org/release) - for creating logo
- [GIMP](https://inkscape.org/release) - for creating banner / other stuff