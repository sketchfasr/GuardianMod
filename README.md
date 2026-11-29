
## Guard

The original protection system now has two protection methods:

 **Classic** repeatedly sends protection to every selected player. Its **Normal** mode is the most direct option. Classic **Smart** keeps the repeated protection behavior, but adapts the interval to the number of selected players currently needing protection instead of always using the total selected player count to allow maximum protect speeds
 
 **Smarter** only sends protection to players whose live guardian shield is missing. **Normal** uses the selected speed mode, while **Smartest** also adapts the interval to the number of players currently needing protection( fastest)

 Note: Smart mode works best when the user is the one spam killing the protected players, because your client must observe the shield state changing before it can send another protection. But when another player is doing the spam killing, smart mode does not receive the protection needing player's current shield status in time and hence, the player gets killed. This happens due to network latency

The speed tables are independent for Safe, Balanced, and Extreme. The interval increases as more players need protection, reducing the chance that you go past the rate limit ceiling

 The Chart sub tab shows the active speed mode's table and explains the expected rate

### Guard speed tables

The values below are the delay between protection cycles. A lower delay means faster protection, but also increases the chance of hitting the protection RPC rate limit. The tables use the number of players currently needing protection. If more than 14 players are selected, then the mod uses the 14 player limit( because who the hell spam protecting more than 14 players anyway)

**Safe mode**

| Players | Minimum delay |
| ---: | ---: |
| 1 | 0.04s |
| 2 | 0.06s |
| 3 | 0.08s |
| 4 | 0.10s |
| 5 | 0.12s |
| 6 | 0.14s |
| 7 | 0.17s |
| 8 | 0.18s |
| 9 | 0.21s |
| 10 | 0.26s |
| 11 | 0.28s |
| 12 | 0.31s |
| 13 | 0.32s |
| 14 | 0.36s |

**Balanced mode (Recommended)**

| Players | Minimum delay |
| ---: | ---: |
| 1 | 0.03s |
| 2 | 0.05s |
| 3 | 0.07s |
| 4 | 0.09s |
| 5 | 0.11s |
| 6 | 0.13s |
| 7 | 0.16s |
| 8 | 0.17s |
| 9 | 0.20s |
| 10 | 0.25s |
| 11 | 0.27s |
| 12 | 0.30s |
| 13 | 0.31s |
| 14 | 0.35s |

**Extreme mode**

| Players | Minimum delay |
| ---: | ---: |
| 1 | 0.02s |
| 2 | 0.04s |
| 3 | 0.06s |
| 4 | 0.08s |
| 5 | 0.10s |
| 6 | 0.12s |
| 7 | 0.15s |
| 8 | 0.16s |
| 9 | 0.19s |
| 10 | 0.24s |
| 11 | 0.26s |
| 12 | 0.29s |
| 13 | 0.30s |
| 14 | 0.34s |

Extreme is the fastest option and has minimum delays. Balanced is recommended for normal use, while Safe gives the largest delay and the lowest rate limit risk( 0% risk if youre not doing any other RPC related action).

## Auto Run (WIP)

Auto Run automates the full multiplayer shield cycle in a private lobby with consenting players. It runs in four phases:

1. **Scheduling** starts once the lobby reaches Minimum player count before beginning next cycle. In the **Imposters** scheduler, you can pick random players, use the schedule table for upcoming cycles, or let players opt in with `/imp me`. In the **Guard** scheduler, you can choose to protect all living crewmates, pick a random group, or use the schedule table for the upcoming cycles. Random and scheduled impostor picks get a 10 second notice without a additional 30 second window. In `/imp me` mode, players have 30 seconds to register. The host confirms each accepted registration or tells the player why it was rejected. With 10 seconds left, Auto Run announces the registrations so far, but players can still register until the window closes. Before the 10 second notice, Auto Run sends the impostor mode, Guard target mode, protection round timer, and any scheduled names for that cycle in chat to notify others.

2. **Grinding** starts when the protection round begins. After Scheduling, Phase 2 begins. Auto Run has its own Classic / Smarter settings, sub-modes, and Safe / Balanced / Extreme speeds. When the Protection round timer runs out, protection stops and Auto Run ends the round and returns to the lobby for Phase 3.

3. **Drain reports** asks selected Drain players to report the XP they earned that round by typing something like `/XP 4.2K`. If everyone reports and at least one player needs drain rounds, Smart Drain can start early. Otherwise, Auto Run warns at 30 seconds and closes the report window at 40 seconds. If there’s no usable fresh report, it checks for rounds using the existing Smart Drain selections and reports.

4. **Draining** uses Smart Drain. When the new reports determine the round count, it uses the highest number of rounds needed and waits for the players who reported. Once the drain finishes and you’re back in the lobby, Auto Run waits for the minimum player count again before opening Scheduling for the next cycle. If Smart Drain finds no rounds to run, the cycle can finish without a drain round.

There are also commands you can optionally enable to give other players a little more control over the lobby. For example, `/GM voteban` [Player name/Friendcode] bans the player from the lobby after 3 players have voted against the player. `/GM restart` forcefully ends the entire cycle and restarts from phase 1 when configured number of players use the command in order to reset a stale problem in the cycle. Any player can use `/GM help` to get the full list of all the GM commands.

If the timer runs out during a cycle, Auto Run finishes that cycle first. Turn on **Notify others when auto run stops** if you want it to post a chat message when it finishes.

## Drain

The main Drain tab automates repeated game start, end game after 30secs and return cycles. It waits for selected players to be present before starting the next cycle and keeps unavailable selected players visible in the list( to prevent softlocking the tab).

Drain has two modes:

 **Classic** uses a manually entered number of cycles.
 **Smart** uses /XP reports from selected players to calculate how many drain rounds each player needs, then runs until the highest required number of drain rounds is complete(This mode is experimental, let me know if you encounter any bugs).

## AFK Grind

AFK Grind automates the farming, but alone and at much faster rates. It is separated into 4 phases:

1. **Lobby creation** moves from the menu or current room into a AFK grind lobby.
2. **Test round** verifies that the selected lobby method can start, end, and return correctly.
3. **Grind** runs the selected protection and local automation method.
4. **Drain**  Ends the game after the configured drain duration(Minimum is 30 seconds), then returns to the lobby.

AFK Grind supports Round and Timer stopping modes. Rounds mode stops AFK grind after the configured number of rounds and timer mode ends it after the configured timer.

AFK Grind has two methods:

 **Method 1(Classic)** uses the classic protection and kill method and its own protection and kill rate settings. **Smart** mode adjusts protections RPCs to the speed of killing. This also helps slighlty increase the maximum kills/s due to smarter use of protection RPCs. 
 **Method 2** uses the faster packet based method and is overall less complicated than method 1(Recommened).

### AFK Grind recovery

AFK Grind has several recovery methods running in the background so one bad lobby or one bad game does not mess up the whole process:

**Lobby creation recovery** retries the selected lobby creation strategy when the first attempt gets stuck or fails. If the strategy cannot finish within its deadline,AFK grind leaves the room, returns to the main menu, and starts the lobby creation phase again.

**Test-round recovery** watches the test round separately from the normal grind. If the test round never starts, never returns, or cannot prove that the selected method works, the process starts again from Phase 1.

**Disconnect/kick recovery** watches for an unexpected disconnect, kick, rate limit kick, or any other unintentional kicks. When triggered, it creates a new lobby and restarts the entire AFK Grind process from Phase 1

**Crash recovery** uses the crash watchdog to detect when the game stops responding or closes unexpectedly. A fresh game instance is started and AFK Grind resumes from Phase 1 after the new game has loaded.

**Stale process recovery** handles cases where the game is still open but the AFK process is no longer making progress/is stuck on a unfixable problem. It leaves the lobby, creates a fresh lobby, and retries.

**Method recovery** can switch between the Client sided GL and AUGL lobby methods when automatic method switching is enabled. If neither method can make a usable lobby, AFK Grind goes on standby on AUGL method and waits for a new code to appear in the glitch tab before starting the process

## Anti Nuke

This tab is espically made to stop people from destroying your glitched lobbies. Most of the features in Anti-Nuke are self explanatory, except one, which i will explain myself:

You probably already know of the vent kick exploit. Its the most widely used and reliable way to destroy lobbies, because there is no mod to prevent it directly. Guardian mod is the same, it does not have some sort of method to protect other players fromthis exploit, but what this mod does have is the ability to remove the root of the exploit: VentlationSystem.

**Prevent vent kick exploit for all players** works by immidiately removing the map upon starting the game. When the map is deleted, there is no way to use vent kick exploit as there is no VentilationSystem spawned in, meaning every vent related exploit(kick players, teleport any player to vent, immortality etc) becomes useless.

To make sure players do not get lost in the void, a lobby instance is spawned. This also keeps all the players close together and makes the shields process easier.

Note: Allow all to chat mid game will not work with this feature turned on

## Players

 Kick and ban.
 
 Set player role for the next game.
 
 Turn a player into Guardian Angel.
 
 Teleport a player to any vent
 
 Select which player's ghost chat is shown.
 
 Player specific mid game chat

 Blacklist

## Lobby

 Auto kick players above a configured lobby player count limit. The player is informed with a chat only the can see, then is kicked after 2 secs. 
 
(Self explinatory features in this tab have been skipped)

## Glitch

The Glitch tab reads AUGL's codes and refreshes every 20 secs(if i remember correctly). It contains 3 sub tabs:

 **Codes** (Self explinatory)
 **Creation** automates GL creation. It has 2 phases: Phase 1 arms the process by creating a normal official region lobby and leaving it 1.5secs later. Phase 2 selects the AUGL codes region and creates a glitch lobby.(Phase 1 is skipped when the session has already been armed by creating or joining a lobby)
 **Credits** Contains credits for AUGL

## Misc

Misc contains client side and convenience features that do not belong to a specific tab

**Show ghost chat to all** works by relaying all ghost chats through your client to all other client. There is a limit of 6 relay chats per second to prevent you from getting kicked. Example: KRUSH(Cyan) said: Ghost chat relay test

**Allow all to chat mid game** allow all players in the game to chat with eachother mid game. Useful for passing the time as a crewmate during shields. This works by calling a meeting, and ending it immidiately, which bugs out the game and the chat button does not dissapear.

**Give all players camera(lobby only)** gives every player in the lobby the influencer camera without turning them into a ghost. This feature works only if a player has not played a game/round in this session. for example, if player 1 played a game in this session but player 2 did not, using Give camera to all will appear to have made every player into a influencer on player 1's screen whereas on player 2's screen, everyone would be alive and have the influencer camera. A player must restart the game if they have played a round in this session in order to see the camera while being alive.(Very gimmicky feature, may get removed in the next update)

**Show custom XP** and **Show custom level** change what XP and level is shown on the level/XP end screen after the Victory/defeat end screen. Client sided only, do not affect your actual level or XP.

**Show custom beans** works in a similar manner, but for beans instead

**Turn on new GUI** switches the legacy GUI to the new GUI( couldnt think of actual name, so lets just call it new GUI). The red scheme is inspired from [REDACTED] menu.( name redacted because its a shitty menu that proabably also has a virus)


(Self explinatory features in this tab have been skipped)



## Tips/Rules:

Use the maximum 15 player count lobby capacity in order to get the highest rate limit ceiling. Useful to minimise the risk of rate limits( If you dont want 15 players joining your lobby, use the Auto kick feature in Lobby tab)

Dont trust AFK grind by leaving it running for multiple days without checking on it even once; its still a couple of lines of code that follows a pre determined plan at the end of the day, it bugging out is still very much possible even after all the anti stale protections.

Dont change AFK Grind settings while it is runnning, only change its settings after stopping it.

Manually doing any RPC related action while auto protect or AFK grind is running is not recommended, especially on extreme mode as the mod is already touching the rate limit ceiling.

Due to the new patch that arrived a few weeks ago, the speed of draining has decreased DRASTICALLY, especially for AFK grind. I cannot do anything about this as the minimum 30 seconds timer is server sided. So if you end the game before 30 seconds and do not get any XP, here's your answer.

This is a host ONLY mod, dont expect to be able to use auto protect in non host lobbies as it will is not possible and will lead to you getting kicked.

Removing the host only requirement from the code and using this mod to disturb lobbies is probibited.



## Credits

 Some general QoL features taken and inspired from: Sicko menu
 
 Map and lobby spawn/despawn feature and some anti nuke protections taken from: Hydra menu
 
 Skip role intro taken from: Elysium menu
 
 Some anti stale methods for AFK grind refrenced from: Sky menu
