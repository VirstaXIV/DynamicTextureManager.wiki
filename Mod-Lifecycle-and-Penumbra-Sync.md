# Mod Lifecycle and Penumbra Sync

How generated overlay mods stay in step with Penumbra outside the build itself: auto-rebuild after edits, reacting to changes made *inside* Penumbra, orphan handling, and the enable-state/priority plumbing the UI shows per canvas group. Implementation: `ModGeneration/OverlayModManager.PenumbraSync.cs` (the build half of the same class is [[The Composite and Build Pipeline]]).

Every generated mod lives under the Penumbra mod root as `DTM_<incognito>`; the canvas group records its directory in `OutputModDirectory`, which doubles as the "is built" flag.

## Auto-rebuild: `QueueAutoApply`

Every edit queues a debounced rebuild — 1500 ms, only when **Auto Reload** is on and only for canvas groups that already have a built mod. The framework-update handler fires it once the delay elapses and no build is running; a group deleted in the meantime is skipped. Rapid slider edits therefore collapse into one rebuild after the user pauses.

## Reacting to Penumbra events

Penumbra's IPC events keep the plugin's build state honest instead of trusting it blindly:

- **Mod deleted in Penumbra** (`OnPenumbraModDeleted`) — the matching canvas group is marked as not built (`OutputModDirectory` and `LastBuiltHash` cleared), so the next apply is a fresh build instead of a reload of a ghost.
- **Mod directory renamed** (`OnPenumbraModMoved`) — the group follows the new directory name. (A renamed mod also loses the `DTM_` prefix match, which is why generated-file detection checks tracked directories first — see the poisoning discussion on the pipeline page.)
- **Canvas group deleted** (`OnDTextureChanged`) — with the *Delete mod with canvas group* setting on, the generated mod is deleted from Penumbra and disk along with it.
- **Startup reconcile** (`ReconcileMissingMods`) — build state is cleared for mods deleted while the game was off, by checking every recorded directory against Penumbra's mod list once.

## Orphans

`GetOrphanedMods` lists `DTM_`-prefixed mods in Penumbra that **no canvas group claims** — leftovers from deleted configs or older versions. The list is cached for 5 s for UI use and orphans are *never auto-deleted*; `DeleteOrphan` removes one explicitly from the settings UI.

## Enable state and priority queries

The selector grays out disabled entries every frame, so state queries are cached in tiers:

- `IsModEnabled` answers from a **bulk query** — all mod enabled-states of the player's collection in one IPC call (`GetAllEnabledStates`), cached for 1 s.
- `QueryModState` fetches one mod's settings with the collection name for the header display, cached for 500 ms.
- `SetModEnabled` flips the mod in the player's collection and redraws the player; every mutation (and every Penumbra event above) drops the caches.

Priority: `EffectivePriority` is the group's own priority if set, else the global default (`OverlayPriority`). `SetModPriority` stores the group value and pushes it to Penumbra immediately when the mod is built; the build also re-ensures enabled state and priority on **every** apply, so a failed or reverted setting cannot leave the mod built but invisible forever.

## Deletion

`DeleteMod` removes the generated mod from Penumbra and disk, clears the group's build state, and treats "already gone" (`ModMissing`/`NothingChanged`) as success — deleting twice is not an error.
