Welcome to the Meteorist wiki `beta`! Here you can find detailed information about Meteorist features _(No pictures yet)_.

# Modules
## Auto Feed
Writes "/feed" command in chat when hunger level is low. This will work if server you are playing on has plugin for this command.

Settings:
|Setting|Description|Default|
|--|--|--|
|Feed Command|Your command to feed.|/feed|
|Hunger Level|Hunger level at which to send the command.|12|
|Delay|Delay after sending a command in ticks (1 sec = 20 ticks).|20|


## Auto Floor
Put blocks under you like "scaffold" module, but in range. **Still in development.**

Settings:
|Setting|Description|Default|
|--|--|--|
|Blocks|Blocks to place.|Cobblestone|
|Rotate|Rotate head?|true|
|Horizontal Range|Range in which blocks will be placed.|1|
|Vertical Range|Distance after which blocks will be placed by "Y" axis.|1|


## Auto Heal
Writes "/heal" command in chat when hunger level is low. This will work if server you are playing on has plugin for this command.

Settings:
|Setting|Description|Default|
|--|--|--|
|Heal Command|Your command to heal.|/feed|
|Health Level|Health level at which to send the command.|10|
|Delay|Delay after sending a command in ticks (1 sec = 20 ticks).|20|


## Auto Leave
Automatically leaves if player in range. Can help if you are playing on a semi grief server with a limited world barrier.

Settings:
|Setting|Description|Available|Default|
|--|--|--|--|
|Mode|The mode used.|Logout, Command|Logout|
|Command|Send command in chat.|If Command Mode selected.|/spawn|
|Range|Disconnects if player in range.||5|
|Ignore Friends|Ignore friends?|s|true|
|Toggle Off|Disables Auto Leave after usage.||true|


## Auto Light
Shows best place to place light source block. It will help if you need to light a long Highway. It can also place light source blocks for you.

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