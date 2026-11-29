# PUSHNOT // Project Chat Memory & Architectural Reference

**Last Updated:** 2026-11-27 (v156)  
**Repository:** `jeyapalc/pushnot-staging`  
**Active Branches:** `staging` (source), `gh-pages` (deployed production/staging)  
**Live Deployments:**
- **Netlify:** [https://pushnot-otia.netlify.app](https://pushnot-otia.netlify.app)
- **GitHub Pages:** [https://jeyapalc.github.io/pushnot-staging/](https://jeyapalc.github.io/pushnot-staging/)

---

## 1. Key Architectural Directives & Chronology

### v157 (Isometric System Reverted — back to v154 exactly)
- User disliked the isometric system. `public/` restored verbatim to commit `bf53b10` (v154); only the cache-buster changed to `app.js?v=157`.
- v155 (Diablo/StarCraft locked overview + circuit board paths) and v156 (orthographic camera + ground circles removed) are fully undone. The ground orbit circles are back.
- Deploy notes: the local Netlify CLI login can't see `pushnot-otia` (it belongs to another team). Deploy through the Netlify MCP `deploy-site` tool with site id `6fbbe4dd-faac-4033-b005-998240e55b7e`. GitHub Pages serves from the **root** of `gh-pages` (not `public/`); copy `public/*` to the root when updating.

### v156 (True Orthographic Isometric Vector Projection & Removed All Ground Circles)
- **True Orthographic Isometric Camera (`THREE.OrthographicCamera`)**:
  - Replaced `THREE.PerspectiveCamera` with `THREE.OrthographicCamera` across all modes (`Setup`, `Push`, `World`, `LEO`), exactly matching classic architectural isometric vector art (such as Vecteezy isometric vector illustration).
  - Parallel lines in 3D now remain strictly parallel on screen (zero perspective vanishing points and zero lens foreshortening).
  - Mathematically locked to the standard 35.264° isometric elevation pitch (`atan(1 / sqrt(2))`), keeping all vertical edges straight up (90°) and horizontal planes at standard 30° / 30° isometric slopes.
  - Smooth per-mode orthographic zoom damping (`zoom = 1.0` for Setup/Push, `0.68` for LEO to frame all 5 stations + central RCMP HQ).
  - Removed `scene.fog` so the orthographic view is crystal-clear and razor sharp.
- **Removed All Circles on the Ground**:
  - Completely removed the circular orbit ring (`ring`, `TorusGeometry` R=46) and outer circular ring (`outer`, `TorusGeometry` R=57).
  - Completely removed the circular cinema dolly track rails (`trackInner`, `trackOuter`).
  - Replaced the circular cylinder plinth and torus rim under the Apple & Google logos with a crisp rectangular isometric foundation (`BoxGeometry(22, 1.2, 14)`) and cyan perimeter edge lines.
  - Replaced circular solder via rings (`RingGeometry`) and drill holes on the circuit traces with square SMD solder pads (`PlaneGeometry(1.6, 1.6)`). Zero circular shapes remain on the ground floor.

### v155 (Diablo / StarCraft Isometric Command View & Circuit Board Pathways)
- **Unified Diablo / StarCraft Isometric Perspective**: Locked ALL modes (`Setup`, `Push`, `World`, `LEO`) into a cohesive, commanding isometric vantage point (`elevation ~30°–35°`, `angle: 0.18`) where every single station on the map is simultaneously visible in the frame with minimal camera movement. Bypassed transit camera hijacking across all modes so clicking steps never jerks, spins, or swings the camera.
- **Circuit Board Style Pathways (PCB Traces & Solder Vias)**: Replaced high parabolic arcs with authentic orthogonal & 45°-chamfered PCB circuit board bus pathways.
  - Implemented `CircuitPathwayCurve` extending `THREE.Curve` with Manhattan/octilinear routing, 45° chamfered corner fillets, and uniform-speed arc-length parameterization (`.getPoint(t)` and `.getTangent(t)`).
  - Added physical dark PCB trace tracks along the board floor (`color: 0x081e2b`) with glowing metallic annular solder via rings (`THREE.RingGeometry(0.85, 1.6, 24)`) and center drill holes at every corner and terminal.
  - Animated data dashes stream along the circuit board traces, with payload items (keys, gavels, threat packets, IDs) traveling cleanly through the PCB buses and descending/ascending through vertical vias.
- **Tactical Cyber PCB Ground Grids**: Added dark cyber motherboard substrate grids to both top-side normal stage and underside LEO stage, giving the entire presentation a high-tech RTS / command-center tactical aesthetic.

### v154 (Locked True Isometric Camera & Removed 3D Brain in Push 2)
- **Locked True Isometric Perspective (Zero Michael Bay Spin)**: Eliminated all camera spinning, orbiting, and angle changes during step clicks and playback in Mode 4 (LEO). Locked `DEFAULT_DIRECTOR_RIGS` for all steps (`leo_step_0` through `leo_step_7`) and `updateCamera()` to an invariant, rock-solid isometric vantage point (`theta: 0.18`, `radius: 110.0`, `cam: { x: 19.6, y: 64.0, z: 108.2 }`, `target: { x: 0.0, y: 42.0, z: 4.0 }`). The entire stage (front entrance of RCMP HQ, Swiss Proton server, Apple/Google HQ, Suspect residence, App Server) remains perfectly visible, stable, and calm without any motion sickness or swinging behind the RCMP building.
- **Removed 3D Brain in Push 2**: Completely disabled `this.brainGroup` from appearing in Mode 2 (`Push`) at Step 3 (`t < 0.78`). Kept `this.brainGroup.visible = false` while preserving the 2D user ledger socket matching UI and slider interactions.

### v153 (Tidied Key Materialization & 3D Letters 'EDR' Below Gavel)
- **Tidied Key Materialization Effect (No Laser Cut)**: Replaced the industrial CNC laser cutting rig (gantry, rails, cutting nozzle, laser beam, molten metal puddle, and spark physics) with a sleek holographic quantum materializer above the Post Office. The 3D golden token key now smoothly materializes out of concentric pulsating energy rings with a sweeping vertical cyan scan ring and gentle presentation rotation.
- **3D Letters 'EDR' Below Judicial Gavel**: Added 3D golden brass extruded letters spelling **"EDR"** (Emergency Disclosure Request) directly beneath the judicial gavel (`y - 2.8`). Features both instant procedural 3D block geometry and beveled `TextGeometry` loaded from `fonts/helvetiker_bold.typeface.json`, billboarded to always face the camera upright as it travels across investigation arcs in Steps 2 and 4.

### v152 (Camera Optimized Per Click: Calmed Viewing Cone & Eliminated Transit Whiplash)
- **Calmed LEO Camera Viewing Cone**: Replaced erratic 180°–270° camera flips with a cohesive, stable front-stage viewing cone (all step angles contained within a calm -12° to +19° range). Each step gently pans and reframes the active stations from the front-stage perspective, keeping the viewer grounded and oriented without motion sickness.
- **Eliminated Transit Whiplash**: Bypassed `transitRig` camera hijacking in LEO mode (`this.mode === 'leo' ? null : this.getActiveTransit(...)`), preventing the camera from violently snapping sideways perpendicular to in-flight packets or the judicial gavel.
- **Silky Camera Damping**: Tuned camera `smoothTime` to `0.85s` per click (and `0.60s` in continuous playback) for smooth, broadcast-quality transitions.

### v151 (Removed Circle Under Trees & Matched Dark Building Colors on Trees)
- **Removed Ground Circle Under Trees**: Eliminated `poolMesh` (`THREE.CircleGeometry(12.0, 32)`) from the RCMP courtyard ground, leaving the dark space beneath the trees completely seamless with zero ground pad or circular disc.
- **Matched Dark Building Tone on Trees**: Tinted both the trunk and leaf materials of the Nikko maple trees to match the authentic dark tactical slate tone of the RCMP building (`0x18202e`, roughness: 0.88, metalness: 0.12). Used `onBeforeCompile` shader override on the leaf material (`diffuseColor = vec4(diffuse, sampledDiffuseColor.a)`) to preserve all organic alpha transparency cutouts from the GLB texture while seamlessly unifying their color with the building.

### v150 (RCMP Courtyard Trees Aligned Parallel to Front Wooden Sign)
- **Realigned 4 Courtyard Trees Parallel with Wooden Sign**: Restored the exact coordinates from `5339830` (`{ x: 8.5, z: 7.5 }`, `{ x: 10.0, z: 12.0 }`, `{ x: 11.5, z: 16.5 }`, `{ x: 13.0, z: 21.0 }`) so that the row of 4 green Nikko maple trees runs directly parallel with the front wooden entrance sign and foyer structure, resolving the "went back too far" wide-courtyard positioning.
- **Preserved All Architectural Assets**:
  - Dark tactical slate/charcoal building exterior (`0x18202e`) (v149).
  - Matte black window bays with all glass reflection removed (`0x0a0c10`) (v148).
  - Rich warm wood on awning and entrance wall (`0x8a532b`) (v148).
  - Pure glowing white RCMP bison crest decal and police signage (`0xffffff`) (v148).
  - JJ Jameson laughing video mounted flush on Swiss Proton server (`y = 22.8`) (v145).
  - 45-degree forward tilted ID reveal house and address plaque (v141).
  - Single 3D Judicial Gavel traveling along outbound investigation arcs (v136).

### v149 (RCMP Building Body Color Restored to 0x18202e)
- **Restored Building Body Tone**: Switched the RCMP building exterior finish from pitch black (`0x0a0c10`) back to the authentic dark tactical slate/charcoal color (`0x18202e`, roughness: 0.88, metalness: 0.12) across all roof, wall, shell, and window bay meshes, exactly matching the user's reference screenshot (`media_1795671305458_9c41203f.jpg`).
- **Maintained Wood & Logo Accents**: Preserved warm natural wood (`0x8a532b`) on the entrance awning and front entrance wall, the crisp emissive white RCMP bison crest decal (`0xffffff`), and the 4 green courtyard trees.

### v148 (Removed Glass, Wood Awning & Wall, Black Building, White Logo)
- **Glass Removed**: Handled multi-material array traversal (`Array.isArray(c.material)`) across all building meshes (`Brick, bronze, silver and ribbon glazing`, `East laboratory`, etc.). All glass materials (`Blue-gray glass`, `Clear public-entry glass`, `Atrium glass`, window frames) are set to solid matte black (`0x0a0c10`, roughness: 0.95, metalness: 0.0), completely eliminating all glass reflections, transparency, and window stripe artifacts.
- **Wood Awning & Entrance Wall**: Target matches for `Courtyard canopy and columns`, `Public entry canopy`, `Canopy wood 0/1`, and `Warm neutral backing at public entrance` rendered in rich warm wood (`0x8a532b`, roughness: 0.65).
- **Solid Black Building**: All exterior shell panels, roofs, spandrels, and parapets rendered in solid matte black (`0x0a0c10`, roughness: 0.92).
- **Crisp White RCMP Bison Logo**: The textured alpha decal (`Front atrium bison crest decal` with `White etched bison crest`) is rendered in pure emissive white (`0xffffff`, roughness: 0.15, emissiveIntensity: 1.0) with polygon offset to cleanly float above the matte black atrium facade without z-fighting. All official police text signage (`Canada`, `du Canada`, `Royal Canadian Mounted Police`) also rendered in crisp white.

### v146 (Restored RCMP Node with Trees & Single Dramatic Spotlight)
- **Restored RCMP Node State**: Reverted the RCMP building node to the exact point when the 4 green Nikko maple trees were finalized (`bf1c003`).
- **Dark Scene & Tactical Monolith**: Dark tactical slate/charcoal exterior finish (`0x18202e`), white etched bison crest (`0xffffff`), and warm rich natural wood foyer wall (`0x8a532b`).
- **Single Dramatic Spotlight**: Restored the 110-intensity focused entrance spotlight (`spotLight` at `110.0`), entrance fill point light (`25.0`), and courtyard pool, casting a focused dramatic beam while preserving the dark tactical nighttime scene.
- **Courtyard Trees**: Restored the 4 green summer Nikko maple trees (`#2e7d32`, height 10.5) in the courtyard opposite the entrance foyer at `{ x: 19.5, z: 14.5 }`, `{ x: 22.5, z: 14.0 }`, `{ x: 25.5, z: 13.5 }`, `{ x: 28.5, z: 13.0 }`.

### v136 (Ground Circle & Judicial Gavel)
- **Removed Ground Circle Under RCMP Building in LEO**: Moved `ring`, `outer`, `trackInner`, and `trackOuter` into `normalGroup`. In LEO mode, `normalGroup` is hidden, completely clearing the ground plane under the RCMP headquarters with zero circles or rings.
- **Single 3D Judicial Gavel for Outbound RCMP Orders**: Standalone 3D Judicial Gavel with dark walnut/mahogany head and handle, polished brass bands, traveling with an animated gentle strike posture along the outbound RCMP investigation arcs in Step 2 (RCMP → Proton) and Step 4 (RCMP → App Servers).

### v141 (ID Reveal House Tilt)
- **House GLB Tilt**: Tilted the `homeSweetHomeScene` 45 degrees forward (`Math.PI / 4, -0.15, 0`) and elevated it (`y = 2.2, z = 0.4`) so the front yard, walkway, front door, lawn, and white-blossomed tree face the camera/user cleanly without ground-level edge clipping.
- **Address Plaque**: Re-oriented address plaque (`14.2, 0.4, 4.0`) to tilt 45 degrees in harmony with the house.

### v145 (Laughing Video on Proton Server & Authentic RCMP Building Rollback)
- **Chromakeyed Laughing Video (JJ Jameson) Mounted on Proton Server**:
  - **UV Texture Re-mapping**: Extracted bounding box of the subject from the 1080×1920 video (`vMin = 0.312` to `vMax = 0.688`, `uMin = 0.04` to `uMax = 0.98`), eliminating the empty 600px transparent padding at the bottom of the video.
  - **Flush Seating on Server Roof**: Anchored bottom of the plane (`vidW = 8.6`, `vidH = 6.2`) directly at `y = 22.8`, making JJ Jameson sit flush directly on the top surface of the black Swiss Proton server chassis with zero floating gap.
  - **Upright Facing**: Billboarded upright facing the user/camera (`this.swissVideoMesh.lookAt(this.camera.position.x, 22.8 + 3.1, this.camera.position.z)`).
  - **Swiss Flag Backdrop**: Swiss flagpole and flag positioned at local `z = -2.4` inside `protonGroup`, waving behind JJ Jameson as a backdrop without occluding his face.
- **RCMP Green Timbers Headquarters Rollback**:
  - **Authentic GLB Materials**: Removed all manual color overrides (no forced charcoal `0x18202e` monolith finish and no artificial blue/cyan glass tinting).
  - **Preserved Textures**: Natural window glass, warm wood/brick entrance foyer, concrete facade panels, and white etched bison crest rendered directly from the GLB model using `this.harmonizeAsset`.
  - **Natural Daylight Rig**: Restored directional afternoon sunlight (`0xfff5e6`, 3.4), soft sky ambient fill (`0xbde0fe`, 1.8), entrance accent point light (`0xfffaed`, 3.2), and ground bounce fill (`0xfef3c7`, 1.5). Zero ground plinth/circle under the building footprint.

---

## 2. Git Commit Log

- `97265d1` on `staging`: *Seat laughing video flush on Proton server & fully restore authentic RCMP building (v145)*
- `a9652e8` on `gh-pages`: *Seat laughing video flush on Proton server & fully restore authentic RCMP building (v145)*
- `d96bc70` on `staging`: *Position laughing video in front of Swiss flag on Proton server (v144)*
- `0727249` on `staging`: *Mount laughing video on Proton server and rollback RCMP building to v136 (v143)*
- `538c551` on `staging`: *Mount laughing video on Proton server and rollback RCMP building to v136 (v142)*
- `c587ba3` on `staging`: *Tilt ID reveal house 45 degrees forward to face user (v141)*
- `ee83370` on `staging`: *Remove ground circle under RCMP building in LEO & replace with 3D Judicial Gavel (v136)*

---

## 3. Deployment Commands

```bash
# Push to remote branches:
git push origin staging
git push origin gh-pages

# Deploy to Netlify staging:
npx netlify deploy --prod --dir=public
```
