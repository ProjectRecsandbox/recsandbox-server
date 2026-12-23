# RecSandbox (VR only)

Godot 4.3+ / OpenXR social VR game. No desktop or mobile mode: if no OpenXR runtime is found the game exits.

## Run (PC VR)
1. Open the project in Godot 4.3+ once (this builds the global class cache), then press Play.
2. Start your OpenXR runtime first (SteamVR, Oculus/Meta Link, WMR...) and set it as the active OpenXR runtime.

## Standalone headsets (Quest etc.)
Install the **Godot OpenXR Vendors** plugin, create an Android export preset, enable *XR Mode: OpenXR*,
Gradle build, and the `RECORD_AUDIO` + `INTERNET` permissions (needed for voice chat).

## Controls
| Input | Action |
|---|---|
| Left stick | Move (smooth) or aim+release to teleport (settings) |
| Right stick | Snap / smooth turn |
| Grip | Grab / throw. Grip with trigger released = pointing finger |
| Trigger | Curl index finger; click laser on phone |
| Raise phone toward face | Wakes the RecPhone (left hand by default) |
| Left menu button | Pin phone open |
| Touch screen with index fingertip | Tap (or laser + trigger). Thumbstick Y scrolls lists |
| Hold B, flick right stick, release | Emote wheel (Wave / Cheer / Heart / Laugh) |
| Wave your right hand above eye level | Auto wave emote |

## Multiplayer
1. All headsets on the same Wi-Fi, all running the same build.
2. Host: Phone -> Friends -> *Host Rec Center online*. The status line shows the IP to give your friends.
3. Friends: Phone -> Friends -> *Join* and type that IP.

Android export needs the `INTERNET` permission (and `RECORD_AUDIO` for voice). Playing over the internet needs
UDP 24680 forwarded on the host's router, or a VPN such as Tailscale. The host must keep the game open.
Voice is proximity-based 3D audio, range adjustable in Settings.

**FaceCall** (phone app): call anyone in the game, in any room. Their phone rings; on answer you see their
character live (head, hands, mouth) and hear them clearly. It shows the avatar, not a real camera.

How sync works: the player who has been in a room longest simulates untouched props and sends newcomers a
snapshot. Grabbing (or hitting) a prop hands its simulation to you.

## Layout
`scripts/phone.gd` (3D RecPhone + touch/laser input) · `phone_ui.gd` (all the apps) · `xr_player.gd` (locomotion/comfort)
· `hand.gd`/`hand_visual.gd` (grab/throw, articulated hands) · `net.gd`/`avatar.gd`/`voice.gd` (multiplayer)
· `rooms.gd` (Rec Center, Dorm, Sandbox) · `world.gd` (glue).

## First-time player flow
Launch -> **Main Menu** (orange patterned stage, animated bean, PLAY / SWITCH ACCOUNT / Language) ->
**Create Account** (username, password, confirm, date of birth, validation) or **Log In** ->
**3D Character Creator** (skin color + custom, tops, bottoms, shoes, hats, glasses, accessories; live rotating bean) ->
**Confirm Character** (saved to the account) -> **Orientation** (walk into the building, one activity per room) -> **Rec Center**.

Returning players are logged in automatically (Switch Account to change), keep their character, skip account/character
creation and are not forced through Orientation again. Replay it from the phone: Profile or Settings.

Accounts and characters are stored locally in `user://accounts.json` (salted, iterated SHA-256 password hashes).

## The RecPhone pocket
A visible pocket sits on your hip (left or right, adjustable height/forward/lean in Settings) with the phone inside.
1. **Reach** toward the pocket - your hand collider touching the phone makes it glow and gives a haptic tick.
2. **Squeeze GRIP** while touching and **pull up**: the phone slides out along the pocket with haptic friction,
   turns toward your hand, and the screen turns on when it comes free.
3. **Use it**: it stays attached to your hand (rotate it naturally). Raise it near your face and it grows to reading size.
   Touch with the other hand's index fingertip, or laser + trigger; thumbstick Y scrolls.
4. **Put it away**: bring it to the pocket (the rim lights up), squeeze GRIP and **release** - it slides in and the screen turns off.
   Settings -> "Phone grip": *latch* (default: stays in your hand until put away) or *hold* (only while gripping; releasing
   elsewhere drops it with physics; a dropped phone can be grabbed again or recalls to the pocket if abandoned).
The phone is never spawned by a button, and it can't pass through floors, walls or your body.
