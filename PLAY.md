# John Sword Coop

1. Extract the ZIP and open **John Sword Coop.exe**. Everyone in the group uses the same John Sword Coop package and Steam game build.
2. Click **Install & play**. The launcher finds the Steam install, applies any configured updates, and opens Half Sword through Steam.
3. At the top of Half Sword's main menu, choose **Multiplayer** and host a **friends-only Steam lobby**. Use **Shift+Tab** to invite friends, or have them join you from Steam Friends.

Steam relay connections require no port forwarding. The lobby rejects a different John Sword Coop release, including through a Steam invite. The mismatch message tells you when your version or the host's version is older.

## Steam game versions

The default public branch of Half Sword 0.6.1.5 (Steam build 24185754) uses John Sword Coop v0.9.39. The optional Half Sword 0.7.0.4 branch (Steam build 26820056) uses John Sword Coop v0.9.38. The launcher selects the package for the game you have installed. Everyone in a lobby needs the same Steam build and the same John Sword Coop version.

The Crypts modes and weapon weight setting require Half Sword 0.7. Half Sword recommends separate saves for each game version. If the launcher shows **Steam build help**, click it to see the detected build and recovery steps.

The launcher checks each mod package against the game build Steam actually installed. **Check for updates** can update the launcher even when no mod package is ready for the installed build.

## Ready up

Guests click **Ready up** on the lobby overview. Its brass frame pulses until you are ready, then the button turns green. Click **Ready · Undo** to change your mind. **Match details** opens the full setup. The host can start once every guest is connected to the game session and ready. If someone is still joining or unready after 15 seconds, the host can click **Force start**.

Press **Escape** for Half Sword’s pause menu. Open **Settings** in Half Sword’s pause menu. In the Options book, **Players** shows the session roster, **Change Loadout** is available when match rules allow it, and **Mod Settings** contains voice options and **HUD size**. In the lobby’s **Settings**, turn **Join sound** on or off.

## Host mods

When the host shares supported asset PAKs or a modpack, review the files in the lobby and choose **Download and install**. John Sword Coop downloads the files directly from the host through Steam, verifies them, then restarts Half Sword and rejoins the same lobby.

For UE4SS scripts, DLLs, stock asset replacements, or conflicting local copies, use the publisher's instructions to match the host's setup. The prompt includes the host's download page when one is available.

Hosts can set mod_download_page under [mod] in HSMMod.ini to share a Half Sword Nexus Mods page or a GitHub Releases page. Guests choose whether to open the page and install the files.

## Play again

During the final results countdown in a player-hosted Steam match, the host can click **Play again** or press **F6**. Everyone returns to the same lobby with its current mode, map, and rules. Guests click **Ready up** again, then the host can start the next match.

## Rejoin after a disconnect

When the Steam connection drops and the same host is still in the lobby, the mod attempts to reconnect. You can also use **Join Game** from Steam Friends. The host holds a disconnected player's seat for up to a minute. Rejoin under the same Steam account to reclaim it and keep the assigned team. In an active match, the player waits for their next eligible spawn. Active Crypts runs use their normal exit flow.

## Play against AI

Open the **Co-op** mode tab and select **Survival** or **Zombies**. Zombies supports stock arenas through the **Maps** tab. The host can set AI opponents per wave below the player roster or choose **Auto** for normal scaling. **AI difficulty** changes enemy equipment tiers. In Survival, the host can add up to four AI allies. Allies and opponents share a ten-bot limit. **2 vs 6** and **4 vs 8** set the human seat limit and the number of AI opponents when the current party fits.

In Duel, Last Man Standing, and Team Duel, use **AI fighters** to fill combat slots. In Team Duel, AI join the smaller teams. Only Steam players take lobby seats or use the ready check.

## Persistent Co-op

Persistent Co-op is selected when you host a lobby. Under the player roster, use **AI allies** to add up to four NPC fighters to your side, based on the room left after opponents spawn. Click **Choose campaign** to open the campaign picker. Saved campaign cards show the name, date, and progress available from the checkpoint. Choose an existing campaign or give **New campaign** a name to begin in a separate slot. Continue with the same host to use that host's checkpoints.

The campaign checkpoints after completed encounters. If the current checkpoint cannot load and the previous one is valid, choose **Recover previous checkpoint** in the picker. If you leave mid-fight, resume from the most recent valid Tavern checkpoint. A guest gets a fresh character the first time they join each campaign. The host saves that guest’s character and equipment alongside the campaign, keyed to their Steam account. The guest’s PC keeps additional career progress for that campaign.

Normally one-on-one Progression fights bring one opponent per participating player, up to ten opponents. Encounters designed for multiple enemies keep their original lineup.

## Go On after a fight

At the end of a Progression round, press **G** once to ready up. The party advances as soon as everyone is ready. Hold **G** for five seconds to advance while someone is still unready.

In the co-op Tavern, press **G** to ready up for the next fight. The host can see who is ready on the Fight menu. The chosen fight starts once everyone is ready. After the host has chosen, anyone can hold **G** for five seconds to start early.

Between rounds of the same Progression encounter, each player’s health and injured body parts recover to at least 50%.

## Choose a class

The **Classes** tab shows an emblem by each class and a larger view of the selected emblem. The stats and role description explain how it plays. In the **Forge**, choose a **Body** of Human, Zombie, or Skeleton. Custom bodies apply when the host enables **Unrestricted Classes** outside Progression.

## Party and team rules

In **One Crossbow**, hosts can set a **Head start** to give the other fighters time to run before the crossbow holder can act. In supported team modes, **Giants** gives each team one larger fighter who keeps their weapons and spawns without armour.

## Host combat settings

Open **Lobby → Rules → Combat**. **Friendly damage** is on by default in player-hosted co-op. The host can toggle it off so teammates cannot hurt each other. The host can choose a **Gore rate** and **Bone snapping** value or inherit the host's Half Sword settings. The lobby applies the host's choice to every player and resumes each player's own values when they leave. The mod shares fighter injuries and wound paint for the current life. Late joiners can catch up on the 12 most recent wound marks per fighter. Half Sword renders short-lived particles and floor decals on each machine.

## Reports

Choose **Save Bug Report** in multiplayer, or type a description after **/bug** in chat. Use **Save & View** to review the text report locally. The launcher's **Reports** button opens `%LOCALAPPDATA%\JohnSwordCoop\Reports`. Under that folder, look in `Crashes\Game` for game crashes, `Crashes\Launcher` for launcher crashes, and `Logs` for the rolling `JohnSwordCoop.log`. To report a crash, share the `JohnSwordCoop-*-Crash-*.txt` file from the affected PC. It may take a few seconds to appear after the game closes. Reports stay on that PC until you share them.

## Proximity voice

New installs receive proximity voice with the microphone off. Enable **Push to talk** in Voice settings, then hold **Caps Lock** to speak. Older **V** bindings move to Caps Lock once. In **Proximity** mode, voices pan left or right and fade with distance. Incoming voices use a louder shout effect with a short echo. The microphone lights up on your HUD while your voice is being sent.

Open **Voice** from the lobby’s **Settings** or **Esc → Settings → Mod Settings**, then pick your recording device and use **Hear Myself** to check it. If you already had an HSMMod configuration, select **Proximity** in its Voice Chat settings.

## Check for updates

Click **Check for updates** to update the launcher and the mod from the configured GitHub feed. If the mod is missing and Half Sword is on a supported Steam build, this also installs it. The launcher restarts when it replaces its own executable. Close Half Sword to update the installed mod.

The launcher shows both versions. The update button is green and reads **Up to Date** when both are confirmed current. It is red and reads **Update Available** when either has a compatible update. Hover to see **Check for updates**. If your copy predates launcher self-updates, download the current launcher once. Future launcher updates use the same button.

## Install details

This package includes John Sword Coop **v0.9.38** for Half Sword Steam build **26820056**. The launcher displays the installed version and Steam build. If a Steam update makes your mod incompatible, use a mod release targeting the new build.

To return to standard Half Sword, close the game, click **Remove mod**, and launch from Steam. Existing HSMMod settings are kept for later installs.

HSMMod is by Dudiebug and contributors. This is an unofficial fan project. [Upstream base release](https://github.com/Dudiebug/halfsword-multiplayer-mod/releases/tag/v0.8.4) · [Upstream features and fixes](https://github.com/Dudiebug/halfsword-multiplayer-mod/releases/tag/v0.9.0)

Launcher screenshot by IGooood. [Original screenshot on Steam](https://steamcommunity.com/sharedfiles/filedetails/?id=3664914942)

Multiplayer lobby artwork by Rob Jenkins (Rob Jenx), *Agincourt*. Used with permission. [Artist's portfolio](https://robjenx.artstation.com/)

Main-menu screenshot by Kireo. [Original screenshot on Steam](https://steamcommunity.com/sharedfiles/filedetails/?id=3656791568)
