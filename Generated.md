# Info

You have arrived at the **official** wiki for the **Meteorist** modules. On this page you can find out information about each individual **module** and its **settings**.

Please note that all content after this text is **generated** through automated processes. Remember, wiki may contain **errors** related to text formatting - this is normal for generated content.
***

# Meteorist
## Auto Feed

[Go back to category ⬆️](#meteorist) | [Open class source code 📖](../blob/main/src/main/java/zgoly/meteorist/modules/AutoFeed.java)

### Writes command in chat when hunger level is low.

+ #### Feed Command
  Command to refill hunger bar.
  + Class name: `StringSetting`
  + <u>Default string</u>: `/feed`

+ #### Hunger Level
  Hunger level at which to send the command.
  + Class name: `IntSetting`
  + Min value: `1`
  + Min slider value: `1`
  + <u>Default value</u>: `12`
  + Max value: `2147483647`
  + Max slider value: `20`

+ #### Delay
  Delay after sending a command in ticks (20 ticks = 1 sec).
  + Class name: `IntSetting`
  + Min value: `1`
  + Min slider value: `1`
  + <u>Default value</u>: `20`
  + Max value: `2147483647`
  + Max slider value: `40`

[Go back to module ⬆️](#auto-feed)
***


## Auto Fix

[Go back to category ⬆️](#meteorist) | [Open class source code 📖](../blob/main/src/main/java/zgoly/meteorist/modules/AutoFix.java)

### Writes command in chat when item close to break.

+ #### Fix Command
  Command to fix item.
  + Class name: `StringSetting`
  + <u>Default string</u>: `/fix all`

+ #### Mode
  Percentage - calculate item durability in percentage, Default - calculate item durability in numbers.
  + Class name: `EnumSetting`
  + Available values: `Default`, `Percentage`
  + <u>Default value</u>: `Default`

+ #### Min Durability
  The durability number to send the command.
  + Class name: `IntSetting`
  + Min value: `1`
  + Min slider value: `1`
  + <u>Default value</u>: `10`
  + Max value: `2147483647`
  + Max slider value: `1000`

+ #### Min Durability
  The durability percentage to send the command.
  + Class name: `IntSetting`
  + Min value: `1`
  + Min slider value: `1`
  + <u>Default value</u>: `10`
  + Max value: `2147483647`
  + Max slider value: `100`

+ #### Delay
  Delay after sending a command in ticks (20 ticks = 1 sec).
  + Class name: `IntSetting`
  + Min value: `1`
  + Min slider value: `1`
  + <u>Default value</u>: `20`
  + Max value: `2147483647`
  + Max slider value: `40`

[Go back to module ⬆️](#auto-fix)
***


## Auto Heal

[Go back to category ⬆️](#meteorist) | [Open class source code 📖](../blob/main/src/main/java/zgoly/meteorist/modules/AutoHeal.java)

### Writes command in chat when health level is low.

+ #### Heal Command
  Command to refill health bar.
  + Class name: `StringSetting`
  + <u>Default string</u>: `/heal`

+ #### Health Level
  Health level at which to send the command.
  + Class name: `IntSetting`
  + Min value: `1`
  + Min slider value: `1`
  + <u>Default value</u>: `10`
  + Max value: `2147483647`
  + Max slider value: `20`

+ #### Delay
  Delay after sending a command in ticks (20 ticks = 1 sec).
  + Class name: `IntSetting`
  + Min value: `1`
  + Min slider value: `1`
  + <u>Default value</u>: `20`
  + Max value: `2147483647`
  + Max slider value: `40`

[Go back to module ⬆️](#auto-heal)
***


## Auto Leave

[Go back to category ⬆️](#meteorist) | [Open class source code 📖](../blob/main/src/main/java/zgoly/meteorist/modules/AutoLeave.java)

### Automatically leaves if entity in range.

+ #### Entities
  Entity types to react on.
  + Class name: `EntityTypeListSetting`

+ #### Mode
  The mode used.
  + Class name: `EnumSetting`
  + Available values: `Logout`, `Commands`
  + <u>Default value</u>: `Logout`

+ #### Message
  Message to show after logging out.
  + Class name: `StringSetting`
  + <u>Default string</u>: `[Auto Leave] Found entity in radius.`

+ #### Commands
  Commands to send.
  + Class name: `StringListSetting`
  + <u>Default list</u>: `/spawn`

+ #### Delay
  Delay after sending a commands in ticks (20 ticks = 1 sec).
  + Class name: `IntSetting`
  + Min value: `1`
  + Min slider value: `1`
  + <u>Default value</u>: `20`
  + Max value: `2147483647`
  + Max slider value: `40`

+ #### Range
  Range in which to react.
  + Class name: `DoubleSetting`
  + Min value: `1.0`
  + Min slider value: `1.0`
  + <u>Default value</u>: `5.0`
  + Max value: `Infinity`
  + Max slider value: `10.0`

+ #### Ignore Friends
  Don't react to players added as friends.
  + Class name: `BoolSetting`
  + <u>Default value</u>: `true`

+ #### Toggle Off
  Disables Auto Leave after usage.
  + Class name: `BoolSetting`
  + <u>Default value</u>: `false`

[Go back to module ⬆️](#auto-leave)
***


## Auto Light

[Go back to category ⬆️](#meteorist) | [Open class source code 📖](../blob/main/src/main/java/zgoly/meteorist/modules/AutoLight.java)

### Shows best place to place light source block.

+ #### Mode
  Mode to use.
  + Class name: `EnumSetting`
  + Available values: `Plus`, `Cross`
  + <u>Default value</u>: `Plus`

+ #### Blocks
  Light blocks to check.
  + Class name: `BlockListSetting`
  + <u>Default value</u>: `Torch`

+ #### Place
  Place blocks.
  + Class name: `BoolSetting`
  + <u>Default value</u>: `true`

+ #### Rotate
  Rotate head when placing a block.
  + Class name: `BoolSetting`
  + <u>Default value</u>: `true`

+ #### Dynamic Height
  Places light source on the ground.
  + Class name: `BoolSetting`
  + <u>Default value</u>: `true`

+ #### Range
  Range to light source.
  + Class name: `IntSetting`
  + Min value: `1`
  + Min slider value: `1`
  + <u>Default value</u>: `2`
  + Max value: `2147483647`
  + Max slider value: `10`

+ #### Grid Range
  Grid range in blocks.
  + Class name: `IntSetting`
  + Min value: `1`
  + Min slider value: `1`
  + <u>Default value</u>: `13`
  + Max value: `2147483647`
  + Max slider value: `10`

+ #### Show
  Shows overlay of suggested places for light.
  + Class name: `BoolSetting`
  + <u>Default value</u>: `true`

+ #### Main Side Color
  The color of the sides of the blocks being rendered.
  + Class name: `ColorSetting`
  + <u>Default value</u>: `rgba(255, 0, 0, 40)`

+ #### Main Line Color
  The color of the lines of the blocks being rendered.
  + Class name: `ColorSetting`
  + <u>Default value</u>: `rgba(255, 0, 0, 100)`

+ #### Hologram Side Color
  The color of the sides of the blocks being rendered.
  + Class name: `ColorSetting`
  + <u>Default value</u>: `rgba(255, 255, 0, 40)`

+ #### Hologram Line Color
  The color of the lines of the blocks being rendered.
  + Class name: `ColorSetting`
  + <u>Default value</u>: `rgba(255, 255, 0, 100)`

[Go back to module ⬆️](#auto-light)
***


## Auto Login

[Go back to category ⬆️](#meteorist) | [Open class source code 📖](../blob/main/src/main/java/zgoly/meteorist/modules/AutoLogin.java)

### Automatically logs in your account using /login.

[Go back to module ⬆️](#auto-login)
***


## Auto Sleep

[Go back to category ⬆️](#meteorist) | [Open class source code 📖](../blob/main/src/main/java/zgoly/meteorist/modules/AutoSleep.java)

### Gets into bed automatically for you.

+ #### Bed Search Radius
  Radius to search for beds.
  + Class name: `IntSetting`
  + Min value: `1`
  + Min slider value: `1`
  + <u>Default value</u>: `3`
  + Max value: `2147483647`
  + Max slider value: `4`

+ #### Sleep Mode
  'Default' - sleep every amount of ticks; 'WhenPlayerLiesOnBed' - sleep when other player lies down on bed.
  + Class name: `EnumSetting`
  + Available values: `Default`, `WhenPlayerLiesOnBed`
  + <u>Default value</u>: `Default`

+ #### Sleep Delay
  Delay between tries to sleep in ticks (20 ticks = 1 sec).
  + Class name: `IntSetting`
  + Min value: `1`
  + Min slider value: `1`
  + <u>Default value</u>: `200`
  + Max value: `2147483647`
  + Max slider value: `1200`

+ #### At Night
  Sleep only at night.
  + Class name: `BoolSetting`
  + <u>Default value</u>: `true`

+ #### At Thunderstorm
  Sleep only at thunderstorm.
  + Class name: `BoolSetting`
  + <u>Default value</u>: `true`

+ #### Use Max Sleep Time
  Use maximum sleep time.
  + Class name: `BoolSetting`
  + <u>Default value</u>: `true`

+ #### Max Sleep Time
  Maximum time to sleep in ticks (20 ticks = 1 sec).
  + Class name: `IntSetting`
  + Min value: `1`
  + Min slider value: `1`
  + <u>Default value</u>: `200`
  + Max value: `2147483647`
  + Max slider value: `1200`

+ #### Dimension Restrict
  Don't go to bed if you're in a dimension like nether/end.
  + Class name: `BoolSetting`
  + <u>Default value</u>: `true`

[Go back to module ⬆️](#auto-sleep)
***


## Auto Sneak

[Go back to category ⬆️](#meteorist) | [Open class source code 📖](../blob/main/src/main/java/zgoly/meteorist/modules/AutoSneak.java)

### Automatically sneaks at block edge (idea by kokqi).

+ #### Width
  Width of the box.
  + Class name: `DoubleSetting`
  + Min value: `0.05`
  + Min slider value: `0.05`
  + <u>Default value</u>: `0.25`
  + Max value: `1.0`
  + Max slider value: `1.0`

+ #### Height
  Height of the box.
  + Class name: `DoubleSetting`
  + Min value: `0.05`
  + Min slider value: `0.05`
  + <u>Default value</u>: `0.55`
  + Max value: `1.0`
  + Max slider value: `1.0`

+ #### Safe Walk
  Also enable 'safe-walk' module to avoid falling.
  + Class name: `BoolSetting`
  + <u>Default value</u>: `true`

+ #### Show Box
  Show box.
  + Class name: `BoolSetting`
  + <u>Default value</u>: `true`

+ #### Side Color Off
  The color of the sides of box when not sneaking.
  + Class name: `ColorSetting`
  + <u>Default value</u>: `rgba(255, 0, 0, 40)`

+ #### Line Color Off
  The color of the lines of box when not sneaking.
  + Class name: `ColorSetting`
  + <u>Default value</u>: `rgba(255, 0, 0, 100)`

+ #### Side Color On
  The color of the sides of box when sneaking.
  + Class name: `ColorSetting`
  + <u>Default value</u>: `rgba(0, 255, 0, 40)`

+ #### Line Color On
  The color of the lines of box when sneaking.
  + Class name: `ColorSetting`
  + <u>Default value</u>: `rgba(0, 255, 0, 100)`

[Go back to module ⬆️](#auto-sneak)
***


## Dm Spam

[Go back to category ⬆️](#meteorist) | [Open class source code 📖](../blob/main/src/main/java/zgoly/meteorist/modules/DmSpam.java)

### Spams messages in players direct messages.

+ #### Message Command
  Specified command to direct message a player.
  + Class name: `StringSetting`
  + <u>Default string</u>: `/msg {player} {message}`

+ #### Spam Messages
  List of messages that can be sent to the players.
  + Class name: `StringListSetting`
  + <u>Default list</u>: `Meteorist :handshake: Meteor`

+ #### Message Mode
  'Sequential' - send messages in the order they appear in the list; 'Random' - pick a random message from the list.
  + Class name: `EnumSetting`
  + Available values: `Sequential`, `Random`
  + <u>Default value</u>: `Sequential`

+ #### Player Mode
  'Sequential' - select players in the order they appear; 'Random' - pick a random player.
  + Class name: `EnumSetting`
  + Available values: `Sequential`, `Random`
  + <u>Default value</u>: `Sequential`

+ #### Delay Between Messages
  Time delay in ticks between the sending of individual messages.
  + Class name: `IntSetting`
  + Min value: `1`
  + Min slider value: `1`
  + <u>Default value</u>: `20`
  + Max value: `2147483647`
  + Max slider value: `1200`

+ #### Delay Between Players
  Time delay in ticks after all messages have been sent to all players.
  + Class name: `IntSetting`
  + Min value: `1`
  + Min slider value: `1`
  + <u>Default value</u>: `100`
  + Max value: `2147483647`
  + Max slider value: `1200`

+ #### Disable Trigger
  Defines when to auto-disable messaging: 'None' - never; 'NoMoreMessages' - when there are no more messages to send; 'NoMorePlayers' - when there are no more players to send messages to.
  + Class name: `EnumSetting`
  + Available values: `None`, `NoMoreMessages`, `NoMorePlayers`
  + <u>Default value</u>: `None`

+ #### Disable On Exit
  Stops the spam message flow when you leave a server.
  + Class name: `BoolSetting`
  + <u>Default value</u>: `true`

+ #### Disable On Disconnect
  Stops the spam message flow if you are disconnected from the server (eg. kicked).
  + Class name: `BoolSetting`
  + <u>Default value</u>: `true`

+ #### Exclude Self
  If set to 'true', the system will not send messages to yourself.
  + Class name: `BoolSetting`
  + <u>Default value</u>: `true`

+ #### Anti Spam Bypass
  Adds random text at the end of each message to avoid spam detection.
  + Class name: `BoolSetting`
  + <u>Default value</u>: `false`

+ #### Bypass Text Length
  Defines the number of characters used to bypass spam detection.
  + Class name: `IntSetting`
  + Min value: `-2147483648`
  + Min slider value: `1`
  + <u>Default value</u>: `16`
  + Max value: `2147483647`
  + Max slider value: `256`

+ #### Print Debug Info
  Logs debug information in the chat.
  + Class name: `BoolSetting`
  + <u>Default value</u>: `false`

[Go back to module ⬆️](#dm-spam)
***


## Entity Use

[Go back to category ⬆️](#meteorist) | [Open class source code 📖](../blob/main/src/main/java/zgoly/meteorist/modules/EntityUse.java)

### Right clicks on entities with item in your hand.

+ #### Entities
  Entities to use item on.
  + Class name: `EntityTypeListSetting`

+ #### Range
  Range.
  + Class name: `DoubleSetting`
  + Min value: `0.0`
  + Min slider value: `0.0`
  + <u>Default value</u>: `4.5`
  + Max value: `Infinity`
  + Max slider value: `10.0`

+ #### Hand
  The hand to use.
  + Class name: `EnumSetting`
  + Available values: `MAIN_HAND`, `OFF_HAND`
  + <u>Default value</u>: `MAIN_HAND`

+ #### Swing Hand
  Swing hand client-side.
  + Class name: `BoolSetting`
  + <u>Default value</u>: `true`

+ #### Ignore Babies
  Ignore baby entities.
  + Class name: `BoolSetting`
  + <u>Default value</u>: `true`

+ #### One Time
  Use item on every entity only one time.
  + Class name: `BoolSetting`
  + <u>Default value</u>: `true`

+ #### Rotate
  Sends rotation packets to the server when clicking on entity.
  + Class name: `BoolSetting`
  + <u>Default value</u>: `true`

[Go back to module ⬆️](#entity-use)
***


## Instructions

[Go back to category ⬆️](#meteorist) | [Open class source code 📖](../blob/main/src/main/java/zgoly/meteorist/modules/Instructions.java)

### Runs commands one by one with different delays and number of cycles.

[Go back to module ⬆️](#instructions)
***


## Item Sucker

[Go back to category ⬆️](#meteorist) | [Open class source code 📖](../blob/main/src/main/java/zgoly/meteorist/modules/ItemSucker.java)

### Automatically collects items on the ground

+ #### Only Pickupable
  Only pickup items that can be picked up.
  + Class name: `BoolSetting`
  + <u>Default value</u>: `true`

+ #### Item Filtering Mode
  Defines how items will be filtered when using the item sucker.
  + Class name: `EnumSetting`
  + Available values: `Whitelist`, `Blacklist`
  + <u>Default value</u>: `Blacklist`

+ #### Item Whitelist
  Items to be exclusively collected by the item sucker.
  + Class name: `ItemListSetting`
  + <u>Default value</u>: `Diamond`

+ #### Item Blacklist
  Items which the item sucker should ignore.
  + Class name: `ItemListSetting`
  + <u>Default value</u>: `Poisonous Potato`

+ #### Sucking Range
  Range within which the Baritone can collect items.
  + Class name: `DoubleSetting`
  + Min value: `1.0`
  + Min slider value: `1.0`
  + <u>Default value</u>: `5.0`
  + Max value: `Infinity`
  + Max slider value: `25.0`

+ #### Only On Ground
  Only collect items that are on the floor.
  + Class name: `BoolSetting`
  + <u>Default value</u>: `true`

+ #### Move Mode
  Set the move mode of the item sucker.
  + Class name: `EnumSetting`
  + Available values: `TP`, `Baritone`
  + <u>Default value</u>: `TP`

+ #### Item Range
  Range to which Baritone will go to collect items.
  + Class name: `IntSetting`
  + Min value: `0`
  + Min slider value: `0`
  + <u>Default value</u>: `0`
  + Max value: `2147483647`
  + Max slider value: `10`

+ #### Tp To Origin
  Automatically teleport player to initial position once all items have been collected.
  + Class name: `BoolSetting`
  + <u>Default value</u>: `true`

+ #### Return To Origin
  Automatically return player to initial position once all items have been collected.
  + Class name: `BoolSetting`
  + <u>Default value</u>: `true`

+ #### Return Range
  Range within which the Baritone will return to its initial position.
  + Class name: `IntSetting`
  + Min value: `0`
  + Min slider value: `0`
  + <u>Default value</u>: `0`
  + Max value: `2147483647`
  + Max slider value: `10`

+ #### Max Wait Time
  Maximum time after teleport to wait.
  + Class name: `IntSetting`
  + Min value: `1`
  + Min slider value: `1`
  + <u>Default value</u>: `10`
  + Max value: `2147483647`
  + Max slider value: `10`

+ #### Reset Time After Tp
  Reset wait time after teleport.
  + Class name: `BoolSetting`
  + <u>Default value</u>: `true`

+ #### Modify Speed
  Whether or not the speed of the player should be altered when using Baritone.
  + Class name: `BoolSetting`
  + <u>Default value</u>: `true`

+ #### Move Speed
  Modifies the player's movement speed when 'Modify Speed' is enabled.
  + Class name: `DoubleSetting`
  + Min value: `1.0`
  + Min slider value: `1.0`
  + <u>Default value</u>: `10.0`
  + Max value: `Infinity`
  + Max slider value: `30.0`

[Go back to module ⬆️](#item-sucker)
***


## Jump Flight

[Go back to category ⬆️](#meteorist) | [Open class source code 📖](../blob/main/src/main/java/zgoly/meteorist/modules/JumpFlight.java)

### Flight that using jumps for fly. No fall recommended.

+ #### Speed
  Flight speed.
  + Class name: `DoubleSetting`
  + Min value: `1.0`
  + Min slider value: `1.0`
  + <u>Default value</u>: `5.0`
  + Max value: `75.0`
  + Max slider value: `75.0`

+ #### Change Y Axis Force
  Force of change y-axis.
  + Class name: `IntSetting`
  + Min value: `1`
  + Min slider value: `1`
  + <u>Default value</u>: `1`
  + Max value: `10`
  + Max slider value: `10`

+ #### Scroll To Speed
  Allows change speed using scroll wheel.
  + Class name: `BoolSetting`
  + <u>Default value</u>: `true`

+ #### Scroll Sensitivity
  Change speed using scroll wheel sensitivity.
  + Class name: `DoubleSetting`
  + Min value: `0.1`
  + Min slider value: `0.1`
  + <u>Default value</u>: `1.0`
  + Max value: `5.0`
  + Max slider value: `5.0`

[Go back to module ⬆️](#jump-flight)
***


## Jump Jump

[Go back to category ⬆️](#meteorist) | [Open class source code 📖](../blob/main/src/main/java/zgoly/meteorist/modules/JumpJump.java)

### Makes you jump higher than normal using multiple jumps.

+ #### Jumps Number
  Number of jumps to be made.
  + Class name: `IntSetting`
  + Min value: `1`
  + Min slider value: `1`
  + <u>Default value</u>: `2`
  + Max value: `1200`
  + Max slider value: `10`

+ #### Delay
  Delay between jumps in ticks (20 ticks = 1 sec).
  + Class name: `IntSetting`
  + Min value: `1`
  + Min slider value: `1`
  + <u>Default value</u>: `3`
  + Max value: `1200`
  + Max slider value: `10`

[Go back to module ⬆️](#jump-jump)
***


## Placer

[Go back to category ⬆️](#meteorist) | [Open class source code 📖](../blob/main/src/main/java/zgoly/meteorist/modules/Placer.java)

### Places blocks in range.

+ #### Rotate Head
  Rotate head when placing a block.
  + Class name: `BoolSetting`
  + <u>Default value</u>: `true`

+ #### Limit Range
  Limit block placement range.
  + Class name: `BoolSetting`
  + <u>Default value</u>: `true`

+ #### Max Range
  Max range to place blocks.
  + Class name: `DoubleSetting`
  + Min value: `-Infinity`
  + Min slider value: `1.0`
  + <u>Default value</u>: `4.0`
  + Max value: `Infinity`
  + Max slider value: `6.0`

+ #### Render Each Block
  Render each block in placer area.
  + Class name: `BoolSetting`
  + <u>Default value</u>: `true`

+ #### Use Delay
  Use delay between placing blocks.
  + Class name: `BoolSetting`
  + <u>Default value</u>: `true`

+ #### Max Blocks Per Tick
  Maximum blocks to place per tick.
  + Class name: `IntSetting`
  + Min value: `1`
  + Min slider value: `1`
  + <u>Default value</u>: `1`
  + Max value: `2147483647`
  + Max slider value: `10`

+ #### Delay
  Delay after placing block(s) in ticks (20 ticks = 1 sec).
  + Class name: `IntSetting`
  + Min value: `1`
  + Min slider value: `1`
  + <u>Default value</u>: `1`
  + Max value: `120`
  + Max slider value: `40`

[Go back to module ⬆️](#placer)
***


## Slot Click

[Go back to category ⬆️](#meteorist) | [Open class source code 📖](../blob/main/src/main/java/zgoly/meteorist/modules/SlotClick.java)

### Module that automates clicking on slots.

+ #### Action Mode
  Defines what kind of action to execute when clicking.
  + Class name: `EnumSetting`
  + Available values: `PICKUP`, `QUICK_MOVE`, `SWAP`, `CLONE`, `THROW`, `QUICK_CRAFT`, `PICKUP_ALL`
  + <u>Default value</u>: `PICKUP`

+ #### Clicking Button
  The mouse button to be used for clicking a slot.
  + Class name: `EnumSetting`
  + Available values: `LeftMouse`, `RightMouse`
  + <u>Default value</u>: `LeftMouse`

+ #### Containers
  Determines the type of containers that can be interacted with.
  + Class name: `ScreenHandlerListSetting`

+ #### Item Filtering Mode
  Defines how items will be filtered when interacting with slots.
  + Class name: `EnumSetting`
  + Available values: `Whitelist`, `Blacklist`, `None`
  + <u>Default value</u>: `Whitelist`

+ #### Item Whitelist
  List of items that should be selected if filtering mode is set to Whitelist.
  + Class name: `ItemListSetting`
  + <u>Default value</u>: 

+ #### Item Blacklist
  List of items that should be ignored if filtering mode is set to Blacklist.
  + Class name: `ItemListSetting`
  + <u>Default value</u>: 

+ #### Slot Mode
  Determines how slots will be selected for interaction.
  + Class name: `EnumSetting`
  + Available values: `Default`, `All`
  + <u>Default value</u>: `Default`

+ #### Slots To Click
  Specific slots that should be interacted with when selection mode is set to Default.
  + Class name: `StringSetting`
  + <u>Default string</u>: `1-27`

+ #### Slots Limitation
  Defines the slot limitation. For example, when using 'MAIN_START', all slots will be limited to the inventory beginning.
  + Class name: `EnumSetting`
  + Available values: `HOTBAR_START`, `HOTBAR_END`, `OFFHAND`, `MAIN_START`, `MAIN_END`, `ARMOR_START`, `ARMOR_END`
  + <u>Default value</u>: `MAIN_START`

+ #### Ignore Empty Slots
  Determines if empty slots should be skipped.
  + Class name: `BoolSetting`
  + <u>Default value</u>: `true`

+ #### Slot Click Delay
  The delay in milliseconds between individual slot clicks.
  + Class name: `IntSetting`
  + Min value: `-2147483648`
  + Min slider value: `0`
  + <u>Default value</u>: `50`
  + Max value: `2147483647`
  + Max slider value: `1000`

+ #### Iteration Delay
  The delay in milliseconds between each full iteration of slot clicks.
  + Class name: `IntSetting`
  + Min value: `-2147483648`
  + Min slider value: `0`
  + <u>Default value</u>: `50`
  + Max value: `2147483647`
  + Max slider value: `1000`

[Go back to module ⬆️](#slot-click)
***


## Z Aimbot

[Go back to category ⬆️](#meteorist) | [Open class source code 📖](../blob/main/src/main/java/zgoly/meteorist/modules/ZAimbot.java)

### Smart aimbot that takes many settings into account when targeting.

+ #### Entities
  Specifies the entity types to aim at.
  + Class name: `EntityTypeListSetting`

+ #### Range
  Maximum distance to target entities.
  + Class name: `DoubleSetting`
  + Min value: `0.0`
  + Min slider value: `0.0`
  + <u>Default value</u>: `4.5`
  + Max value: `Infinity`
  + Max slider value: `10.0`

+ #### Priority
  Sorting method to prioritize targets within range.
  + Class name: `EnumSetting`
  + Available values: `LowestDistance`, `HighestDistance`, `LowestHealth`, `HighestHealth`, `ClosestAngle`
  + <u>Default value</u>: `ClosestAngle`

+ #### Ignore Babies
  Prevents aiming at baby variants of mobs.
  + Class name: `BoolSetting`
  + <u>Default value</u>: `true`

+ #### Ignore Named
  Prevents aiming at named mobs.
  + Class name: `BoolSetting`
  + <u>Default value</u>: `false`

+ #### Ignore Passive
  Allows aiming at passive mobs only if they target you.
  + Class name: `BoolSetting`
  + <u>Default value</u>: `true`

+ #### Ignore Tamed
  Prevents aiming at tamed mobs.
  + Class name: `BoolSetting`
  + <u>Default value</u>: `false`

+ #### Ignore Friends
  Prevents aiming at players on your friends list.
  + Class name: `BoolSetting`
  + <u>Default value</u>: `true`

+ #### Aim Target
  Part of the target entity's body to aim at.
  + Class name: `EnumSetting`
  + Available values: `Head`, `Body`, `Feet`
  + <u>Default value</u>: `Head`

+ #### Instant Aim
  Aim at the target entity instantly.
  + Class name: `BoolSetting`
  + <u>Default value</u>: `false`

+ #### Sync Speed With Cooldown
  Synchronize aim speed with attack cooldown progress.
  + Class name: `BoolSetting`
  + <u>Default value</u>: `false`

+ #### Speed
  Speed at which to adjust aim.
  + Class name: `DoubleSetting`
  + Min value: `0.0`
  + Min slider value: `0.1`
  + <u>Default value</u>: `1.0`
  + Max value: `Infinity`
  + Max slider value: `10.0`

+ #### Target Movement Prediction
  Amount to predict the target's movement when aiming.
  + Class name: `DoubleSetting`
  + Min value: `0.0`
  + Min slider value: `0.0`
  + <u>Default value</u>: `0.0`
  + Max value: `Infinity`
  + Max slider value: `20.0`

+ #### Use Fov Range
  Restrict aiming to entities within the specified FOV.
  + Class name: `BoolSetting`
  + <u>Default value</u>: `true`

+ #### Fov Range
  Maximum Field of View (FOV) range for targeting entities.
  + Class name: `DoubleSetting`
  + Min value: `-Infinity`
  + Min slider value: `0.0`
  + <u>Default value</u>: `90.0`
  + Max value: `Infinity`
  + Max slider value: `180.0`

+ #### Ignore Walls
  Allow aiming through walls.
  + Class name: `BoolSetting`
  + <u>Default value</u>: `false`

[Go back to module ⬆️](#z-aimbot)
***


## Z Kill Aura

[Go back to category ⬆️](#meteorist) | [Open class source code 📖](../blob/main/src/main/java/zgoly/meteorist/modules/ZKillaura.java)

### Killaura which only attacks target if you aim at it.

+ #### Entities
  Specifies the entity types to target for attack.
  + Class name: `EntityTypeListSetting`

+ #### Range
  Defines the maximum range for attacking a target entity.
  + Class name: `DoubleSetting`
  + Min value: `0.0`
  + Min slider value: `0.0`
  + <u>Default value</u>: `4.5`
  + Max value: `Infinity`
  + Max slider value: `6.0`

+ #### Ignore Babies
  Prevents attacking baby variants of mobs.
  + Class name: `BoolSetting`
  + <u>Default value</u>: `true`

+ #### Ignore Named
  Prevents attacking named mobs.
  + Class name: `BoolSetting`
  + <u>Default value</u>: `false`

+ #### Ignore Passive
  Allows attacking passive mobs only if they target you.
  + Class name: `BoolSetting`
  + <u>Default value</u>: `true`

+ #### Ignore Tamed
  Prevents attacking tamed mobs.
  + Class name: `BoolSetting`
  + <u>Default value</u>: `false`

+ #### Ignore Friends
  Prevents attacking players on your friends list.
  + Class name: `BoolSetting`
  + <u>Default value</u>: `true`

+ #### Ignore Walls
  Allows attacking through walls.
  + Class name: `BoolSetting`
  + <u>Default value</u>: `false`

+ #### On Fall Mode
  Chooses an attack strategy when falling to maximize critical damage.
  + Class name: `EnumSetting`
  + Available values: `None`, `Value`, `RandomValue`
  + <u>Default value</u>: `Value`

+ #### On Fall Value
  Defines a specific value for attacking while falling.
  + Class name: `DoubleSetting`
  + Min value: `0.0`
  + Min slider value: `0.0`
  + <u>Default value</u>: `0.25`
  + Max value: `Infinity`
  + Max slider value: `1.0`

+ #### On Fall Min Random Value
  Specifies the minimum randomized value for attacking while falling.
  + Class name: `DoubleSetting`
  + Min value: `0.0`
  + Min slider value: `0.0`
  + <u>Default value</u>: `0.2`
  + Max value: `Infinity`
  + Max slider value: `1.0`

+ #### On Fall Max Random Value
  Specifies the maximum randomized value for attacking while falling.
  + Class name: `DoubleSetting`
  + Min value: `0.0`
  + Min slider value: `0.0`
  + <u>Default value</u>: `0.4`
  + Max value: `Infinity`
  + Max slider value: `1.0`

+ #### Hit Speed Mode
  Selects a hit speed mode for attacking.
  + Class name: `EnumSetting`
  + Available values: `None`, `Value`, `RandomValue`
  + <u>Default value</u>: `Value`

+ #### Hit Speed Value
  Defines a specific hit speed value for attacking.
  + Class name: `DoubleSetting`
  + Min value: `-Infinity`
  + Min slider value: `-10.0`
  + <u>Default value</u>: `0.0`
  + Max value: `Infinity`
  + Max slider value: `10.0`

+ #### Hit Speed Min Random Value
  Specifies the minimum randomized hit speed value.
  + Class name: `DoubleSetting`
  + Min value: `-Infinity`
  + Min slider value: `-10.0`
  + <u>Default value</u>: `0.0`
  + Max value: `Infinity`
  + Max slider value: `10.0`

+ #### Hit Speed Max Random Value
  Specifies the maximum randomized hit speed value.
  + Class name: `DoubleSetting`
  + Min value: `-Infinity`
  + Min slider value: `-10.0`
  + <u>Default value</u>: `0.0`
  + Max value: `Infinity`
  + Max slider value: `10.0`

+ #### Swing Hand
  Makes hand swing visible client-side.
  + Class name: `BoolSetting`
  + <u>Default value</u>: `true`

[Go back to module ⬆️](#z-kill-aura)