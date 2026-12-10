# Iteration 001: Design requirements

Concise user prompts for this design-only iteration:

- Develop `DESIGN.md` by asking questions rather than guessing requirements.
- Add a controllable 3D person: WASD or arrow-key movement and strafing,
  mouse-controlled camera, and forward input moving toward the camera's aim.
- Keep adding confirmed requirements to the design; do not start the application
  yet.
- Use a 3D world with plain land for now.
- Use one HTML page with everything embedded and no transpiler.
- Store each user's data in browser `localStorage`.
- Show the 3D view first, with a corner button to show list views.
- Treat the content as a revision list of notes rather than todos.
- Keep concise prompts for each commit or iteration in `prompt-logs`.
- Consider a Minecraft-inspired blocky character, potentially extending that
  style to everything.
- Represent todo/revise items as boxes, potentially with a 3D question mark.
- Keep box locations fixed once the 3D view loads; select a box by approaching
  and attacking it with a hammer or axe.
- On page load, place nearer-deadline items closer to the player and
  later-deadline items farther away.
- Keep boxes moving toward the player as a separate, tentative concept.
- Add a traditional UI for quick item entry with text and a deadline delay,
  potentially in days, hours, and minutes.
- Include editable revision metadata: last opened and last attempted timestamps,
  total attempts, auto delay on attempt, and remaining delay till deadline.
- After approaching and striking a box, show an in-game UI with "Attempted it",
  leave, and delay-by-one-hour actions.
- Use auto delay to calculate the next deadline after an attempt; reposition
  boxes after deadline changes relative to the original spawn, not the player's
  current location.
- Place boxes all around spawn; use distance for time to deadline and a random
  placement angle saved in item metadata so it survives refreshes.
- In 3D mode, attempting an item may randomize its placement angle; delaying it
  by one hour must preserve that angle.
- Consider appealing 3D question-mark boxes inspired by Super Mario. A box's own
  Y-axis rotation can be arbitrary and need not be saved; this is separate from
  its saved placement angle around spawn.
- Store all item metadata in browser `localStorage`; keep recording the design
  without starting implementation.
- Add a skybox, grass and land surfaces, blue water, and clouds; possibly add a
  visible sun.
- Include Minecraft-style flying birds and moving sheep that avoid item boxes.
- Keep the world daytime-only for now.
- Give each item a title and short text content with multiline support.
- Calculate the next deadline from the time of an attempt plus auto delay;
  one-hour postponement instead extends the existing deadline.
- Use seven days as the quick-add timing default; clarify which timing fields
  this applies to.
- Update last opened when item details are opened in either mode, not when
  merely shown in a list.
- Keep items repeating indefinitely, with manual delete and archive actions.
- Apply the seven-day default to auto delay on attempt only. Auto delay is
  optional per item; attempts without it fall back to seven days.
- Require a deadline and prefill its quick-add duration text field with the last
  entered duration.
- Keep deadlines running in real-world time while the page is closed.
- Add trees to the 3D view; drop shade from the current scope.
- Support first- and third-person views, switching with C.
- Use camera-relative movement, including full vertical movement when moving
  forward along the camera's aim.
- Click to capture the mouse for camera control; Esc releases it.
- Attack nearby boxes with either E or left mouse click.
- Compress far-future deadline distances; reaching a box due in seven days
  should take about 20 seconds of walking from spawn.
- Put overdue boxes on a minimum-distance ring around spawn.
- Keep box positions fixed until reload or an explicit deadline change; animate
  relocations after deadline changes.
- Randomize and save the placement angle on every attempt in 3D mode; continue
  preserving it for one-hour delays.
- Apply gravity after upward movement; ground, tree trunks, item boxes, and
  animals block the player.
- Allow free travel through or over water without swimming mechanics.
- Disable player controls and release the mouse while item/list UI is open;
  animals keep moving.
- Restart at the original spawn point on reload; consider a golf flag there as
  a spawn marker.
- Use a gamified mouse pointer in the 3D scene.
- Give traditional UI mode a static background of the 3D world rather than an
  animated scene.
- Consider uneven ground and hills; place boxes according to the ground
  elevation beneath them.
- Consider snow on the ground or on hilltops.
- Resolve the 14 listed open decisions before moving to an implementation
  iteration.
- On first use, leave the quick-add deadline blank and require entry.
- Store an authoritative absolute deadline and derive remaining time from it;
  editing the remaining duration updates the deadline.
- Allow library code embedded in the HTML, with no CDN or runtime downloads.
- Use one local dataset per browser profile/site, without in-app user accounts.
- Ask the remaining groups together rather than in separate rounds.
- Delegate the exact distance curve, minimum overdue-ring radius, and a simple
  first-iteration world-boundary policy to implementation.
- Allow attempts in traditional mode with the same angle randomization as 3D.
- Have boxes chase/approach once during page load, then remain fixed except for
  deadline events.
- Use a third-person camera behind and slightly above the character that pulls
  closer when scenery obstructs it.
- Use Project I.G.I. 1 as the gamified pointer's visual reference.
- Put the list/editor button at the top-left and use a full-screen list/editor
  over a fixed scenic background of the world.
- Include hills with scenic views of the boxes, plus snow on both ground and
  hilltops.
- Measure deadline distance horizontally from spawn; ground elevation only sets
  box height.
- Commit the design and prompt log before starting the implementation iteration.
