# Snowy AutoTrade — source starter (Fabric / Minecraft 1.21.11)

## Important status
This is a **starter source project**, not a finished auto-trading mod. It saves the planned villager/input-chest/output-chest coordinates and provides `/autotrade start|stop|status`. The actual autonomous pathfinding, chest transfers, villager interaction, and repeated trade loop are TODOs. Do not use `/autotrade start` expecting the character to walk or trade yet.

A complete implementation needs a pathfinding integration (for example, a compatible Baritone build) plus careful screen/container handling. Baritone is not bundled here.

## Build on Android with Termux
1. Install a JDK 21 and unzip:
   `pkg update && pkg upgrade -y`
   `pkg install openjdk-21 unzip -y`
2. Extract this project into Termux-accessible storage.
3. `cd` into the `SnowyAutoTrade` folder.
4. Run:
   `chmod +x gradlew`
   `./gradlew build`
5. If Gradle wrapper files are missing, generate them once on a computer with Gradle installed (`gradle wrapper --gradle-version 8.14.3`) or add the standard Gradle wrapper files. Then copy the project back to the phone.
6. Output JAR, if build succeeds: `build/libs/snowy-autotrade-0.1.0.jar`

## Current commands
- `/autotrade status`
- `/autotrade start`
- `/autotrade stop`

## Planned setup commands (not implemented yet)
The next code stage should add:
- `/autotrade setvillager` while looking at the villager
- `/autotrade setinput` while looking at the input chest
- `/autotrade setoutput` while looking at the output chest
- `/autotrade settrade` while the villager trade screen is open and the desired offer is selected

## Safety / reliability requirements for the finished version
- Require the player to configure both chests and the villager explicitly.
- Check the saved dimension and verify each block/entity before interacting.
- Never dump unrelated inventory items into chests.
- Stop if the output chest is full, the villager cannot restock, a route fails, or the player opens another screen.
- Test in a single-player test world first. Some servers prohibit automation.
