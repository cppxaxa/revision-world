# Design

This document grows incrementally from confirmed requirements. Undecided
behavior stays open rather than being assumed.

## Current scope

The first implementation is `index.html`. Open that file directly in a browser,
or use the published page at
<https://cppxaxa.github.io/revision-world/>.
It is self-contained: no install, build, transpiler, CDN, or runtime download.
Notes stay in that browser's `localStorage`.

Click the world to capture the mouse. WASD or the arrow keys move, Space
jumps, C switches view, `[` `]` or the scroll wheel switches weapon, E or left
click uses the equipped weapon, and Esc releases the pointer. The top-right
button opens the full-screen notes editor. A profile dropdown sits just to
its left, and again beside the Revision World title in the notes screen.

## Product direction

- The experience is a 3D world for a revision list of notes, rather than a todo
  tracker.
- Keep the terrain simple for now, with the environment described below.
- Items repeat indefinitely; attempts reschedule revision rather than finish
  the item.

## Visual direction (tentative)

- The character could have a blocky, Minecraft-inspired appearance.
- The same style could extend to the whole world and everything in it.
- Boxes should look visually appealing; 3D question-mark blocks inspired by
  Super Mario are a proposed visual reference.
- These are visual ideas, not finalized requirements.

## World and environment

- Surround the 3D world with a skybox.
- Include ground with grass and land surfaces, plus blue water.
- Include trees; shade is not part of the current design scope.
- Minecraft-style birds fly around the world.
- Sheep move around and avoid the item boxes.
- Clouds can be stood on. A cloud carries the player while they remain on it.
- The hammer can strike sheep and birds. Each needs three hits before it falls.
  A dead bird drops to the ground. After a few seconds, each dead animal
  respawns somewhere else. After the first hit, an animal tries to dodge.
  Hits are not saved.
- Include clouds; a visible sun is also a tentative addition.
- Daytime is sufficient for now; a day/night cycle is not required.

### Terrain

- Include uneven ground and hills.
- On uneven terrain, place each box vertically according to the ground
  elevation beneath it.
- Include snow on both patches of ground and hilltops.
- Hills provide scenic viewpoints from which the player can look across the
  world and see item boxes.
- Walking onto a higher step raises the character over a short approach, and
  the camera eases with that rise, instead of popping up in one frame.

## Page and navigation

- Opening the page presents the 3D view first.
- A top-right corner button opens the full-screen traditional list/editor.
  Immediately left of it, a profile dropdown and + button choose or add a
  profile. The notes screen shows the same control beside the Revision World
  title.
- The notes top bar shows how many items are in the world and how many are due
  now. The note form starts beside the list instead of below a full-width
  heading.
- While item details or the list are open, disable player movement and attacks
  and release the mouse pointer.
- While the in-game item UI is open in 3D mode, animals continue moving; the
  world does not pause.

## Item content and lifecycle

- Each item has a title and short text content with multiline support.
- Opening an item's details in either traditional or 3D mode updates its last
  opened timestamp. Merely displaying it in a list does not count as opening it.
- Items repeat indefinitely, with manual delete and archive actions.

## Traditional UI mode

- Provide a traditional UI for adding and editing todo/revision items.
- Use a full-screen list/editor over a fixed scenic view of the 3D world, not a
  frozen view of the player's current camera. The background is static rather
  than animated. Deadlines still advance in real-world time.
- Quick addition includes a title, multiline content, and a time-to-deadline
  input; days, hours, and minutes are proposed units for entering that delay.
- Every item requires a deadline. Prefill the quick-add deadline duration text
  field with the last entered duration. On first use, leave it blank and require
  the user to enter a value.
- Auto delay on attempt is optional per item and defaults to seven days. If it
  is omitted, attempting the item falls back to the seven-day auto delay.
- Allow editing the item's title, content, deadline, and revision metadata below,
  including timestamps and attempt count rather than making them read-only.
- Allow marking an item as attempted here, with the same rescheduling and
  placement-angle randomization as an attempt in 3D mode.
- Export downloads every saved profile as a JSON file. Import replaces this
  browser's saved notes with a Revision World file after confirmation. A file
  that cannot be read is rejected and leaves the saved notes unchanged.

## Revision metadata

| Field | Meaning |
| --- | --- |
| Last opened timestamp | When the item's details were last opened in either mode. |
| Last attempted timestamp | When the item was last attempted. |
| Attempt count to date | Total attempts recorded for the item. |
| Auto delay on attempt | Optional per-item duration added to the time of an attempt to calculate the next deadline; defaults and falls back to seven days when omitted. |
| Remaining delay till deadline | Calculated from the absolute deadline, rather than stored as an independent countdown. |

Deadlines follow real-world time, including while the page is closed. Remaining
time does not pause when the user leaves.

The absolute deadline timestamp is authoritative. Editing the remaining duration
updates that deadline; the displayed countdown is calculated from it.

## Technical constraints

- The application is a single HTML page with everything embedded.
- No transpiler is involved.
- Rendering libraries are allowed if their code is embedded in the HTML. Do not
  use a CDN or runtime downloads.
- Store items and their persistent metadata in the browser's `localStorage`,
  including the absolute deadline, revision metadata, and spatial placement
  angle described below. Remaining time is derived from the deadline.
- Keep several named profiles in this browser's `localStorage`. There is still
  no account and no network.

## Profiles

- A profile is a separate notebook: its own notes, deadlines, placement angles,
  and last-entered duration. The 3D boxes show only the selected profile.
- The same dropdown and + button appear in both views. In the 3D view they sit
  at the top right, immediately left of Your notes. In the notes screen they
  sit beside the Revision World title. That screen also has Delete for the
  selected profile. Rename asks for a new name, using the same uniqueness and
  length rules. The last profile cannot be deleted. Deletion is permanent
  and removes that profile's notes. The 3D view has no rename or delete control.
- Choosing a profile switches the notes list and the boxes in the world.
  Unsaved note edits must be discarded or kept before the switch.
- + asks for a name, then opens an empty profile. Names are unique ignoring
  case, and must be 1 to 40 characters.
- Notes saved before profiles become a profile named Home.

## Character and camera

- The user controls a 3D person character.
- Support both first-person and third-person views; press C to switch.
- In third-person view, follow behind and slightly above the character. Pull
  the camera closer when scenery would obstruct it.
- Keyboard movement supports WASD and the arrow keys, including strafing.
- Hold Shift to run. Walking speed still defines deadline distance.
- Press Space to jump while standing on the ground or a cloud, including while
  a movement key is held. The jump travels in that key's direction. With no
  direction key, it jumps straight up. Holding Space does not jump again until
  it is pressed after landing.
- Forward, backward, and sideways movement are relative to the camera's
  direction.
- Forward movement follows the full camera direction, including vertical
  movement when looking up or down; it is not restricted to the ground plane.
- Click the 3D view to capture the mouse for camera control. Moving the mouse
  looks around. Esc or right-click in the 3D view releases the pointer.
- Use Project I.G.I. 1 as the visual reference for the gamified pointer in the
  3D scene.
- Moving the camera alone does not move the character; forward movement requires
  pressing the forward control.
- Gravity applies: after moving upward and releasing the movement keys, the
  character falls back down rather than hovering.
- The character carries wings as a separate item. They do not replace the
  hammer or pistol.
- Closed wings stay visible on the back while the character is on the ground.
- Taking off unravels them. Landing closes them, and the spread wings hide
  completely.
- While the wings are open, the fall is slower. Looking up or down and moving
  still uses the existing vertical movement.
- Ground, tree trunks, item boxes, and living animals are solid to the player.
  Clouds are solid from above and carry the player while they stand on one.
  Each tree canopy can be stood on too, including its lower leaf tiers and a
  snow cap when that tree has one. Trees do not move the player.
  The player cannot move underground or pass through those objects.
- Allow free movement through or over water without swimming mechanics.
- On page reload, always start the player at the original spawn point rather
  than restoring their last position.
- A golf flag could mark the original spawn point (tentative).

## Item boxes and interaction

- The 3D scene contains the player and boxes.
- Each box represents a todo/revise item.
- Boxes could display a 3D question mark.
- Once the 3D view has loaded, boxes have fixed world locations while the player
  moves around, except when an item's deadline or placement angle changes.
- The hammer winds up slowly, strikes downward from top to bottom, then returns
  to a raised hold. It stays raised for 3 seconds after each use and lowers if
  it is not used again in that time.
- The player selects a box by going near it and striking it with a hammer or
  axe, using either E or left mouse click.
- `[` and `]`, or the mouse wheel, switch between the hammer and a pistol
  while the pointer is captured.
- E or left click uses whichever weapon is equipped.
- With the pistol out in third person, the camera and crosshair sit above the
  character so the body does not block the aim. The shot follows that crosshair.
- Firing the pistol turns the character to face the shot, so the held pistol
  points the same way as the bullet.
- The pistol fires a projectile with a short drop. Aimed upward, it can travel
  about 80–100 m before it lands. Ammo is unlimited and there is no reload.
- One pistol shot counts as one hammer hit on a question box or a living
  animal. Boxes still need two or three hits. Animals still need three.
- A box opens only after two or three strikes. Each strike cracks every face
  of the box and throws sparks and flying bits. The required count is stable
  for that box during the page session and is not stored as note metadata.
- Active note titles color the boxes. The token is the first word, or the first
  six letters when the title has no space. Matching ignores case. A token used
  by at least two notes can take a color. The four largest groups, in order,
  are rich gold with a pale mark, light orange with a dark mark, deep teal
  with a pale mark, and bright pink with a wine mark. Brown is not used.
  Every other box stays the original gold with a cream mark. Adding a note
  can change those colors. An overdue box keeps its color and darkens. The
  face borders and corner joints use the same color as that box's question
  mark.
- Opening the box shows an in-game item UI with its title and multiline
  content, with these actions:
- In that UI, `http` and `https` addresses in the note text are links and open
  in a new tab. The rest of the note stays plain text.
  - "Attempted it": update the last attempted timestamp, increment the attempt
    count, and calculate the next deadline from the time of the attempt plus the
    item's auto delay on attempt, falling back to seven days if omitted. Every
    attempt in either mode also randomizes its placement angle.
  - Leave: exit the item UI without marking the item as attempted.
  - Delay by 1 hr: add one hour to the existing deadline without changing the
    item's placement angle. An overdue item may therefore remain overdue.
- Striking a box does not itself mark an attempt, complete the item, or delete
  it. Closing the in-game item UI returns mouse control to the character.

## Deadline-based placement

- Remember the player's initial spawn location as the reference for box
  placement throughout the loaded 3D view.
- At page load, distribute boxes all around that spawn location. Horizontal
  distance from spawn represents time remaining until the item's deadline;
  ground elevation only determines the box's vertical position.
- Boxes with nearer deadlines appear nearer to spawn; boxes with later
  deadlines appear farther away.
- Compress the distance scale for far-future deadlines so their boxes remain
  reachable. A box due in seven days should take about 20 seconds of walking
  from spawn to reach.
- Place overdue boxes on a minimum-distance ring around spawn.
- When a deadline changes, recalculate and move the associated box relative to
  the initial spawn location, not the player's current location. This applies to
  attempts, one-hour delays, and deadline edits in the traditional UI.
- Animate the box moving to its new position after a deadline change.
- After the initial load animation, box locations stay fixed until reload or an
  explicit deadline change. The countdown alone does not move them, and they do
  not continue following the player.
- Exact distance tuning was delegated to implementation; the first-iteration
  starting values are documented below.

## Box angles and rotation

- Each item has a spatial placement angle around the initial spawn location.
  That angle may be chosen randomly.
- Persist that placement angle in the item's metadata in `localStorage` so
  refreshing the page does not randomly change its direction around spawn.
- Every attempt in either mode randomizes and saves a new placement angle as
  part of repositioning the box for its next deadline.
- Delaying an item by one hour preserves its placement angle; only its
  deadline-based distance changes.
- A box can have any rotation around its own Y axis. This decorative rotation
  is separate from its placement angle around spawn and need not be stored in
  metadata.

## Initial load animation

- Boxes perform a one-time approach/chase toward the player during page load.
- After this initial sequence, they settle at their deadline-based positions.
  They do not chase during normal play; subsequent movement only follows
  deadline events.

## First-iteration tuning (delegated)

The user delegated the exact distance curve, minimum ring radius, and a simple
world-boundary policy. These are implementation-selected starting values, not
additional user requirements.

- Express distances in unobstructed walking time so the scale remains tied to
  the chosen character speed.
- Use a two-second walking radius for the minimum/overdue ring.
- Use a bounded rational distance curve: clamp remaining days to zero, divide
  that value by the sum of that value and seven, multiply the result by 36
  walking seconds, then add the two-second minimum.
- This places a seven-day box at a 20-second walking radius and approaches a
  38-second radius for very distant deadlines.
- Use a finite circular world centered on spawn, with a boundary at a
  60-second walking radius. Block outward movement at the edge; do not wrap the
  world or generate endless terrain in this iteration.
- Elevation and obstacles can change actual route time; the deadline mapping
  uses horizontal distance, as agreed.

## Prompt logs

- Keep a `prompt-logs` folder in the repository.
- Record concise prompts used for each commit or iteration in that folder.
- Logs describe the prompts for that iteration, not an invented implementation
  or a claim that a commit was created.

## Decision status

All 14 listed design questions have user answers or explicit implementation
delegation. The sun, golf flag, and tentative visual references remain ideas as
labeled above; they are not additional unanswered questions.
