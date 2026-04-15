# Radar Minimap UI

The Radar was a prototype feature I built to test an alternative approach for enemy detection and gameplay objective signaling for players in Shrapnel. The UI below is a bit busy, because it's still using the legacy system at the same time as the radar, but does show it in action:

<img width="1612" height="903" alt="image" src="https://github.com/user-attachments/assets/8cb5336e-1290-4baf-aa8d-14ae4e32c789" />

## Usage Directions:
1. Recognize that this is a tool built for a specific game, and suffers from some tight coupling. You will not be able to use it out-of-the-box (and doing so would also infringe on NeonMachine's copyright). Feel free to take a look around however to consider how you might approach this problem in your own projects. You will likely have to debug a bit. I was working on a less coupled version for the second prototype (files included), but it's not finished. The most complete version of the feature is 'WBP_RadarBackup.uasset'

2. This Repo has all of the blueprints, curves, structs, and materials for the Radar UI. It does not include the proprietary code that the radar references to get information such as: Enemy character class (team, sigma carried, gunfire events), Sigma pickup item class (sigma location, quantity, ownership, etc.)

---
Radar Game UI -- Created for Neonmachine. displayed with Permission.
