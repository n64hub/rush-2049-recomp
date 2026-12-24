# runtime-patches

This game's changes to the submodules, applied by `tools/apply_runtime_patches.sh` on top of N64Recomp-browser's
patches, in order of name. A new change is a new file per submodule, numbered after that submodule's highest, with a
line here. A change one of N64Recomp-browser's forks takes in no longer applies after its patch: the script skips it,
saying it is there already, and it goes, with its line, when the pin moves onto the release that has it.

```
N64ModernRuntime-0001  one AI event per buffer played
N64ModernRuntime-0002  set_vi_rate for frame rates above 60; high-resolution VI timer on Windows
N64ModernRuntime-0003  a setting the file leaves out or holds as another type (a launcher's or a hand-edited
                       graphics.json) takes its default where the option has its own parser, which threw on it and ended
                       the program at startup (Downsampling Quality); a settings file that isn't an object counts as
                       unreadable
RecompFrontend-0001    built-in texture packs (the hi-res font and title)
RecompFrontend-0002    the Rewind input
RecompFrontend-0003    multiplayer mode: a controller joins as the next player on its first button press, the keyboard
                       stays with player 1, and a new controller's profile copies the single-player bindings
RecompFrontend-0004    a controller that disconnects and comes back is its player's again; the log names each controller
RecompFrontend-0005    a saved controller is matched to the connected one again (loaded with no hash, none ever was), so
                       its profile's bindings come back each session; the log says if a controller is known or new
RecompFrontend-0006    a player whose controller is the same kind as an earlier player's gets a numbered profile of
                       their own (made from the kind's), so two players on one kind of controller don't share bindings
RecompFrontend-0007    set_cursor_always_visible: the cursor stays shown while a controller or the keyboard is used (it
                       still hides while the cursor is locked for mouse aiming)
RecompFrontend-0008    set_cursor_shown_while_moving: the cursor shows while the mouse moves, whatever input was last,
                       and hides after two seconds still; the cursor's state is set every frame, not only on an event
RecompFrontend-0009    the first press that joins a controller joins every connected one that isn't a player yet, in
                       the order they were connected, so the second controller plugged in is player 2 as on a console
plume-0005             a query pool read of only the queries written (Vulkan calls a read with an unwritten one not ready)
rt64-0001              viewports with left and right edge origins (split screen); fill-rect fix
rt64-0003              GPU timings for --gpu-profile, split into the parts of each pass (none read on the web)
rt64-0004              one barrier call around all of a frame's buffer uploads, not one per uploader
rt64-0005              every slot of the texture set holds a live texture: the blank tile texture in a new set's slots
                       and an evicted texture's, which eviction marks changed (a tile whose texture missed the cache
                       read slot 0, never written or left on a deleted texture)
rt64-0006              a fill rect's clear clamped to its target (a rect ending on the scissor's edge is a pixel wider)
rt64-0008              G_CULLDL: a display list whose bounding box lies wholly off one side of the view (as RT64 widens
                       it, and a quarter more each way) or behind the camera ends there, as on an N64; RT64 drew it all
rt64-0009              see-through surfaces (blended, Z compare without Z update) drawn at least the game's number of
                       display lists deep go after the rest of their 3D view, in their own order (See-Through Order),
                       with each call's textures still taken from TMEM as the calls before it in the game's order left it
rt64-0010              those see-through surfaces go in after the last other call as deep, not at the end of the view, so
                       a shallower call drawn after them (an effect, a Ghost Race's arrows) is still drawn after them
rt64-0011              and among themselves picture by picture (a call's triangles that share corners), far to near by
                       each picture's farthest corner, a call drawn as one call per run of its pictures in that order
rt64-0012              setExtendedAspectFull: while the game says so, the extended GBI origins reach the window's edges
                       as at Expand, whatever the HUD Placement (split screen at the full width of a wide window, and the
                       menus' mirrored background past 16:9)
rt64-0013              split screen's CPU cost: a texture whose bytes all came from one load is hashed once per full
                       sync, not once per view, and a list drawn without render to RAM ends its full sync (loads,
                       texture uploads, submission) on a thread of its own while the next list is recorded
rt64-0014              split screen's frame matching: scenes (one a view) whose matrices, tiles and projections are
                       apart are matched against the last frame's at once, each on a thread
rt64-0015              split screen's list thread: FixedRect inline, a triangle's texcoord bounds taken once, a vertex
                       load's arrays grown once, and the viewport rect rounded without a library call
rt64-0016              rt64-0013's sync thread replays a list's loads from a copy of the bytes they read, made before the
                       game is told the RDP is done, and presents and runs VI updates only while no list is being
                       recorded; a texture hash found in a full sync is forgotten where render to RAM writes RDRAM in it,
                       and its key covers the bytes an odd row's hash reads past the row
rt64-0017              a camera cut is a turn of more than 45 degrees about any axis, not only of the way the camera looks:
                       the attract race's overhead cameras cut by rolling the picture (src/camera_view.cpp)
```
