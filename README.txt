WORMS ULTIMATE MAYHEM - AI COMMUNITY PATCH v1.2
Unofficial community patch for the supported Windows EXE.
This cumulative release includes the v1.0 and v1.1 fixes and the latest AI improvements.
It is a community gameplay test build, not an official Team17 update.

ALL CHANGES
===========

1. HOMING MISSILE
   Corrects the AI homing missile aiming bug in which the worm aimed straight
   ahead rather than using the intended launch angle.

2. CAMERA DURING AI TURNS
   Enables the normal camera rotation controls during local AI turns, including
   while the AI is moving. The AI retains control of its worm, and human-turn
   controls remain unchanged by design. The original mine factory and falling
   weapon, health, utility and mystery crate camera views are preserved.
   Special scripted cameras are not intentionally changed.

3. ADDITIONAL AI WEAPONS
   Adds candidate selection for four previously unused weapon types:
   - No More Nails: the AI can select and use it through the game's native planner.
   - Weapon Factory: supported custom weapons are classified at runtime as
     launched/projectile, thrown, homing or airstrike-style weapons; supported
     impact, fixed-timer and adjustable-timer variants use the corresponding
     native aiming and firing methods. Unsupported combinations are skipped,
     rather than deliberately selecting an incompatible firing method.
   - Alien Abduction: the AI checks for overhead obstructions and nearby allies
     before considering an abduction. It targets eligible exposed enemy worms;
     the original abduction and return/drop behaviour is retained.
   - Sentry Gun: the AI scores suitable positions with at least two visible
     enemy worms, prioritising spots with more visible enemies. It can consider
     movement to a nearby clearer placement position, checks ground and overhead
     clearance, and waits for the deployment/facing action before firing the
     placement command. The native sentry mechanics remain in use.
   Availability, inventory, weapon schemes and the original difficulty-weighted
   decision making still apply. These additions do not grant unlimited weapons.

4. CRATE COLLECTION
   Nearby weapon, health, utility and mystery crates receive much higher
   priority, regardless of the worm's current health or weapon stock. The AI
   ranks nearby crates by distance and prefers normal ground routes. Time
   remaining, genuine pickup availability and the movement planner's feasibility
   checks continue to matter. Distant crates retain profile-based weighting;
   the AI also gives additional consideration to low weapon/utility stock and
   health needs. The AI may skip a crate if a safe, timely route is unavailable.

5. FORWARD JUMPS AND BACKFLIPS
   Enables both the forward-jump and backflip options in the movement planner
   for all five CPU difficulty levels in supported multiplayer-style matches.
   The AI still chooses routes using the native planning system; it does not
   perform flips on every turn or gain new movement physics.

6. GROUND-FIRST MOVEMENT AND JETPACK
   Favours ordinary walking, jumping and flipping over using a Jetpack.
   Restores the walking-only first pass for crate candidates and adds a second
   native ground-route attempt for otherwise rejected crate routes. A terrain
   check considers clear, continuously supported ground at any elevation,
   including rooftop or platform routes. If the planner fails on terrain that
   appears walkable, the AI may choose a different action rather than spend
   a Jetpack unnecessarily.
   Jetpack candidates are considered as a fallback for otherwise inaccessible
   destinations, gaps, significant elevation changes and blocked routes, when
   the utility is available. The improved flight planner tests trajectory,
   clearance, landing, range and remaining turn time. Neither a successful route
   nor a crate pickup is guaranteed on every terrain layout.

7. DIFFICULTIES AND STORY MISSIONS
   Added AI options are available across all five CPU difficulties where the
   game allows the relevant weapon or utility. The native difficulty profiles
   and their weapon/decision weighting remain in use. Enhanced AI behaviour is
   gated to the game's multiplayer-style mode to preserve original story mission
   AI logic; the existing homing missile and AI-turn camera fixes are retained.
   The full campaign has not been regression-tested.

COMPATIBILITY AND TEST STATUS
=============================
Recommended for local multiplayer/custom matches with CPU teams.
The homing missile fix, AI-turn camera rotation, expanded weapon use (including
sentry placement) and preceding crate-priority behaviour were reported working
during development. The latest ground-first improvement and complete gameplay
coverage across every CPU difficulty, map, mission and weapon combination have
not been fully play-tested. This release reproduces the exact latest test EXE.
The patcher has been checked against all three supported input files and produces
the same byte-for-byte verified executable. LAN and online multiplayer have not
been verified, and this patch is not intended to change network behaviour.

SUPPORTED INPUTS
================
The patcher accepts the exact original supported Windows build, the v1.0 homing
missile patched build, or the v1.1 homing missile + camera patched build.
It checks the actual file contents by SHA-256, not the filename. File names with
numeric suffixes, such as a browser download copy, are acceptable as inputs if
the contents match. Other executable versions are deliberately rejected.

INSTALLATION
============
1. Close Worms Ultimate Mayhem completely.
2. Back up WormsMayhem.exe from the game installation folder somewhere safe.
3. Extract this ZIP and open WUM_AI_Community_Patcher.html in a recent version
   of Chrome, Edge or Firefox. You do not need an internet connection.
4. Select your supported WormsMayhem.exe (original, v1.0 or v1.1).
5. Click "Verify and download patched EXE".
6. Copy the downloaded WormsMayhem.exe into your game folder and replace the
   existing executable after making the backup. The patcher already names the
   downloaded file WormsMayhem.exe; you do NOT normally need to rename it.
   Only remove a browser-added suffix if it was saved as WormsMayhem (1).exe,
   for example. The filename in the game folder must be WormsMayhem.exe.
7. Start a local match with CPU teams to try the fixes.
8. To uninstall, close the game and restore your original backed-up EXE.

The patcher runs locally in your browser. It neither uploads your EXE nor sends
data to a server, and it does not modify the selected source file. The ZIP
contains only the HTML patcher and this README, not the full game or its
executable. A compatible copy of the game is required.

VERIFICATION
============
Original supported EXE SHA-256:
c0446a69b632161c9d2b65fe2f46e613c8b2068b351d3e8bb25307f9c270a68d
v1.0 homing-only EXE SHA-256:
d58c8409c52725e66b9ed197fde936d4570de81765268b8a63b84f3e132a6e17
v1.1 homing + camera EXE SHA-256:
e51545077bbb4d9b1d55eb419fba28358554401dc6d0a8209347432120fb3201
v1.2 output SHA-256:
a01872006dde77ebb3b24470030384619daed5020c87badc7eec5fa7c886f8cf
Output size: 5724160 bytes.
