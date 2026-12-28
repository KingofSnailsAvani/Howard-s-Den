# Howard’s Den 🦝

A fantasy-themed daily companion for habits, personal health tracking, focus, and day-to-day routines.

## Development checkpoint — 2026-12-27

Howard’s Mansion 4.1 integrates the initial four feature candidates. The subsequent 4.3 release retires the obsolete Home features and adds permanent Updates navigation without changing the existing data-store code. The existing development build reports 55 component checks passed; a fresh device receipt confirms 4.3 installed. Saved-data preservation and actual rendering performance still require device verification.

| Feature | State |
|---|---|
| Daily habit and task model | Candidate tested |
| One-tap hydration logging, undo and reload | Candidate tested |
| Opt-in health trends and accessible graphs | Candidate tested |
| ADHD rescue mode, tiny steps, focus and pause/resume | Candidate tested |
| Existing app integration of four initial features | Complete |
| Signed in-place release and device verification | 4.3 signing identity, package, version upgrade and installation independently verified; device data checks pending |
| Retire obsolete Home features (revised scope) | 4.3 source verified; old room navigation removed, existing data-store code unchanged |
| Realistic fantasy companion artwork and widgets | Graphics recovery build 4.2.1 available; device performance and widget checks pending |

77 independent behavioral tests/assertions passed across feature candidates, including the read-only routine projection and local-only migration verification. These are component checks, not device or full-app tests.

Howard’s Mansion 4.4 (build 30) is an independently compiled, unsigned candidate. It adds in-place habit/task editing and a recorded history view. It retains stable IDs and prior records; protected artwork and native libraries are unchanged. The 55 existing component assertions, 16 new behavior assertions and a synthetic DOM workflow passed. 4.4 was superseded by the signed 4.5 release.

Howard’s Mansion 4.5 (build 31) retains 4.4 and adds a widget outfit correction: the standard launcher widgets use a bounded thumbnail of the actual dressed 3D model, not a separate flat wardrobe composite. Widget provider, portrait-cache, capture-schedule and existing widget behavior checks passed against synthetic interfaces. 4.5 is signed with the original certificate and installed on the intended Android package. Physical scene rendering is confirmed; the user reports the widget appearance still requires correction. Device saved-data verification remains open.

Howard’s Mansion 4.6 (build 32) corrects the separate floating companion and wardrobe preview identified in the physical screenshot. The actual bundled dressed WebGL model rendered a transparent fitted portrait and refreshed it when a different outfit was selected. The floating companion uses that model portrait and lightweight motion; full animated 3D remains inside the app. Original APK signing identity, private release and in-place installation were verified. Physical widget appearance and saved-data checks remain pending.

Howard’s Mansion 4.7 (build 33) follows physical confirmation of the fitted floating outfit. It captures the genuine dressed 3D model in eleven 512-pixel transparent poses (idle and ten gait frames), retains one common crop, animates actual limb poses during movement, and uses lightweight native playback without background WebGL. The bundled scene and native cache tests passed; original signing identity and private paired update listing were verified. The intended Android package reports 4.7 installed; physical motion quality and saved-data checks remain pending.

Howard’s Mansion 4.8 (build 34) expands the health overview, adds an original photorealistic conservatory illustration, transparent resizable clock and city-based weather widgets, 78 non-repeating practical task ideas filtered by energy, and task-aware rescue prompts. Existing private habit and health stores and 3D scene assets are unchanged. Actual mobile Chromium workflows and existing behavioral checks passed; public weather response fields were verified. Both original APK signing identity and paired release notices were verified. Physical installation and new widget checks are pending.

Howard’s Mansion 4.9 (build 35) introduces a visibly redesigned cinematic home entrance, original photorealistic stained-glass fantasy artwork, a completion ring based on actual tasks, accessible quick actions and illustrated room portals, and an updated Today layout. Four mobile/tablet widths and actual navigation tests passed; previous health and task behavior remains tested. Original signing identity and private paired update notice verified; device feedback is pending.

Howard’s Mansion 4.10 (build 36) adds five photo-backed interactive rooms to the existing fully modeled library and three interchangeable illustrated mini-pet companions. The same real 3D Howard explores each room, and actual WebGL room actions/floor touches and mini-pet selection were tested. Native room/companion preferences remain local.

Howard’s Mansion 4.11 (build 37) adds twelve fitted articulated wardrobe pieces to a separate Blender model, themed looks, expanded swatches and four saved look slots; original Howard geometry unchanged. Eleven actual HD gait captures and live wardrobe combinations passed. Installation was verified.

Howard’s Mansion 4.12 (build 38) adds a customizable stylized 3D human avatar with movement and companion interactions, room-specific movable/recolorable 3D furnishings and lighting, an outdoor garden and forest with individually persisted plots, and a non-destructive compatible-v1 daily-record recovery. Real WebGL integration and synthetic Java/native-store tests passed, including exact original-byte backup and stale/failed writes leaving data intact. Original artwork, rigs, data format and signer retained; 4.12 installation verified, personal record recovery and visual acceptance remain pending.

Howard’s Mansion 4.13 (build 39) replaces the rough avatar face and hair primitives with CC0 artist-created human topology, UV textures and fitted hair, adds original embroidered velvet garment textures with color variants, generated botanical artwork for lightweight vegetation cards, and photographic furniture and soil materials. Actual WebGL avatar customization, room decoration, garden growth and persistence, movement, and safe daily-record recovery regression tests passed. APK signing identity, original Howard assets, native data code and paired release notice verified. Physical appearance and private record status remain pending.

Howard’s Mansion 4.14 (build 40) implements real modeled Grand Hall and Velvet Bedchamber, doorway navigation, positive mini-companion interactions, grid placement previews with undo/redo and duplicate, two artist-authored task-star reward furnishings, upright mini-pet textures, compact live customization docks, expanded fitted wardrobe and human appearance options. Original Howard model, native records and original signing identity preserved. Actual browser interaction and HD gait capture tests passed; in-place device installation confirmed. Optional offline Kokoro GGUF voice uses an isolated ARM64 native speech runtime and two opt-in verified model downloads. Actual computer synthesis and Android compile/dependency checks passed; physical Android playback remains pending.

Howard’s Mansion 4.15 (build 41) is signed with the original Android certificate. The private backup passed a byte-for-byte readback and signature check. The private paired update and its signed notice passed readback. A device receipt confirmed installation of build 41.

All eight modeled areas passed mobile-sized WebGL checks. Howard and the human avatar can climb the Grand Hall stairs, follow routes around furniture and walk to doorways. The five textured 3D companions passed selection, following and removal checks. The kitten uses a skeletal gait and the moth has animated wings. The drake, owl and fox use static meshes that follow Howard.

The revised raccoon has a tapered, moving neck, a continuous fur transition and spiral eyes. Bare and dressed views passed front, side and orbit checks. Style can restore the original model. Tests also covered wardrobe changes, 11 distinct high-resolution movement frames, widget caching, local save recovery and lossless packaging of the offline speech model. Phone performance, saved selections, existing records, widget refresh and voice playback still need device checks.

### Howard’s Mansion 4.16 · private release

Build 42 uses the existing package and signing certificate. Mobile Chromium tests at 320, 360 and 412 pixels exercised the screens extracted from the signed APK. Checks covered ordering tasks by time of day, dismissing and restoring task-specific first steps, comparing logged days across equal time periods, and saving or editing optional local reflections. The previous idea deck, native journal and data formats remain available.

The forest now has a winding trail, layered terrain and interactive lanterns. WebGL tests verified that Howard reaches the lamp before the lighting changes and walks to the gate before requesting the garden. The Android host was simulated. The original signed build 42 was published through the private paired channel. Its downloaded bytes, package identity, Android signature and signed notice passed verification. In-place installation of build 42 is now independently verified by the target Android device receipt. Record retention, widget refresh, actual performance and visual acceptance remain open.

### Howard’s Mansion 4.22 · signed candidate

Build 48 keeps the existing package, signing certificate and saved appearance format. In mobile Chromium, the player rendered with four outfits and eight hairstyles. Tests covered movement, the camera, calling Howard, hiding the player and restoring an edited profile. The WebGL wardrobe produced eleven distinct transparent frames and regenerated them after a style change.

Android framework tests with Robolectric and native graphics verified that the undocked companion uses the original animated sprite while the HD frames load. Tests also covered recovery after a wardrobe change and loading all twelve player models from the APK. Delivery through the paired update channel, installation and visual acceptance on a physical phone remain open.

## Release requirements

- Preserve the existing Android package identity, signing certificate and saved data.
- Do not create a duplicate app or require uninstalling an existing version.
- Use opt-in local health data and make missing data visibly distinct from zero.
- Keep the existing update connection and artwork intact unless intentionally revised.
- Verify the signed artifact and actual installation separately.

Private build artifacts, signing material and personal logs are not published in this repository.
