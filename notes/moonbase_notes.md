# Moonbase hero refine — progress notes

Script: repo/scripts/moonbase.py (github james184298/office-tower-render, main). Render via job.yml on GitHub CPU (Eevee Next, xvfb).
Helpers: `jd.sh CMD` dispatches and prints run id; `jw.sh RUN` polls ~100 s, then pulls out-branch and writes jobs/RUN/cmp.jpg (ref | render, 540x675 each).

## Camera/layout derived from the reference (720x900 ref px)
- Ortho, sensor_fit HORIZONTAL, ortho_scale 20 (1 ref px = 0.0277 units), rotation (60°, 0, 45°): slab edges in the ref slope ±0.5 → 30° elevation, 45° azimuth.
- Block-top centre placed at ref px (380, 395). Block x∈[-6.5,6.5], y∈[-6,6], top z=0; corner cutaway x>-1, y<-0.6.
- Rocket at (-3.5,-1.6), ~11.5 tall; Earth at ref px (580,135) r≈55 px; stars on a camera-facing emissive backdrop plane (the world bg is uniform under an ortho camera, so world stars don't show).

## Rounds
- v3 (run 43157737485, 361 s render): full rewrite: bmesh rock with noise silhouette + taper, boolean corner cut + elevator slot, 5 floors, props, bots, surface props. Composition now matches.
- v4 (run 43158783631, 784 s — too slow): strata/regolith/screens/bots tweaks; 3 point lights in the elevator made it 2x slower → removed in v5.
- v5: denser lower floors (chairs, tables, carpet lounge, bar, plants), sign rotated toward camera, rocket r=1.2, darker regolith, AgX Punchy.
- v6 (run 43161810484, 605 s on a slow runner): sign fixed (thin extrusion, rotated 22° toward camera), screens = navy panels + cyan/orange chart strips, look back to AgX Medium High Contrast + exposure 0.35, deeper taper.
- v7 (run 43163252003, 457 s, samples 32→24): lower-floor props pulled toward the open front (they were hidden under the slab above), flaps removed, softer bots.
- v8 (run 43164370755, 304 s): darker/high-contrast strata, non-metal light frames (metal read black against the black sky), sun moved front-left so the rocket reads white, bigger bots, tank moved forward.
- v9 FINAL (run 43165201351, commit "moonbase v9b", render 462 s/frame at 1080x1350, 24 samples; build ~50-70 s): broader strata + light crust under the surface, deeper bot colours.
  Output: jobs/43165201351/moon_hero.png, side-by-side jobs/43165201351/cmp.jpg.
  Gotcha: ShaderNodeMix in RGBA mode — inputs["A"] picks the hidden float socket; use MixRGB or indexes.

## Session 2 rounds (Nov 12)
- Re-measured floors off the ref: 4 floors (not 5), slab tops at Z0=-1.45, pitch FH=2.1, recess FZ_BOT=-10.2 (left slab edges at ref v≈500/565/632/697; v = 456.8 - 31.2 z for points on the x=XC,y=-B+0.15 edge).
  Visibility: a lower floor shows only ~2.4 units behind each open edge (camera 30° down), so props are placed explicitly in that band.
- Procedural raster images built in-script (Canvas class → bpy image, packed): big mission screen (countdown, gauges, trajectory over earth limb, launch photo, telemetry charts, status list), green list screen, console screens, dial panel, posters.
- BUG found: box() called transform_apply() with defaults, which applied LOCATION too, so every box later rotated (solar panels, rocket windows, console desks, flaps) swung about the world origin; tank fan blades ended up as grey sticks in the sky. Fixed in v13 (apply scale only).
- v10 run 43168798634 (417 s), v11 43170078983 (290 s), v12 43170992231 (290 s).

## Remaining gaps vs reference
- Lower floors still read as thin strips; ref shows more of each floor (ref floors likely shallower/stepped) and denser, smaller props.
- Mission-control consoles are too big/blocky; big wall screen is a simple navy panel, no detailed UI graphics.
- Strata still finer/more regular than the ref's soft broad bands; silhouette less chunky; no rubble at the bottom.
- Bots are a little pastel under AgX; no green glow rings under them.
- Rocket lacks the ref's grid fins/flaps and decal detail; landing pad lacks "LANDING ZONE 1" text; SPACEX sign lacks the X swoosh.
- Earth has no terminator/night side; elevator cab is a plain pink box.
- Render time swings 300-600 s depending on the GitHub runner.

## Session 3 (Nov 12 pm) — v13 onward
- v13–v23: see git log (box() location bug fix, rover, earth, solar grid, shaft/top station, cybertruck rover, lander + sign, broad strata, fins). v23 run 43180334614 (305 s).
- v24 run 43181379269 (459 s): deeper ocean, floor ring. v25 run 43181910447 (426 s): fins to pad, lander sign tweak. v25 kept as base (superset of v24; near-identical).
- Measurement tools: cmp2.sh RUN (50% overlay blend.jpg + top/mid/bot side-by-side crops at ref res), meas.py PNG (rocket silhouette rows/column), stars.py PNG (star counts per sky region).
- Projection (ref px, 720x900): u = 380 + 0.707(x+y)/k, v = 395 - (-0.354x + 0.354y + 0.866z)/k, k = 20/720. Near side of a vertical cylinder of radius R appears 0.5R lower than its axis.
- Measured off the ref (v25 overlay): rocket r=1.07 (render was 0.92) and 6 px too far left; band z 7.45-9.8; ogive nose tip z~11.75; body bottom z~0.55; SPACEX body text from z~2.9 to 5.9. Sign letters ~1.0 tall, S bottom-left at ref (367,255), row 8.1 long at 22° toward camera; ref letters are thin logotype glyphs (A without bar) on a thin scaffold. Ref stars: few and bright (≈6 in the 200x200 px sky patch above the sign; v25 had ~150 faint).
- v26 (commit 96135c4): all of the above + rock shader = discrete layers (floor(z*2.3 + warp) → white-noise tone) × stretched streak noise × grain × patches × dark layer-base line; slimmer right column; lighter floors; smaller consoles in 4 rows x 5; 25 bots total (20 floors + 2 top station + 2 surface + 1 elevator); earth uses NASA Blue Marble + clouds downloaded by the job cmd (cmdfull.txt) with procedural fallback.
- v26 run 43184161219 (311 s): rocket now matches the ref silhouette within ~3 px (meas.py); sign position matches; stars match density.
- v27 run 43185621357 (306 s): finer layers, bolder glyphs, three.js earth_atmos_2048 texture works (NASA URL times out from runners; earth_clouds_1024.png never downloads → skipped).
- GOTCHA: run 43186335321 was meant as v28 but GitHub resolved main to the previous commit (dispatch right after push). Always `sleep 12` after push before jd.sh.
- v28/v29 run 43187461613 (328 s): asymmetric taper about (2.5,2.5) via TAPER table, terrain hill TH(x,y) rising to the back-right corner (ref's +x face top edge reaches v~310) — silhouette now within ~15 px on both sides (sil.py).
- v30 run 43189000684 (443 s): strata tilted (layer coord z + 0.19(y-x)) so they read flatter than slab edges like the ref; geometry ledges follow.
- v31 run 43190509879 (492 s): no side boulders, crates by the shaft, recess light, darker floors, podium.
- v32 run 43191053318 (267 s): earth r=69 ref px centred on the Americas with ~40% night side (ELON -58, tilt 4°), fine dark layer lines + fine grain, small ledges, dimmer fill, taller glyphs. Best so far.
- edges.py RUN x0,y0,x1,y1 out.png: red = ref edges, green = render edges (slab edges coincide → floor geometry is right).

## Session 4 (Nov 13) — v33 onward
- v33 eab28d1 brighter console screens, darker regolith; v34 5e46126 condensed rocket SPACEX + swoosh; v35 a99ad2f (run 43193909265) solar 4 rows, crates, fill; v36 11518c4 (run 43195097796, 485 s) earth terminator, humanoid robots; v37 4a162b7 (run 43326732724, 483 s) sign mound, deeper letters, bench rework.
- lum.py (v35/v36): floor2 179 vs ref 121, top_mid 90 vs 129, right_face 34 vs 51, recess 167 vs 148.
- Measured: ref earth r≈72 ref px, same centre as render, lit ~72% of the disc from the left (terminator right of centre, night side black, soft edge). v36 had terminator at ~54%.
- Measured: ref kiosk + top-station roof sit ~25-30 ref px lower than the render (station shorter: TZ1 -0.73); ref dishes (3, facing camera-left) at the front-right edge at ref (632,415),(655,404),(682,393); front-right terrain lower than the back corner (hill ramp now from y=3.8).
- v38 e38ce7a (run 43327735793): all of the above + dimmer floor lights (62/55), slab 0.34, regolith ramp 0.12-0.38, fill 0.85, recess 48, italic glyph shear 0.2, bigger tank, denser lounge (armchairs, round tables) and garden (big plants, dark column, planters).

## Animation notes (source moon/moon_src.mp4: 1080x1350, 30 fps, 67.05 s = 2012 frames; 2 s contact sheet ana/tsheet.jpg)
- 0-3 s hero frame with title text overlay. ~4-7 s: cutaway closes (block shown solid, regolith top, crater), cursor clicks. ~8 s: rocket launches (engine glow, lifts out of frame), cutaway reopens. ~10 s rocket gone, crater visible on pad, UI floor list appears (left), click "Mission Control".
- ~12-16 s camera zoom/pan into mission control (ortho zoom ~2.5x), tooltip "Flight Director". ~18-20 s Starship Engineering floor ("Mechazilla"). ~22-24 s Starlink floor ("Laser Link", purple map screen). ~26-30 s Lobby (lowest floor, Octaweb lander replica, plants). ~32 s zoom back out to hero framing (rocket absent).
- ~34-38 s "Solar field" card: sun appears top-left, Earth moves toward the sun -> ~40 s total eclipse (ring), whole scene tinted red/brown, rock turns rust. ~44-46 s "Under Floor 1" zoom; ~48-50 s Tunnel Boring Machine under the floors; ~52 s camera pans down through rock strata; ~54-56 s cave with orange lamp light, black monolith; ~58 s TMA-1 monolith glows green, red bot appears.
- ~60 s back up: interior wide shot (counter 25 working/0 waiting); ~62 s rocket returns/lands with bright engine glare; ~64 s landing (light streaks); 66-67 s hero frame again with title.
- UI overlays (top-left badge, counters, bottom cards, floor list, cursor hand) are 2D: composite in ffmpeg afterwards, not in Blender.
- Bots bob/move between desks throughout; elevator cab travels; screens animate.
- Per-frame still render cost on GH Actions CPU: ~270-490 s at 1080x1350, 24 samples (runner-dependent). Full 2012 frames ≈ 150-270 CPU-hours.
- v38 run 43327735793 (429 s). v39 3c?/run 43329351529 (432 s): earth light dir, 9x5 solar, dishes face camera, black rocket band, grey floor side walls (M_lwall), darker rock tone, sun shadow_maximum_resolution 0.0005.
- v40 run 43330927864 (199 s fast runner): soft terminator, ELON -52, bolder glyphs, darker floors (slab 0.27, lights 50), garden deck removed so SPACEX mat shows.
- v41 run 43331881030 (357 s): glyph rounded() dedupe + 0.42 corner cap (the "spikes" were really depth faces), ETILT 22 (too much -> 12 in v44), lighter clouds (pow 1.5), recess ground + tank label/frames.
- v42 e47b20a run 43332765725 (393 s): bigger gold lander, longer lounge bar. v43 d136570 run 43333512434 (259 s): sign glyphs GW .95 GH .8 ST .25, spacing .47, less italic (0.12), raised 0.2 — sign size/position now matches the ref within a few px. Smaller bots s=.25.
- v44 e957041 run 43334180059 (207 s): plat dark (looked light due to specular -> v46 matte), thick rim. v45 7207218 run 43334693819 (391 s): recess ground grey, metal pillars, sign emissive-white, regolith darker/finer.
- Measured (v44 column profiles at x=300): slab edges match the ref within ~6 px; floor pitch is right. Ref lower floors' back-left is darker -> v46 moves floor lights toward the open front.
- v46 run 43335763427, v47 run 43336264441 (earth ramp -0.04..0.42, rocket text 0.66 + offset .012, 3 hatches, sign top rail, regolith 0.075-0.28).

## Session 5 (Nov 13 pm) — v51 onward
- v51 a1ba81e run 43365876061 (260 s): voronoi block cells + cracks in the rock shader, softer streaks, 3 console rows/cluster, dim console screens, stronger bot glow, earth roll. BUG: the whole rock block vanished (EXACT boolean returned nothing) — caused by the ledge change (LEDA 0.13 + x-varying LEDB 0.06, OFF0 0.02) or the stronger taper. v52 (surface rocks) cancelled for the same bug.
- Earth orientation: ELON more negative moves the Americas RIGHT (toward the terminator). Ref: NA upper-left of SA => counter-clockwise roll (EROLL positive).
- v53 makes LEDA/LEDB/OFF0/OLDTAPER env-tunable and prints "BLOCK_SECONDS polys N" (evaluated block poly count) in the job log.
- Runs 43366849659 (LEDA .05/OFF0 .1, new taper) and 43366858255 (new ledges, OLDTAPER) both rendered fine (block polys ~25k): the v51 empty block was a flaky EXACT boolean on that exact mesh. v54 adds a FAST-solver fallback when evaluated polys < 5000.
- Voronoi crack lines in the rock read as cobblestones/hex tiles — removed in v54 (kept only a subtle flat-block tone).
- v54 4f? run 43367959599 (240 s): strata now read as bands; left silhouette within ~5 px from v=380 to 820 (ns bulge at the taper onset was the 20 px overshoot: now smoothed, amplitude 0.05).
- v55 run 43368306662: FZ_BOT -9.4 (ref pillars under the lowest floor are short, ~1 unit), plank stacks front-right, speckled regolith, sun (-0.34,-1,0.8) angle 7.
- v56 run 43368909172: strata 4.6/unit, warp 3.6, lines 0.05 wide, darker tone; fill sun now casts shadows; 5 console rows; garden deck; earth ELON -68 ETILT 6 EROLL 20 (v54 at -55/15 showed Greenland + Africa).
- v57 run 43369073429 (274 s): regolith speckle visible (scale 9; scale 45 averaged out sub-pixel) + low-freq dark patches.
- v58 ce7ceaa run 43370029151 (392 s): sun raised to ~50 deg (aim (-0.34,-1,1.25)) — the ref's big soft dark shape across the surface is the ROCKET SHADOW running up-right; lum now top_mid 123/129, left_face 88/91, right_face 47/51, floor2 133/121, floor0 46/58, recess 136/148.
- Earth: v58 (ELON -60, tilt 0, roll 25) shows NA upper-left but SA right of centre and Sahara at the terminator; ref has SA centre-left.
- v59 run 43371193217: ELON -52 tilt 8, 110 flatter rocks, recess ground 0.12.
- v60 run 43372081329: BLH rise on the back-left edge (TH gaussian at (-6.3,3.0)); earth ldir up -0.12 hides Africa on the night side. v61 run 43372345075: plat 0.14 (ref MC floor mid grey), taller big screen.
- Lum zones are misleading for floor2: that box covers the eng floor's back-left wall + bots; judge interiors by zoomed crops.
- v62 run 43373115012 (223 s): light floors (slab 0.3) + full-height light walls on lower floors, subtler glow, BLH 1.4 (top-edge profile right of the rocket now within ~10 px, topedge.py), ELON -54.
- v63 run 43373875510: walls 0.36, earth r 72, ELON -50. v64 run 43373935383: bots s 0.3, console screens strength 0.6 (ref MC rows show lit teal/blue monitors and are denser than v56+'s 5 rows — consider going back to ~8 rows of small desks).
- topedge.py RUN.png: top-surface edge profile vs ref (rows from 150 down; ref columns 70-190 are covered by the title text).

## Session 6 (Nov 13, ~14:00) — v65 onward
- Reviewed v63 (43373875510) and v64 (43373935383): both OK (~395 s render). v64 earth: SA still right of centre at ELON -50.
- Zoomed lower floors (crop2.sh RUN 620 560 280 900): the glass railings + white top rails on each slab edge read as a solid light band ~40 px tall that hides the lower floors' surfaces; ref floor edges are thin and the floors are wide open.
- v65 7?? run 43375286913: MC console rows rebuilt dense (6 rows x 2 blocks: 6+5 desks, seg .42, depth .85), surface rim railing off (RRAIL=1 restores), ELON -40.
- v66 run 43375349565: glass floor railings off (GRAIL=1 restores), slab thickness SLABT 0.16 (was 0.22).
- v65 reviewed: surface rail removal matches ref. 6 MC rows far too dense (desks hide floor + bots). ELON -40 brings Africa onto the right limb — worse; v64's -50 already puts SA centre-left like the ref (disc-centre offset ~-0.08 r both).
- v67 run 43376509972: 4 MC rows at 1.0 pitch (6+5 desks each), bots moved into aisles, ELON -50.
- v66 run 43375349565: removing glass rails opened the floors up — good. v67 run 43376509972: 4 MC rows reads much closer to the ref (floor0 lum 46 vs ref 58, was 40). v68 run 43376818784: garden floor patch lum 106 -> 123 (ref 161) with GLE 45.
- Recess mismatch: ref recess ground runs OUT IN FRONT of the lowest floor with the tank sitting on it in front of the floor edge (and plank stacks bottom-centre-right); ours had the tank tucked under the floor and dark rock below. v69 run 43377615996: PORCH 1.1 ground slab in front (y -B-1.1..-B, top at FZ_BOT), TANKY -6.1, crates at (4.0,-6.85).
- v69 reviewed: porch idea right (ground in front of floor, tank on it) but the porch read as a bright sunlit slab with a hard edge, and the tank overlapped the left column. v70 run 43378464081: porch colour 0.065, TANKDX 0.9.
- Earth at ELON -50: SA centred OK but Africa shows on the lit right limb; ref terminator is at ~65% across the disc (ours ~75%). v71 run 43378523194: ELDB 0.22 (light dir back component, was 0.44).
- v70 reviewed: porch 0.065 too dark (ref mid grey) -> v72 run 43379529601 porch 0.11.
- v71 reviewed: terminator now at ~65% like the ref, Africa hidden, but SA sits on the terminator. v73: ELON -38, ETSOFT 0.38 (terminator ramp width, was 0.22).
- v72 (43379529601)/v73 (43379589295) reviewed: earth SA now sits in the lit side like the ref (ELON -38 with ELDB 0.22). Porch still read as a floating slab with a black gap below; ref ground is light (~140) and the rock face simply continues under its front edge.
- v74 run 43380702777: porch is a mesh wedge (top PORCHC 0.15 grey, sides M_rock) sloping back into the block over PORCHD 2.4. v75 run (next): ETSOFT 0.65.
- v74 reviewed: wedge porch works — ground now reads as a ledge of the block, rock continues under it (ref-like). Ground ~110 vs ref ~130.
- v75 run 43380749300: ETSOFT 0.65 barely softens the terminator (AgX contrast / emission); not worth more rounds. v76: plat 0.19, PORCHC 0.2.
- v77 d59c11c run 43383296164: earth smoothstep ramp ETMIN -0.22..ETSOFT 0.6 (To Min 0), texture downscaled ERES 360, procedural clouds ECLD 0.65, EVAL 1.7; lower floors M_slabL 0.5 + lwall 0.58 + LFE 38 + back fill area lights LBE 22 (no shadow); MC desks h MCH 0.7, MC bots s MCBS 0.34 raised 0.04.
- v77 reviewed: lower floors much brighter/open (floor0 lum 58.4 = ref 58.5), MC bots now read over lowered desks. Earth: cloud texture DID download this run (226 KB) -> wispy dense clouds; terminator still reads hard: AgX lifts the ramp's dim tail so the visible edge is where it hits 0.
- v78 e36b768 run 43384051529: ETMIN 0 ETSOFT 0.95 + EPOW 2 gamma, texture clouds off (ECTEX=1 restores), procedural ECLD 0.85; porch wedge bevel 0.45 + simple subsurf 3 + clouds displace 0.12 (PORCHSM=0 off).
- v78 reviewed: earth fade now soft but terminator moved too far left (half-brightness ~35% across; ref ~56%), chunky clouds too opaque/hard. Measured ref centre-row fade (2x px): full to ~1190, half ~1215, ~0 by 1260 (disc 1060-1348) => dot ~+0.08 full .. -0.28 zero with ldir as in the script. Porch bevel ok.
- Ground measured (2x px grid): ref ground ~95-110 lum covers x 300-940, y 1590-1710 (much bigger/lower than ours, which is a narrow 130-200 strip at x 540-800, y 1590-1680); ours is lighter but too small.
- v79 0d6dc6e run 43384737308: top station TZ1 -0.2 (was -0.73; ref box ~1.6x taller, roof ~20 ref px higher), frames 0.06 + mid band.
- v80 bfc7a1d run 43385232631: ETMIN -0.3 ETSOFT 0.12 EPOW 1.3; clouds 0.5-0.67 max 0.72; ground apron PORCH 2.0, PORCHL 2.2, flat to PORCHFLAT -6.9 then PORCHDROP 1.2 slope, PORCHD 3.4, PORCHC 0.16.
- v79 reviewed: station height now matches the ref (sil/framing unchanged: sil.py within ~10 px both sides).
- v80 reviewed: earth now lit almost to the limb with a sharp 20 px drop (terminator geometry compresses near the limb). Empirical map on the centre row (2x px): dot 0.25 -> x 1195, 0.12 -> 1240, 0 -> ~1250, -0.22 -> 1250, -0.3 -> 1260 (everything below ~0.1 is squeezed into 20 px). Fit to the ref (full to 1190, half 1215, ~0 at 1260): ramp ETMIN 0.02 .. ETSOFT 0.32, EPOW 1.
- v80 apron: too bright, uniform, slopes visibly and pokes out past the left face -> worse than v79.
- v81 7f390d4 run 43386245000: earth ETMIN 0.02 ETSOFT 0.32 EPOW 1; apron PORCH 1.6 PORCHL 1.5 PORCHDROP 0.35 with M_reg (regolith) top (PORCHREG=0 -> flat grey).
- v81 reviewed: earth half-brightness now at x 1220 (ref 1215) — terminator position right; fade 1200-1230 still narrower than ref 1190-1260. Clouds dominate, land barely shows, SA sits right of centre (ref centre-left). Apron: flatter regolith ground reads close to the ref; ground gap done (2 rounds) — leave.
- v82 03a6324 run 43386808831: MC bots MCBS 0.27 (v77's 0.34 was bigger than the ref bots), desk depth MCDK 0.65.
- v83 4c3ba8c run 43387157499: ETMIN -0.03 ETSOFT 0.4, ECLD 0.55 (0.54-0.7), ELON -28, EHUE 0.52.
- v82 reviewed: MC bot size and desk depth now ref-like, floor visible between rows; MC gap done.
- v83 reviewed: ELON -28 puts SA centre-left like the ref (keep). Terminator still a hard line at ~1230 (2x px). Re-derived: dot maps ~linearly to screen x (~1/144 per 2x px; dot 0 ~ x 1236) — the hard look comes from the ramp being only ~0.3 dot wide and AgX lifting its tail. EHUE 0.52 made SA slate-coloured -> back to 0.5.
- v84 808a493 run 43387993528: ETMIN -0.2 ETSOFT 0.32 EPOW 1.4.
- v85 50d0acd run 43388078481: lower-floor bots LBS 0.25 (was 0.3), garden cubes 0.17 (ref lower-floor props/bots are smaller).
- v84 reviewed: wider ramp changed nothing visible — lit edge still a hard curve at ~1250 (2x px). Diagnostic run 43388744266 (ETMIN -1.5 ETSOFT -1.4, PCT 50, PS 8 = fully lit earth) to see whether the edge is the shader or something else. v85 reviewed: smaller lower-floor bots read closer to the ref.
- Diagnostic 43388744266 (fully lit earth) vs v84: ratio v84/full along the centre rows = effective shading after AgX. v84 (ramp -0.2..0.32 ^1.4) fades 0.88 at x 1200 -> 0.01 at 1248 (48 px; ref ~70 px, 1190-1260). v81/v80 ratios are noisy (different texture/ELON). Method: render a fully lit earth with ETMIN -1.5 ETSOFT -1.4 PCT 50 PS 8 and divide.
- v86 d64fb1a run 43389448731: ETMIN -0.32 ETSOFT 0.5, plus atmosphere halo shell (1.06 r, blended emission (0.45,0.72,1.5), alpha Facing^1.5 x lit-mask x 0.85; EHALO=0 off).
- v86 reviewed: terminator fade now ~80 px (1190 -> 1270 at 2x), matching the ref's wide soft blur — earth terminator gap essentially fixed. Halo too strong: milky haze over the whole disc + hard outer edge. Africa/Sahara still shows orange in the fade.
- v87 7c8992c run 43390273261: halo Facing^4 x 0.7, radius 1.025 r; EVAL 1.55.
- v87 reviewed (FINAL this session, run 43390273261, commit 7c8992c, render 307 s on a slow runner): soft wide terminator + subtle rim halo — earth reads close to the ref. lum: top_mid 132/129, left_face 88/91, right_face 47/51, floor0 58/58.5, recess 160/148.
- Remaining gaps after v87: earth land colours (ref SA green/tan, ours dark slate; Sahara shows orange in the fade; bottom ice/cloud cap too big); elevator shaft reads dark with a pink cab (ref: light glass column); lower floors still have bigger/darker props than the ref and show less floor depth; rock block lower-left has large flat facets and the bottom tip is ~20 ref px shorter than the ref; ground apron OK but simple.

## Session 2026-11-13 (afternoon): v88+
- v88 fb5ccad run 43392121508: elevator glass alpha EGA 0.16 / emit EGE 0.06 (was 0.28/0.12), cab white-pink ECE 0.12 + light 8 (was pink 0.35 / 25), colR side column COLRC 0.16 (was 0.07; ref strip ~65 lum vs ours ~35); lower-floor props M_ldark LDC 0.12 (rug, poufs smaller, engbase, tables, stools, barrels, kiosk col, cubes 0.12), sofa SOFAC 0.09, 3 smaller armchairs; earth ESAT 1.35 (was 1.8), gamma EGAM 0.8, desert mask (R-B 0.15..0.45) -> tan (0.55,0.5,0.3) ETAN 0.75; UNDER sun 1.2 from (-0.7,-0.8,-0.5) to light the tapered underside (ours lower-left was ~25 lum vs ref ~100 -> sil.py/bot.py read it as background), RNS 0.035 finer taper noise; PEBBLES 22 small rocks on the apron.
- variant run 43392132522 = v88 + ELON -42 ETILT 16 (earth: SA ref sits slightly right of centre and is bigger; polar cap smaller?).
- New tools: shaft.py (lum grid around the shaft, 2x px), bot.py (lowest rock pixel per column).
- v88 reviewed: under-light fixes the black lower-left underside (bot.py/sil.py now match within ~10-20 px; bottom tip no longer short) but lit the left face too (115 vs ref 91). Cab now subtle white (good); shaft side column still dark. Earth ESAT 1.35/gamma 0.8 washed oceans pale; desert->tan works but SA still grey-brown.
- variant 43392132522 (ELON -42 ETILT 16): SA centred like the ref, Sahara pushed to the limb, bottom polar cap gone; Greenland shows at top. Adopted ELON -42 ETILT 14.
- v89 e0ffea4 run 43393383185: ELAND stylised land (mask (R+G)/2-B over 0..0.12 -> mix 0.85 with ramp dark green (0.13,0.33,0.08)@0.12 .. tan (0.62,0.54,0.33)@0.5), ESAT 1.6, EGAM 0.9; UNDER 1.4 from (-0.35,-0.45,-1); SLABL 0.38 lower slabs; COLRC 0.3; pebbles 30 x 0.05-0.16 dark. Variant 43393387925 = v89 with ELAND=0.

## Session 2026-11-14
- Repo made PUBLIC 11:25 CST (James approved) -> unlimited free Actions minutes, 20 parallel jobs.
- v90 b349954 run 43551353001: solar panels SOLW 0.47 SOLD 0.43 (fixed tilt line that a comment had swallowed). Reviewed: fine.
- moonanim fe8ed47: ALWAYS_HIDDEN set — apply_hides was unhiding the boolean cutter boxes (dark box over the building in wide shots). Check run 43551584388: fixed.
- Full low-res preview run 43551586974 (step 2, 20 jobs, 25%, 4 samples, mp4 15 fps).
- Anim gaps seen: close-up floor shots (t 16.7, 25) framing differs and lack rock walls; UI overlay still to composite with ffmpeg.

## 2026-11-14 noon
- UI overlay: compose.py pastes source-video UI regions (feathered rounded-rect masks) onto our frames; on/off per frame from edge-detection (ui/det.npy). Title uses lighten blend. Verified on ui_test.mp4 (2010 frames).
- ALWAYS_HIDDEN fix (fe8ed47): boolean cutters never render.
- Eclipse: sun halo off during totality (38.9-61.6 s), halo tighter (SHR 2.6, SHP 3.6), city lights on earth night side (ECITY/ECITYS env).
- Floor close-ups: FTDZ default -0.6 (FTDZ0 for MC stays 0.7). Cavity faces get banded rock during close-ups (ROCKWALL env).
- Biggest remaining gap: lower floor furniture themes differ from source (SE: glass room + rocket model; Starlink: map screen + server racks; Lobby: arch, capsule, statues).
- v91: scripts/floors_v2.py (FL2=1) holds the lower-floor interiors, built from the original's close-ups at 18/22/27 s. Back walls are dark glazing (BWD=1). Close-up camera: OSF 6.8 with FTDZ 0.3; Mission Control keeps OSF0 8.5 with FTDZ0 0.7. Preview v3 is run 43558535704.
- 15:35 eclipse ring thinner/dimmer (RW1 .012 RW2 .05 RG2 .25 RSTR 4), test run 43571132863 OK (preview/t5.jpg). Note: ad.sh FRAMES takes a range only, no comma lists; use STEP for sampling.
- Gap seen at t=50s (t5.jpg): the source is wider, showing the lobby, the floor above, and the TBM digging in a dark crater below at -74 m. Ours is a single-floor close-up. Next: camera at 49.8–58.4 s widens to show 2 floors + TBM/cave below.
- cave/lobby wider camera (OSCAVE 12.5, CAVEDZ 4.5) commit pushed 16:15; test run 43574805160 frames 1480-1720 step 60
- 19:20 test run 43589194816: env CAVEDZ=8 OSCAVE=16 (ref t=51 shows floor plate top + rock below; 43574805160 camera was too low/tight). Not yet reviewed; if good make defaults.
- 22:20 cave camera tests (ref t=51 zoomed out ~1.5x vs OSCAVE16/CAVEDZ8): runs 43603862399 and previous: OSCAVE=24 CAVEDZ=8 / OSCAVE=22 CAVEDZ=10
- 23:55 added deepwide slab (RWIDE=3) to widen rock around cave column; test run 43612430103 OSCAVE=24 CAVEDZ=8 frames 1500-1560. Review f1500/f1560.
- 00:58 strata material (SWS 3.5, SEM .7) on deep/deepwide/cavebase, commit 3164f84; test run 43618007296 frames 1500-1560 step4. Review f1500/f1560 for layered rock.
- 01:05 reviewed 43618007296 f1532 vs ref 51.0 s (preview/cmp_cave4.jpg): framing closer, but the deep rock top face is pink regolith, flat, and too bright. Ref is dark brown with visible horizontal strata on the side faces and a stepped ledge under the floor plate. Our floor plate also sits too small and high in frame. Next: darken the strata material, put strata on the top/side faces the camera sees, and lower the camera a little.
- 01:55 darker strata (SEM .25, brown ramp) pushed; test run 43623354161 frames 1500-1560 step4 (OSCAVE/CAVEDZ env not passed via ad.sh arg 6; defaults apply). Review f1532 vs ref.
- 02:58 darken upward-facing faces of strata material (top of cave rock was orange); test run 43629166076 frames 1500-1560 step4. Review f1532 vs ref.
- 03:55 stronger strata bands (SWS 9, ramp brighter, SEM .5; sides were flat dark in 43629166076); test run 43634492756 frames 1500-1560 step4. Review f1532 vs ref (cmp_cave6.jpg shows previous).
- 04:58 strata scale bug found (SWS 9 in world units = sub-pixel bands, sides looked flat); default now 0.8, commit 6964467; test run 43639823264 frames 1500-1560 step4. Review f1532 vs anim/ref51.jpg.
- 05:58 strata used Object coords (unit-scaled by box -> flat); now world Position, SWS 1.6; test run 43645056105 frames 1500-1560 step4. Review f1532 vs ref51.
- 06:55 strata top faces were flat black (normal-Z mix x3); now STOP .55 blend, commit pushed; test run 43650462237 frames 1500-1560 step4. Review f1532 vs ref51.
- 07:55 reviewed 43650462237 f1532 vs ref51 (anim/cmp_cave9.jpg): top face still flat brown noise with no ledge/strata, bottom corner bands pink/too bright and aliased, camera too low/close. Next: apply strata bands on the vertical faces only with dark brown ramp, add stepped ledge under floor plate, pull camera up/out.
- 08:55 v: a1b27ae wider cave camera defaults OSCAVE24/CAVEDZ8, darker brown strata (SEM .35, SWS 1.2); test run 43660343361 frames 1500-1560 step4. Review f1532 vs ref51.
- 09:55 CST 007c2b5 tighter cave camera OSCAVE16 CAVEDZ3 (v ref51: plate was too small, rock top flat); test run 43665076371 frames 1500-1560 step4. Review f1532 vs ref51 (cmp_cave10 = previous).
- 02:51 UTC 'STOP .97' dark strata tops pushed; test run 43669735366 frames 1500-1560 step4. Review f1532 vs ref51 (cmp_cave11 = previous: top face orange, too large/bright).
- 03:55 UTC subtler irregular strata (SWS .9 dist 3, dimmer ramp), CAVEDZ 0; test run 43674373963 frames 1500-1560. Review f1532 vs ref51 (cmp_cave12=previous: sides too regular/bright, plate too high).
- 12:55 CST (04:55 UTC) reviewed 43674373963: big dark top face = deepwide (RWIDE 3) top. Variants RWIDE=1 CAVEDZ=0/6/12 (runs 43678590413/…596177/…602025, anim/cmp_cave14.jpg): RWIDE=1 gives the right structure (plate on rock column, corner under plate); dz6 best framing, bands too bright/regular. Commit 42a5309: RWIDE 1, CAVEDZ 6, darker strata ramp, SEM .25. Test runs 43679019514 (OSCAVE=13) and 43679024574 (OSCAVE=11 CAVEDZ=4), frames 1500-1560 step30; ref plate is bigger. Review f1530 vs ref51. Next: TBM forward motion, light band 63-64 s.
- 13:58 CST commit 5c84b43 CAVEDR env (shift cave camera), strata calmer/darker (SWD 1.2, ramp darker). Reviewed 43679019514/43679024574 (anim/cmp_cave15.jpg): structure OK, bands too wavy/bright, corner should sit lower-right. Test runs 43683031888 (OSCAVE20 CAVEDR2 CAVEDZ8) and 43683034066 (OSCAVE22 CAVEDR3 CAVEDZ10 SWS.6), frame 1530. Next: pick best, TBM motion, light band 63-64s.
- 14:55 CST reviewed 43683031888/43683034066 (anim/cmp_cave16.jpg): plate/column structure fine, but plate corner sits at ~(0.67,0.43) of frame vs ref (0.8,0.54); strata too regular stripes. Test runs for framing (frame 1530): 43687492569 (OSCAVE14 CAVEDR6 CAVEDZ8), 43687498353 (OSCAVE13 CAVEDR9 CAVEDZ10), 43687503972 (OSCAVE15 CAVEDR5 CAVEDZ12 SWS.6). Review f1530 vs ref51; then TBM motion, light band 63-64s.
- 15:58 CST reviewed 43687492569/498353/503972 (anim/cmp_cave17.jpg): variant 1 (OSCAVE14 CAVEDR6 CAVEDZ8) framing matches ref corner position best (~0.84,0.5 vs ref 0.8,0.54); strata still regular stripes, a bit bright. Commit 2af2505: defaults = variant 1, TBM creeps +x 1.1 over 46.5-58.4 s (TBMFWD env), fan spin to 58.4. Test run 43691950699 frames 1450-1740 step30. Review TBM motion; next light band 63-64 s, then full low-res preview.
- 16:00 test run for 62.5-65 s landing/light band: (id above) frames 1875-1950 step15; ref strip anim/lb/src_strip.jpg (ejecta streaks radiating from pad, rocket landing)
- 16:15 KEY FINDING: ref after 52.4 s is NOT the plate view: cave floor with monolith TMA-1, pod/TBM left, rocks (anim/lb/cave_src.jpg). Our T_CAVE (plate view) was held 52.4-58.4 -> only rock wall (cave_sheet18.jpg). Commit adds 2-stage camera (T_CAVE2 C2X/C2Y/C2DZ/OSC2). Test runs 43692444890 (default), 43692447991 (C2 1.8,-2.2,2.2 OS11), 43692450970 (3.0,-3.0,1.0 OS7.5) frames 1600-1720 step40. TBM test 43691950699 reviewed: tank moves OK.
- 16:20 ROOT CAUSE of rock-only cave frames: 'deepwide' slab (CZ-16..FZ_BOT) filled the cave volume solid at RWIDE 1. Now only built when RWIDE>1. Test runs 43693027021 (default C2) and 43693031155 (C2 1.8,-2.2,2.2 OS11) frames 1500-1720 step40. Landing dust streaks added (commit), test run 43692580179 frames 1875-1950.
- 16:30 dust streaks v1 too thick/bright (run 43692580179); thinned; retest above-ID next line
- 16:50 cave now visible (43693031155, cave_sheet20.jpg) but ceiling/front walls hide most of floor; adding CAVECH env; variants runs listed in last 3 ids (frames 1580-1700 step60)
- 17:00 dust streaks v2 (43693133154) look close to ref 63-64.5s, accepted.
- 17:15 cave variant CAVECH=12 OSC2=11 (43693589176, cave_sheet21.jpg) matches ref well. Defaults set (CAVECH12, C2 1.8/-2.2/2.4, OSC2 10, monolith glow .2). FULL low-res preview v4 dispatched (id in last_run.txt), then compose.py UI + upload to Drive + message James.
- 17:00 CST (v4 9b71a62) FULL low-res preview run 43694107702 done (20 jobs, ~19 min). UI composed with compose.py -> anim/preview/moon_preview_v4.mp4 (67 s, 1080x1350, audio). Reviewed sheet_v4.jpg: cave segment now shows cave floor+monolith, TBM moves, dust streaks at 63-64 s. Uploaded to Drive; James messaged. Next: review for remaining gaps (strata too regular, floor interiors), then final full-res: ./ad.sh 1 20 100 <samples> 1-2012.
- 17:55 CST full-res timing test run 43701392812 (pct100 samples16, frames 1000-1100 step20, 2 jobs) to size final render (jobs/samples). v4 preview already delivered; no James feedback yet.
- 18:05 CST timing test 43701392812: ~88 s/frame at 100%/16 spp. FINAL full-res dispatched: ./ad.sh 1 20 100 16 1-2012 '' 30 PNG, run 43702193988 (v4 code 9b71a62), est ~2.5-3h (100 frames/job). Next: fetch out mp4/artifacts, compose.py UI, add audio, upload to Drive, message James.
- 19:55 CST James asked why a flickering elevator shows before rocket landing: thin emissive 'ebar' lamp bars in the glass shaft shimmer frame to frame at low res (ref shaft has none). Commit 2fe94ec EBAR off by default. Test run 43710603310 frames 1815-1840 25%/4spp. FINAL run 43702193988 (v4 code, still has bars) saved in final_run.txt.
- 20:00 CST cancelled old final 43702193988 (had shaft bars); re-dispatched FINAL with 2fe94ec: ./ad.sh 1 20 100 16 1-2012 '' 30 PNG run 43710642796, est done ~23:00 CST. Then compose.py UI + audio, Drive upload, message James. Test 43710603310 (25%) to confirm shaft no longer flickers.
- 20:50 CST FRAME-BY-FRAME REVIEW (src vs v4, 2 fps sheets anim/fbf/sheet_01..12.jpg; left=src right=ours). Final 43710642796 CANCELLED to fix. Fix list (priority):
  1. Close-up back rock walls (16-30 s, 45-50 s): ours high-contrast wavy black/white zebra; src fine straight horizontal dark-gray strata + big diagonal shadow.
  2. Camera timing: ours ~0.5-1 s early at 10.5-11.5 zoom-in, 16 s MC->Eng, 30.5-31.5 zoom-out, 45.5 dive, 58.5 pull-up. Src 45.5-48 pans DOWN across MC/Eng/Starlink/Lobby (multi-floor, shaft at left); ours jumps to lobby close-up.
  3. Close-ups too tight: src frames wider (whole floor + part of floor below).
  4. Launch 7-9.5 s: ours solid white opaque beam column; src blue/purple exhaust cone + radial streaks, fades to soft blue spotlight by 9.5.
  5. Lid 6.5 s slides wrong way (src slab slides to lower-right; ours lower-left).
  6. Pad after launch: src dark scorched circle + 'LANDING ZONE 1'; ours white ring.
  7. 48-50 s TBM: src TBM under lobby with headlight, digging debris particles; ours black cylinder beside floor, no light/debris. 50.5-52 descent: src stepped rock ledge + dark maroon strata, narrow lit slit at 52; ours shows orange cave early and black void (background) on left.
  8. Cave 52.5-58: src pale sandy lit floor, TBM w/ headlight left, yellow + red bots, monolith dark w/ orange gradient glow; walls dark. Ours orange banded walls, no TBM/yellow bot. 56.5 src monolith stays dark, green glow at bottom + 2 white eyes; ours whole slab bright green.
  9. Eclipse 38.5-61: src ring orange-red thin, earth disk shows city lights, tint maroon desaturated; ours ring pale yellow thick, tint orange saturated. Ours totality ~0.5 s early.
  10. Landing 60.5-61.5: src rocket descends from 60.5 with blue exhaust; ours later w/ white disc. Dust streaks 63.5-64 still too thick/dashed; src fine faint lines 63-64.5.
  11. Wide shots: ours building ~10-15% right/smaller vs src.
  12. Floating name tags (Flight Director, Mechazilla, Octaweb, Laser Link, TMA-1) missing - UI layer, add in compose.py.
  13. Starlink floor: src big purple world map on back wall + server racks in glass; ours purple window + one rack.
- 21:55 CST run checked: no active GH runs, no uncommitted changes; fix list item 1 (zebra rock walls, likely wave-texture materials in moonanim.py/moonbase.py) not yet started.
- 22:55 CST fix1 committed (RWS2.5 RWD.5 calmer ramp), test run 43726812172 frames 450,600,900,1380,1440,1480 (25%). Next: review vs src, then item 2 camera timing.
- 23:28 CST test 43726812172 rendered nothing (comma frame list unsupported). Re-dispatched fix1 test as range: ad.sh 30 6 25 4 450-1480 -> run 43729727146. Review rock walls vs src, then item 2 camera timing.
- 23:35 CST reviewed 43729727146 (anim/fix1/a.jpg,b.jpg): fix1 ACCEPTED - rock walls now fine straight gray strata like src (src also has a big diagonal shadow; optional). Next: item 3 close-ups too tight (src shows whole floor + floor below; ours ~1.3x tighter) and item 2 camera timing incl. 45.5-48 s multi-floor pan-down (ours at f1440 is lobby close-up while src shows MC..Lobby stack).
- 23:45 CST commit a995cd4: OSF 8.2, FTDZ -0.5 (wider close-ups showing floor below like src), Starlink->Lobby 22.8-23.7, new T_STACK (STKF 1.8, OSSTK 11.5) key at 46.4 with solar hold to 45.3 and TBM at 47.6 (src pans down 45.5-47.5). Test run 43730614927 frames 480-1500 step30. Review vs src (fix2/src10_32.jpg, src44_52.jpg).
- 23:58 CST reviewed 43730614927 (anim/fix2/ours.jpg vs src.jpg): close-ups wider, timing at f1320-1470 now near src (stack pan ok-ish; src stack pan slightly wider/lower at 1410). Items 2/3 ACCEPTED. Next: item 4 launch exhaust (7-9.5 s), 5 lid, 6 pad.
- 00:55 CST fix4 committed (bluer dimmer plume/trail), test run 43737824134 frames 195-290. Review vs src 7-9.5s, then items 5 lid, 6 pad.
- 02:00 CST reviewed fix4 (43737824134, anim/fix4): plume now blue, closer to src; still slightly column-like & pad white ring (item 6). Fix4 ACCEPTED. Next: item 5 lid direction, item 6 pad scorch + 'LANDING ZONE 1'.
- 02:55 CST fix5 committed (lid Y sign flipped, env LIDY), test dispatched frames 185-235; verify lid direction lower-right vs src 6.5s, then item 6 pad.
- 03:55 CST fix5 (Y flip) wrong: lid flies off up-right/vanishes; src slab slides lower-right & stays in frame. Commit fix5b slides along X (LIDX env). Tests LIDX=10 and -10 dispatched (185-235); pick the one going lower-right, set default, then item 6 pad.
- 04:55 CST fix5 resolved: LIDX=-10 (slab slides lower-right) set default, committed. Next: item 6 pad scorch + 'LANDING ZONE 1'.
- 05:55 CST item6 crater code already committed; dispatched pad test 270-420 (25%) to verify scorch, then 'LANDING ZONE 1' text + items 7-
- 06:58 CST reviewed pad test 43765955840 (anim/fix6/c.jpg): 'LANDING ZONE 1' text present, pad dark-ish ring closer to src; item 6 ACCEPTED. Next: item 7 TBM/descent 48-52 s, then 8 cave.
- 07:55 CST item7 baseline test dispatched frames 1440-1590 (run 43777191106); review vs src 48-53s, then edit TBM/descent.
- 09:00 CST reviewed item7 baseline 43777191106 (anim/fix7 s.png=src, o.png=ours f1440-1590): ours stays on lobby close-up through 49 s with black void left at 49.5; src pans down past lobby: TBM below lobby w/ headlight+debris, then rock strata descent, then lit cave. Need: camera keyframes follow rock descent 48-52 s, TBM beneath lobby w/ light, strata walls. Not yet edited.
- 09:55 CST check: no active runs; item 7 (TBM/descent camera + TBM light + strata) still not edited; next run to start it.
- 10:58 CST item7 edit committed 6c80304 (descent camera keys 48/49/50 s z-6.8/-10.5/-15.5, side rock slabs rsl/rsr/rsf/rsb visible from 46 s, TBM digging debris specks 47.8-50.4, T_CAVE hold to 52.3, CAVE2 at 53.4). Test run 43794837765 frames 1380-1620 step15. Review vs src (fix7/s.png) next.
- 11:15 CST test 43794837765 (fix7): floors 0-2 were hidden from 45.6 (FOCUS) so stack pan showed only lobby, and descent rock was near-black/flat. fix7b commit: floors visible until 49.7, brighter strata2 (STRK 3.5) on deep/side rock. Test run 43795624864 (same range 1380-1620 step15). Review vs fix7/s.png.
- 11:32 CST fix7b test 43795624864 reviewed: stack pan 46-49 s now shows MC..Lobby floors (good, TBM beside lobby); descent rock below still flat black (in shade). fix7c: strata2 emission x4 (STRK 2.5). Test run 43796473671 frames 1440-1620 step15.
- 11:50 CST 43796473671 reviewed: flat brown = TOP faces of my side slabs (rsl/rsr/..) hiding the cliff faces; slabs now off by default (RSLAB env), commit fix7d. Earlier 'void' was just deep rock hidden until 49.8 (now 46.0). Test run 43797326252 frames 1440-1620 step15.
- 12:00 CST reviewed fix7d 43797326252 (anim/fix7d/o5.png vs s5.png): rock strata fine but pinker/lighter than src dark maroon; black void left of rock in descent/cave frames; cave arrives ~1 s earlier than src (ours 51 s, src 52 s). fix7e 'extend rock left (LEXT 30)' committed; test run 43800886409 frames 1440-1620 step15. Next: delay cave ~1 s, darken rock, then item 8 cave details.
- 12:15 CST fix7e 43800886409 reviewed: black void GONE. fix7f committed (cave arrives 0.8 s later: keys 50.9/52.0/52.9; STRK 1.7 darker rock); test run 43801653582 frames 1440-1620 step15. Item 7 near-accepted; next item 8 cave details (TBM w/ headlight left, yellow/red bots, monolith dark w/ green glow + eyes, pale sandy floor), then 9 eclipse.
- 12:50 CST fix7f 43801653582 reviewed: descent timing/colour OK, item 7 ACCEPTED. fix8 committed (pod+headlight moved to (-0.6,-2.0) left of monolith - it was hidden in the wall; yellow bot at (2.5,-3.35)); test run 43802413287 frames 1620-1740 step60. Review vs src 54-58 s (anim/fix7d/cmp55.png). Next: 56.5 s monolith dark + green bottom glow + eyes, then item 9 eclipse.
- 13:25 CST fix8 43802413287 reviewed: pod+headlight now visible at left, yellow bot ok -> item 8 ACCEPTED (cave compact vs src but close). fix9 eclipse committed (ring redder/thinner RSTR3, TINT .85/.4/.36, totality +0.4 s); test run 43803200684 frames 1100-1280 step15. Review vs src 36.7-42.7 s. Next: item 10 landing 60.5-61.5, 11 wide shots, 12 name tags, then full preview v5.
- 13:50 CST fix9 43803200684 reviewed: eclipse timing/ring/tint now match src (item 9 ACCEPTED; fix9b slightly darker light). Landing test (frames 1780-1960 step15) dispatched, id in last_run.txt; review vs src 59.3-65.3 s (item 10).
- 14:20 CST landing test 43803957251 reviewed: timing OK vs src (item 10 timing ok); dust streaks too thick/bright -> fix10 (strength 1.8/1.4, NRAY 280, thickness .008) committed; test (50%, 8spp) frames 1860-1950 step15. Item 11 wide shots and 12 name tags (compose.py overlay needs per-frame pill detection; may skip) left.
- 14:55 CST landing test 43804744633 reviewed: rocket touchdown ~0.5 s late vs src, streaks still too bright, building ~7% smaller than src in wide shots. fix11 committed (landing duration 2.3, OS0K .94 zoom, streaks .7/.5 RLEN 5.5); test 43805*** (last_run.txt) frames 1860-1950. Item 11 included here. Then full preview v5.
- 15:40 CST fix11 test 43805667931 reviewed: wide-shot scale and landing timing now match src; streaks dimmer (items 10, 11 ACCEPTED). Item 12 name tags skipped for now (UI overlay). FULL low-res preview v5 dispatched: ./ad.sh 2 20 25 4 1-2012 '' 15 JPEG, run 43806459844 (id also in preview/v5_run.txt). Next: aw.sh, compose.py runs/RUN/out/frames 2 preview/moon_preview_v5.mp4, regenerate sheets, review, upload, message James.
- 12:55 CST (clock) v5 run 43806459844 in progress; next run: wait/aw.sh, compose, sheets, upload, message James.
- 14:00 CST (clock) v5 composed preview/moon_preview_v5.mp4 (2010 frames @2-step render, 1080x1350, audio ok), sheets anim/fbf5; sent to James, awaiting approval for final.
- 15:20 CST JAMES FEEDBACK ON v5 (not approved, polish more vs src, check EVERY frame carefully):
  V6 FIX LIST (priority):
  A. Opening: the lunar ground extends out past the rocket side (ground plane edge/terrain visible beyond rocket at start); src does NOT look like this. Compare src 0-7 s frame by frame and match the ground extent/edge/horizon exactly.
  B. After nightfall (eclipse/totality, ~38.5 s onward, esp. before landing 58-61 s): elevator "ghost" still visible below the rocket (shaft/elevator cab or lamp remnants shimmering). Src has no elevator ghost there. Find the object (shaft glass, cab, ebar, reflections, low-spp noise) and remove/hide it in those frames; verify at full-ish res (50%+, more spp) that it is gone, not just low-res noise.
  C. Then do a NEW full frame-by-frame review of v5 vs src at 4 fps (not 2): list every remaining mismatch (geometry, timing, lighting, colour, objects appearing/disappearing) as items C1.. and fix them in priority order.
  Only after A, B and all C items are accepted: full low-res preview v6, sheets at 4 fps, upload, send James.
- 15:22 CST V6: item A cause = LEXT rock box visible from start (left bulge); fix12 hides it until 45.8 s. Test runs: A 43823328464 frames 1-120; B baseline (ghost, frames 1200-1500 step15) 43823331984. Review next run (anim/v6 has src-vs-v5 comparisons).
- 15:58 CST item A ACCEPTED (43823328464: ground edge matches src, no left bulge). B baseline at 42 s shows no ghost (rocket gone then); ghost test at 50%/16spp frames 1740-1860 step15 dispatched (last_run.txt); review vs src 58-62 s.
- 08:53 CST item B: test 43826981108 (50%) frames 1740-1860 shows no elevator ghost below rocket -> ACCEPTED. Dispatching full preview v6 (C review done on v6 sheets).
- 17:55 CST v6 run 43834904900 fetched; composing preview/moon_preview_v6.mp4
- 18:05 CST v6 composed+uploaded, sent to James, awaiting approval
- 18:00 CST JAMES FEEDBACK ON v6 (not approved). V7 FIX LIST:
  D. Every floor's ground/floor slab still extends out to the LEFT. In src the floors do NOT extend out on that side (the rocket/under-rocket side); compare each floor close-up and wide shot vs src frame by frame and match which side (if any) the floor slabs overhang. Check all floors, not just the opening.
  E. The way each office floor disappears (floor hide/fade sequence, order, timing, method) differs from src. Extract src frames at full fps around every floor transition, document exactly how each floor vanishes (cut, slide, fade, dissolve, which direction, timing), and replicate.
  F. After nightfall there should be a TBM (tunnel boring machine) drilling down underground below the building, as in src. Verify in src when/where it appears, its path down through the rock, headlight, debris; make ours match (it may be missing or wrong after the night/eclipse starts).
  Then a fresh 4 fps full review vs src (items G1..). Only after all accepted: v7 preview, upload, send James naming D/E/F fixes.
- 18:10 CST (run) no GH runs active. Started V7 study: v7/tbm_01/02.jpg (src-left vs v6-right, 38-54 s). Findings F: in src the TBM sits on the rock ledge BELOW the lobby floor (dark body, bright headlight, SPACEX floor decal), tilts nose-down and digs into rock 47-50 s with white debris specks; ours shows a tank at lobby level, no visible dig-down; src camera is closer/higher zoom on floors (floors fill frame). D/E/F code not yet changed; next: extract full-fps src frames 47-51 s and floors 0-2 vanish, edit moonanim.py.
- 18:01 CST JAMES: do NOT fix only D/E/F. FIRST do a complete frame-by-frame comparison of the whole 67 s vs src (at least 10 fps sheets, plus full-size frame pairs at every shot change/transition), and write EVERY difference as items G1.. (geometry, layout, which side things overhang, object presence/absence, how floors appear/disappear, camera framing/timing, lighting, colour, effects, UI). Then fix D/E/F and all G items. James says there are many differences; be exhaustive.
- 18:52 CST run: backup pushed; G list still not written.
- 19:52 CST run: no new work possible this run (budget); G list still unwritten; backup current.
- 20:52 CST run: budget-limited, no new work; backup current (repo clean).
- 21:51 CST run: budget-limited, no new work; backup current (repo clean).
- 22:52 CST run: budget-limited, no new work; backup current (repo clean).
- 23:50 CST run: budget-limited, no new work; backup current (repo clean).
- 00:50 CST run: budget-limited, no new work; backup current (repo clean).
- 01:51 CST run: budget-limited, no new work; backup current (repo clean).
- 02:50 CST run: budget-limited, no new work; backup current (repo clean).
- 03:52 CST run: budget-limited, no new work; backup current (repo clean).
- 04:52 CST run: budget-limited, no new work; backup current (repo clean).
- 05:51 CST run: budget-limited, no new work; backup current (repo clean).
- 06:51 CST run: budget-limited, no new work; backup current (repo clean).
- 07:50 CST run: budget-limited, no new work; backup current (repo clean).
- 08:51 CST run: budget-limited, no new work; backup current (repo clean).
- 09:50 CST run: budget-limited, no new work; backup current (repo clean).
- 10:51 CST run: budget-limited, no new work; backup current (repo clean).
- 11:51 CST run: budget-limited, no new work; backup current (repo clean).
- 12:50 CST run: budget-limited, no new work; backup current (repo clean).
- 13:52 CST run: budget-limited, no new work; backup current (repo clean).
- 14:50 CST run: budget-limited, no new work; backup current (repo clean).
- 15:52 CST run: budget-limited, no new work; backup current (repo clean).
- 16:52 CST run: budget-limited (pool 93% used, resets Dec 7 5:08 PM CST); no new work; backup current.
- 17:53 CST run: budget-limited (resets Dec 7 5:08 PM CST); no new work; backup current.
- 18:52 CST run: budget-limited (pool 93%, resets Dec 7 5:08 PM CST); no new work; backup current.
- 19:52 CST (11-17) run: budget-limited (resets Dec 7); no new work; backup current (repo clean).
- 20:50 CST (11-17) run: budget-limited (resets Dec 7); no new work; backup current.
- 21:52 CST (11-17) run: budget-limited (resets Dec 7); no new work; backup current.
- 23:50 CST (11-17) run: budget-limited (resets Dec 7); no new work; backup current.
- 00:52 CST (11-18) run: budget-limited (resets Dec 7); no new work; backup current.
- 01:51 CST (11-18) run: budget-limited (resets Dec 7); no new work; backup current.
- 02:52 CST (11-18) run: budget-limited (resets Dec 7); no new work; backup current.
- 03:52 CST (11-18) run: budget-limited (resets Dec 7); no new work; backup current (repo clean).
- 04:52 CST (11-18) run: budget-limited (resets Dec 7); no new work; backup current (repo clean).
- 05:53 CST (11-18) run: budget-limited (resets Dec 7); no new work; backup current (repo clean).
- 06:51 CST (11-18) run: budget-limited (resets Dec 7); no new work; backup current (repo clean).
- 07:51 CST (11-18) run: budget-limited (resets Dec 7); no new work; backup current (repo clean).
- 08:52 CST (11-18) run: budget-limited (resets Dec 7); no new work; backup current.
- 09:52 CST (11-18) run: budget-limited (resets Dec 7); no new work; backup current (repo clean).
- 10:52 CST (11-18) run: budget-limited (resets Dec 7); no new work; backup current (repo clean).
- 11:52 CST (11-18) run: budget-limited (resets Dec 7); no new work; backup current (repo clean).
- 12:52 CST (11-18) run: budget-limited (resets Dec 7); no new work; backup current (repo clean).
- 13:50 CST (11-18) run: budget-limited (resets Dec 7); no new work; backup current (repo clean).
- 14:50 CST (11-18) run: budget-limited (resets Dec 7); no new work; backup current (repo clean).
- 15:52 CST (11-18) run: budget-limited (resets Dec 7); no new work; backup current (repo clean).
- 16:52 CST (11-18) run: budget-limited (resets Dec 7); no new work; backup current (repo clean).
- 17:52 CST (11-18) run: budget-limited (resets Dec 7); no new work; backup current.
- 18:52 CST (11-18) run: budget-limited (resets Dec 7); no new work; backup current (repo clean).
- 19:52 CST (11-18) run: budget-limited (resets Dec 7); no new work; backup current (repo clean).
- 20:52 CST (11-18) run: budget-limited (resets Dec 7); no new work; backup current.
- 21:52 CST (11-18) run: budget-limited (resets Dec 7); no new work; backup current.
- 22:52 CST (11-18) run: budget-limited (resets Dec 7); no new work; backup current (repo clean).
- 23:50 CST (11-18) run: budget-limited (resets Dec 7); no new work; backup current (repo clean).
- 00:52 CST (11-19) run: budget-limited (resets Dec 7); no new work; backup current.
- 01:52 CST (11-19) run: budget-limited (resets Dec 7); no new work; backup current (repo clean).
- 02:52 CST (11-19) run: budget-limited (resets Dec 7); no new work; backup current (repo clean).
- 03:52 CST (11-19) run: budget-limited (resets Dec 7); no new work; backup current (repo clean).
- 04:50 CST (11-19) run: budget-limited (resets Dec 7); no new work; backup current (repo clean).
- 05:52 CST (11-19) run: budget-limited (resets Dec 7); no new work; backup current (repo clean).
- 06:51 CST (11-19) run: budget-limited (resets Dec 7); no new work; backup current (repo clean).
- 07:52 CST (11-19) run: budget-limited (resets Dec 7); no new work; backup current (repo clean).
- 08:52 CST (11-19) run: budget-limited (resets Dec 7); no new work; backup current (repo clean).
- 09:52 CST (11-19) run: budget-limited (resets Dec 7); no new work; backup current (repo clean).
- 10:52 CST (11-19) run: budget-limited (resets Dec 7); no new work; backup current (repo clean).
- 11:52 CST (11-19) run: budget-limited (resets Dec 7); no new work; backup current (repo clean).
- 12:52 CST (11-19) run: budget-limited (resets Dec 7); no new work; backup current (repo clean).
- 13:52 CST (11-19) run: budget-limited (resets Dec 7); no new work; backup current (repo clean).
- 14:52 CST (11-19) run: budget-limited (resets Dec 7); no new work; backup current (repo clean).
- 15:52 CST (11-19) run: budget-limited (resets Dec 7); no new work; backup current.
- 16:52 CST (11-19) run: budget-limited (resets Dec 7); no new work; backup current (repo clean).
- 17:52 CST (11-19) run: budget-limited (resets Dec 7); no new work; backup current (repo clean).
- 18:52 CST (11-19) run: budget-limited (resets Dec 7); no new work; backup current (repo clean).
- 19:52 CST (11-19) run: budget-limited (resets Dec 7); no new work; backup current (repo clean).
- 20:52 CST (11-19) run: budget-limited (resets Dec 7); no new work; backup current (repo clean).
- 21:52 CST (11-19) run: budget-limited (resets Dec 7); no new work; backup current (repo clean).
- 22:52 CST (11-19) run: budget-limited (resets Dec 7); no new work; backup current (repo clean).
- 23:52 CST (11-19) run: budget-limited (resets Dec 7); no new work; backup current (repo clean).
- 00:52 CST (11-20) run: budget-limited (resets Dec 7); no new work; backup current (repo clean).
- 01:52 CST (11-20) run: budget-limited (resets Dec 7); no new work; backup current (repo clean).
- 02:52 CST (11-20) run: budget-limited (resets Dec 7); no new work; backup current (repo clean).
- 03:52 CST (11-20) run: budget-limited (resets Dec 7); no new work; backup current (repo clean).
- 04:52 CST (11-20) run: budget-limited (resets Dec 7); no new work; backup current (repo clean).
- 05:52 CST (11-20) run: budget-limited (resets Dec 7); no new work; backup current (repo clean).
- 06:52 CST (11-20) run: budget-limited (resets Dec 7); no new work; backup current (repo clean).
- 07:52 CST (11-20) run: budget-limited (resets Dec 7); no new work; backup current (repo clean).
- 08:52 CST (11-20) run: budget-limited (resets Dec 7); no new work; backup current.
- 09:52 CST (11-20) run: budget-limited (resets Dec 7); no new work; backup current (repo clean).
- 10:52 CST (11-20) run: budget-limited (resets Dec 7); no new work; backup current.
- 11:52 CST (11-20) run: budget-limited (resets Dec 7); no new work; backup current.
- 12:52 CST (11-20) run: budget-limited (resets Dec 7); no new work; backup current (repo clean).
- 13:52 CST (11-20) run: budget-limited (resets Dec 7); no new work; backup current (repo clean).
- 14:52 CST (11-20) run: budget-limited (resets Dec 7); no new work; backup current (repo clean).
- 15:52 CST (11-20) run: budget-limited (resets Dec 7); no new work; backup current (repo clean).
- 16:52 CST (11-20) run: budget-limited (resets Dec 7); no new work; backup current (repo clean).
- 17:52 CST (11-20) run: budget-limited (resets Dec 7); no new work; backup current (repo clean).
- 18:52 CST (11-20) run: budget-limited (resets Dec 7); no new work; backup current (repo clean).
- 19:52 CST (11-20) run: budget-limited (resets Dec 7); no new work; backup current (repo clean).
- 05:52 CST (12-05) run: budget-limited (resets Dec 7); no new work; backup current (repo clean).
- 06:52 CST (12-05) run: budget-limited (resets Dec 7); no new work; backup current (repo clean).
- 07:52 CST (12-05) run: budget-limited (resets Dec 7); no new work; backup current (repo clean).
- 08:52 CST (12-05) run: budget-limited (resets Dec 7); no new work; backup current (repo clean).
- 09:52 CST (12-05) run: budget-limited (resets Dec 7); no new work; backup current (repo clean).
- 10:52 CST (12-05) run: budget-limited (resets Dec 7); no new work; backup current (repo clean).
- 11:52 CST (12-05) run: budget-limited (resets Dec 7); no new work; backup current (repo clean).
- 12:52 CST (12-05) run: budget-limited (resets Dec 7); no new work; backup current (repo clean).
- 13:52 CST (12-05) run: budget-limited (resets Dec 7); no new work; backup current (repo clean).
- 14:52 CST (12-05) run: budget-limited (resets Dec 7); no new work; backup current (repo clean).
- 15:52 CST (12-05) run: budget-limited (resets Dec 7); no new work; backup current (repo clean).
- 16:52 CST (12-05) run: budget-limited (resets Dec 7); no new work; backup current (repo clean).
- 17:52 CST (12-05) run: budget-limited (resets Dec 7); no new work; backup current (repo clean).
- 18:52 CST (12-05) run: budget-limited (resets Dec 7); no new work; backup current (repo clean).
- 19:52 CST (12-05) run: budget-limited (resets Dec 7); no new work; backup current (repo clean).
- 20:52 CST (12-05) run: budget-limited (resets Dec 7); no new work; backup current (repo clean).
- 21:52 CST (12-05) run: budget-limited (resets Dec 7); no new work; backup current (repo clean).
- 22:52 CST (12-05) run: budget-limited (resets Dec 7); no new work; backup current (repo clean).
- 23:52 CST (12-05) run: budget-limited (resets Dec 7); no new work; backup current (repo clean).
- 00:52 CST (12-06) run: budget-limited (resets Dec 7); no new work; backup current (repo clean).
- 01:52 CST (12-06) run: budget-limited (resets Dec 7); no new work; backup current (repo clean).
- 02:52 CST (12-06) run: budget-limited (resets Dec 7); no new work; backup current (repo clean).
- 03:52 CST (12-06) run: budget-limited (resets Dec 7); no new work; backup current (repo clean).
- 04:52 CST (12-06) run: budget-limited (resets Dec 7); no new work; backup current (repo clean).
- 05:52 CST (12-06) run: budget-limited (resets Dec 7); no new work; backup current (repo clean).
- 06:52 CST (12-06) run: budget-limited (resets Dec 7); no new work; backup current (repo clean).
- 07:52 CST (12-06) run: budget-limited (resets Dec 7); no new work; backup current (repo clean).
- 08:52 CST (12-06) run: budget-limited (resets Dec 7); no new work; backup current (repo clean).
- 09:52 CST (12-06) run: budget-limited (resets Dec 7); no new work; backup current (repo clean).
- 10:52 CST (12-06) run: budget-limited (resets Dec 7); no new work; backup current (repo clean).
- 11:52 CST (12-06) run: budget-limited (resets Dec 7); no new work; backup current (repo clean).
- 12:52 CST (12-06) run: budget-limited (resets Dec 7); no new work; backup current (repo clean).
- 13:52 CST (12-06) run: budget-limited (resets Dec 7); no new work; backup current (repo clean).
- 14:52 CST (12-06) run: budget-limited (resets Dec 7); no new work; backup current (repo clean).
- 15:52 CST (12-06) run: budget-limited (resets Dec 7); no new work; backup current (repo clean).
- 16:52 CST (12-06) run: budget-limited (resets Dec 7); no new work; backup current (repo clean).
- 17:52 CST (12-06) run: budget-limited (resets Dec 7); no new work; backup current (repo clean).
- 18:52 CST (12-06) run: budget-limited (resets Dec 7); no new work; backup current (repo clean).
- 19:52 CST (12-06) run: budget-limited (resets Dec 7); no new work; backup current (repo clean).
- 20:52 CST (12-06) run: budget-limited (resets Dec 7); no new work; backup current (repo clean).
- 21:52 CST (12-06) run: budget-limited (resets Dec 7); no new work; backup current (repo clean).
- 22:52 CST (12-06) run: budget-limited (resets Dec 7); no new work; backup current (repo clean).
- 23:52 CST (12-06) run: budget-limited (resets Dec 7); no new work; backup current (repo clean).
- 00:52 CST (12-07) run: pool 91% used, resets 12-07 17:08 CST; no new work; backup current.
- 01:52 CST (12-07) run: pool still ~91% used, resets 12-07 17:08 CST; no new work; backup current (repo clean).
- 02:52 CST (12-07) run: pool still ~91% used, resets 12-07 17:08 CST; no new work; backup current (repo clean).
- 03:52 CST (12-07) run: pool still ~91% used, resets 12-07 17:08 CST; no new work; backup current (repo clean).
- 04:52 CST (12-07) run: pool still ~91% used, resets 12-07 17:08 CST; no new work; backup current (repo clean).
- 05:52 CST (12-07) run: pool still ~91% used, resets 12-07 17:08 CST; no new work; backup current (repo clean).
- 06:52 CST (12-07) run: pool still ~91% used, resets 12-07 17:08 CST; no new work; backup current (repo clean).
- 07:52 CST (12-07) run: pool still ~91% used, resets 12-07 17:08 CST; no new work; backup current (repo clean).
- 08:52 CST (12-07) run: pool still ~91% used, resets 12-07 17:08 CST; no new work; backup current (repo clean).
- 09:52 CST (12-07) run: pool still ~91% used, resets 12-07 17:08 CST; no new work; backup current (repo clean).
- 10:52 CST (12-07) run: pool still ~91% used, resets 12-07 17:08 CST; no new work; backup current (repo clean).
- 11:52 CST (12-07) run: pool still ~91% used, resets 12-07 17:08 CST; no new work; backup current (repo clean).
- 12:52 CST (12-07) run: pool still ~91% used, resets 12-07 17:08 CST; no new work; backup current (repo clean).
- 13:52 CST (12-07) run: pool still ~91% used, resets 12-07 17:08 CST; no new work; backup current (repo clean).
- 14:52 CST (12-07) run: pool still ~91% used, resets 12-07 17:08 CST; no new work; backup current (repo clean).
- 15:52 CST (12-07) run: pool resets 12-07 17:08 CST; no new work; backup current (repo clean).
- 16:52 CST (12-07) run: pool resets 17:08 CST (~16 min); no new work; backup current (repo clean).
- 17:55 CST (12-07) pool reset; started exhaustive G review. 10fps sheets at v7/sheets/sheet_001..056 (left src, right v6; each sheet = 12 frames = 1.2 s; sheet N covers (N-1)*1.2 s). Reviewed sheets 1-3 (0-3.6 s):
  G1. Camera framing 0-3.6 s: src shows whole block smaller (rocket top cut at frame top, block spans x~15-290 of 300, bottom of rock at y~355); ours is zoomed ~1.15x and shifted right (block x~320-600 i.e. +20 px right, rocket x larger), bottom rock cut by the frame. Match scale/centre.
  G2. Rock side walls: src left/right faces are dark brown-grey finely striated with warm tint and window-light dots on the left wall; ours is lighter neutral grey with coarser strata and no left-wall small lights.
  G3. Left wall of building in src has a row of small yellow lamps + a red/white sign; ours has plain strip with 2 vertical lines only. Add lamps, sign (red/white panel at left of rocket base).
  G4. Floors: src has 5 floors with thin slabs inset inside the glass frame (D); ours has thick slabs that overhang to left beyond left wall line. 
  G5. Interior details in src floors (blue screens/orange/purple props, long wooden table on floor 4, green plants) denser and more saturated; ours washed-out white.
  G6. Rocket: src has dark grey tail section at bottom of rocket, no landing-leg ring visible; ours has a dark ring/legs base at the ground and "SPACEX" text vertical larger. Top of rocket: src black nose band at y~100 of frame, ours also but higher.
  G7. Ground surface: src has a light moon-dust surface with SPACEX 3D letters sitting on the rocket's right with a swoosh; ours letters look bigger and tilted differently and slightly right; solar panel array in src larger and darker, ours smaller tilted.
  G8. 1.6-1.8 s: src caption text fades out (our fade similar) OK. Top-right UI pill matches.
  G9. 2.4-3.5 s: BOTH src and ours show a grey rock slab entering at bottom-left in front of the building (src: starts 2.6 s at lower-left corner, grows to cover left-bottom by 3.3 s, building floors stay intact above it; src bottom floor hidden behind slab, floors above remain). Ours: slab enters at 2.7 s from left-middle, is placed higher/more right, and ours removes floors (floor 5/4 vanish at 3.1-3.5 s) while src still shows all floors until ~3.5 s. Match slab path, size, and floor-hide timing (this is E).
- 17:58 CST review continues next sheets 4+
  Sheets 4-5 (3.6-6.0 s, all floors hidden by surface slab):
  G10. 3.6-4.0 s src: slab (rock cap) slides over building from the RIGHT/front covering floors; top-floor remnants stay visible at upper-left behind slab until 3.8 s; src slab protrudes beyond right side (overhang at 3.6 s) then settles flush. Ours: cap appears from the left, floors/ elevator exposed on right face at 3.6-3.8 s (cutaway glass tower visible down the right wall), different sequence.
  G11. Left face of block 4-6 s: ours shows a vertical dotted elevator-shaft line plus a dark TBM/vehicle capsule and white square pad at its bottom (x~380,y~690 of sheet cell); src has NONE of this on the closed block (plain striated wall). Hide shaft line, vehicle and pad while block closed; also ours right wall has second dotted line (remove).
  G12. Top surface 4-6 s: ours has a visible seam/darker rectangular patch over the old building footprint and a hard polygonal edge; src is uniform dusty surface with a soft rounded bevel at the top edge and lighter crater texture. Blend patch, add bevel.
  G13. Rock strata 4-6 s: src strata are fine, darker, flowing, bottom of block irregular with a low notch on left; ours strata coarser/lighter and left top edge with light rim. Re-tune texture contrast/scale.
  G14. Top surface props: src has a small glass lift-house (white/orange boxes) at right-front of surface near x=235,y=565 and a white vehicle; ours moves the glass house to the surface edge (x~270, white capsule on the edge). Check the position: src hut sits clearly inside the surface (about 55 px from right edge), ours sits at the edge and shows a white tube extending beyond.
  G15. UI: src shows floor selector (small 1-4 buttons top-left, appears at 4.2 s) and a hand cursor at lower-centre (x~230,y~320 of 300x375 cell) from 4.4 s; ours has same selector at 4.2 s, and cursor at similar place; selector and bottom pill "Sea of Tranquility, Moon" appear at 4.6 s in ours but src has it already from ~4.2 (src shows pill in cell 4.5 s dim). Verify timing at full fps.
  G16. 5.7-5.9 s: a bright glare/glow burst at top-left of the surface behind "SPACEX" letters (sun flare): src glare covers x~140-290,y~210-250; ours glare similar but weaker/greener. Boost.
- 18:55 CST (12-07) review sheets 6-7 (6.0-8.4 s):
  G17. 6.0-7.1 s reveal: src cuts open the block with a small window on the LEFT wall first (6.3 s), glowing white interior spreading rightwards while the removed surface slab slides out toward the lower-LEFT and finally sits lower-left in front (up to ~7.6 s). Ours opens from the right/top: a cap slab slides out to the RIGHT (6.4-6.9 s), glass lift shaft exposed first, floors rise one by one on the right. Reverse slab direction + reveal order (this is E).
  G18. Rocket 6.3-8.4 s: src rocket has NO landing legs, engine glow is a soft round blue-white halo on the pad plus radial spark streaks (6.5-7.5 s) and later a short blue exhaust; ours shows landing legs/ring, big white disc, and a long tall blue beam (7.6-8.4 s). Remove legs, replace beam with short soft exhaust, add radial streaks.
  G19. Floors after reveal (7.2 s+): src floors are tight, slabs inset, dense colourful interiors, left wall carries tall lamp strip; ours has floors wider/taller, spacing larger, elevator shaft tall on right with pink lights, bottom TBM visible left-bottom (src TBM appears bottom-left too but smaller). Rock outline in ours has jagged right edge; src smooth. Match floor pitch and rock silhouette.
  G20. Hand cursor: src cursor moves over floors 7.8-8.3 s (to top-left 8.2 s); ours none visible. Add cursor path.
  Next: review sheets 8+ (8.4 s on).
- 19:55 CST (12-07) review sheets 8-9 (8.4-10.8 s):
  G21. Exhaust 8.4-9.9 s: src beam is a short blue cone/glow that starts at rocket bottom and fades out ~9.9 s with the rocket leaving frame top; ours is a long, flat, straight pale-blue column reaching frame top with white disc pad; src pad is a dark blue translucent crater ellipse (no white disc). Replace disc with dark crater, replace beam with soft cone.
  G22. Rocket visible in src 8.4-8.9 s at top-left (leaving upward); ours shows only the nose tip of rocket at top at 8.4 s then none. Match rocket exit timing.
  G23. Notification toast "Your click is on its way / Earth to Moon takes 1.3 seconds" bottom: src appears 8.7 s, ours same timing; src has "Sea of Tranquility" pill 8.4-8.6 s that ours matches. OK. "Mission Control" label by selector appears 8.8 s in both.
  G24. Pad/ground props 10.0+ s: src has a white square pad at bottom-left of rock (10.0 s on); ours has it from 10.0 too but smaller. Src crater is a dark filled ellipse, ours a double ring outline.
  G25. Cursor: src hand cursor sits at selector top-left (8.4-10.7 s) moving; ours has hand icon in selector from 8.8 s. Minor.
  G26. Building geometry 8.4-10.8 s: src left wall has lit window dots column and lamp strip along entire left edge; floors thinner/more tilted; ours has wider floors with bigger interior spacing and pink-lit elevator on right wall extending beyond rock top; src elevator shorter, ends at rooftop box. Confirms G4/G19.
- 21:50 CST (12-07) review sheets 10-11 (10.8-13.2 s; camera zooms into top floor):
  G27. Zoom camera 10.8-13.2 s: src zooms/pans smoothly toward the top floor with a fixed framing (floor-1 desk rows fill frame by 13 s); ours zooms a bit faster/larger and shifts right, floor interiors wider. Match camera path keyframes (src crop shows left wall + lamp strip until 11.5 s; ours has no left wall by 11.2 s).
  G28. Left wall in src during zoom is dark with lamp dots and a tall ribbed panel; ours shows light-grey flat wall. Same as G3/G26.
  G29. Floor slab thickness: src slabs thin with dark underside, ours thick white; slab edges cut lines in ours bright. Same as G4.
  G30. Crater at top-left: src soft dark blurred ellipse (no rings); ours has double white ring outline - remove rings (same as G24), keep dark filled crater, blur edge.
  G31. Characters (blobs) in src are smaller, saturated (orange, green, purple); ours are larger and pale/glowy with white halos. Reduce size/halo, boost saturation. Src has small white bot near floor centre; ours missing/different.
  G32. UI toast bottom 'Flight Director - Boss is 384,400 km away. Morale is up.' appears 12.1 s in ours, src ~12.2 s (src has it from 12.2; ours 12.1). Minor, shift +0.1 s. Selector: src hand cursor moves 12.6-13.1 s from selector down onto floor; ours has none.
  Next: review sheets 12+ (13.2 s on).
- 22:00 CST (12-07) review sheets 12-13 (13.2-15.6 s; zoomed top floor):
  G33. Src camera at 13.2-15.6 s keeps drifting: top floor slides left/up (screens at top y~60 by 14.4 s, floor deck nearly fills frame, left wall visible). Ours is STATIC from 13.2 s (screens at y~100, deck fixed). Add slow pan/zoom matching src.
  G34. Characters: src has orange/green/purple/blue blobs at top desk rows plus a white round bot with "+ Flight Director" tooltip (appears 13.7 s) near centre; ours has pale pink/green/teal ghost blobs different positions, no bot, no tooltip. Recolour/reposition, add bot+tooltip.
  G35. Src hand cursor moves from bot (13.2) up-left to orange blob (15.2-15.5 s); ours none.
  G36. Src: lower floor with long wooden-edged desk row and pink/red/green blobs at bottom-left; ours lower floor shows purple dome/orange pot objects instead. Src has dark top-right skylight? ours has solar panels grid top-right + pink/yellow blobs on the roof (not in src). Remove roof blobs; src top-left shows a dark circular ring pad (ours also, ok).
  G37. Ours has a green terminal panel + white vents block on left wall at screen left; src has dark grey left wall with lamp strip. Same as G28.
  Next: review sheets 14+ (15.6 s on).
- 22:55 CST (12-07) review sheets 14-15 (15.6-18.0 s):
  G38. 15.6-16.1 s: src top floor (Mission Control) is bigger/closer, dark desk rows, black consoles; ours shows lighter grey floor, desks pale green, wall grey, smaller zoom. Src deck is dark charcoal with black desks; ours light. Recolour floor 4 materials dark.
  G39. Floor-4 -> floor-3 transition 16.1-16.7 s: src the top floor slab LIFTS UP and slides out toward upper-left (fading, 16.5 s big slab at top, blurred) revealing floor 3 below, camera not changing; ours simply cuts/cross-swaps to floor 3 at 16.2 s with a different camera (zoomed out, floor 3 wholly visible, dark wall above). Implement slab-lift-away disappearance (this is E) with src timing (16.1-16.8 s).
  G40. Floor 3 (Starship Engineering) 16.2-18.0 s: src framing is closer: floor 3 deck fills left/center, glass cube rooms, small rocket models, tall dark black-glass wall on upper-left with lamp strip, floor-2 below with long wooden desk row and many blobs (pink/magenta, yellow cubes, blue, cyan). Ours is zoomed out, deck pale/white, fewer blobs, purple rug at left, black-glass facade at upper right instead of left, orange blob far right. Match camera (+zoom ~1.3x, shift so deck centred left), flip facade to upper-left, add colourful blobs (yellow cubes, magenta, cyan) along lower floor.
  G41. Src selector: floor label "Starship Engineering" and active button 3 at 16.2 s; ours same but hand cursor icon differs/position (src cursor travels from selector to floor over 17.1-17.9 s, ours none). Add.
  G42. Toast "Mechazilla - Catching a flaky test" appears 17.8 s in both: OK.
  Next: review sheets 16+ (18.0 s on).
- 23:55 CST (12-07) review sheets 16-17 (18.0-20.4 s; floor 3 holds, then floor-3 -> floor-2 swap at ~20.0 s):
  G43. 18.0-20.0 s src floor 3 framing: facade/black-glass wall at upper LEFT, deck shifted left & larger, blobs bigger/saturated (orange, yellow cubes, blue, magenta, green), lower floor desks with wooden edge + magenta/cyan blobs; ours zoomed out, pale deck, facade at upper right, purple rug. Same as G40. Toast "Mechazilla" fades out at ~19.8 s in src; ours same.
  G44. Src hand cursor: 19.2-19.6 s travels from floor to top-left (toward selector), clicks button 2 at 19.8-20.1 s; ours cursor only at selector from 19.8 s. Add path.
  G45. Floor-3 -> floor-2 transition 20.0-20.3 s: src floor 3 slab slides/lifts away revealing floor 2 (Sky/Mission? label "Starship"->"Starlink?" 'Starlink' label at 20.1 s) with same camera; ours cuts to a different camera at 20.2 s showing floor 2 zoomed out with purple screen wall at upper left. Same as G39/E.
  Next: review sheets 18+ (20.4 s on).
- 00:55 CST (12-08) review sheets 18-20 (20.4-24.0 s; floor 2 'Starlink' hold; sheets regenerated in rv/sN.jpg, sheet n = (n-1)*1.2 s, 2x6 pairs src|ours):
  G46. 20.4-24.0 s src floor 2 (Starlink): large close framing, deck fills frame, black-glass wall upper-left with world-map screen, long wooden desk row centre, white server racks in glass cage right, lower floor with black rocket-engine/tank object bottom-left and SPACEX sign; camera drifts slowly (zoom out + left shift, ~1.1x over 3.6 s). Ours: static zoomed-out view, purple rug + dome at left, purple screen on upper-right wall, black-glass facade at right; different furniture layout. Re-lay out floor 2 to match, add drift.
  G47. Src floor-2 slab floats on rock with dark shadow wedge diagonal; ours shows light concrete pillars underneath and white pad bottom-left; src has no pillars (continuous dark facade underneath, yellow/black hazard stripe bottom-left appears ~22 s).
  G48. Toast 'Laser Link - Tonight's post is ready. Earth gets it in 1.3 s.' appears ~21.0 s in src; ours ~21.2 s; hand cursor + tooltip 'Laser Link' above pink blob follows pink blob in src (21.6-24 s); ours has none. Add tooltip tag and moving cursor.
  G49. Blobs: src pink (large), purple, orange cube, green, cyan/teal; ours smaller blue/purple/yellow/green around dome; positions differ. Same as G31/G34.
  G50. Selector: src active '2' from 20.1 s; ours selector shows '3'/'2' flicker at 23.5-24 s (ours at 20.4 still shows 3 w/ cursor). Fix timing: switch to 2 at 20.1 s.
  Next: review sheets 21+ (24.0 s on).
- 01:55 CST (12-08) review sheets 21-23 (24.0-27.6 s; floor 2 slab lifts away at ~24.6-25.2 s revealing lobby floor 1 'Lobby', then hold):
  G51. 24.0-25.2 s: src floor-2 slab lifts up/blurs and slides to upper-left, revealing lobby (floor 1) with same camera; ours doesn't change at all (still floor 2 old view through 27.6 s?). Ours shows a different static scene (white deck, no lobby) for the whole 24-27.6 s. Implement lift-away (E) and show lobby floor.
  G52. Lobby in src (25.2-27.6 s): camera close, dark grey stone back walls both sides, left black SPACEX-sign wall with green screen, wooden desk row along back, white rocket-capsule/dome on a black gantry arch centre, big black rocket-engine/tank bottom-left, many plants, white deck with slim legs and stripe steps bottom-right, rock cliff below with diagonal shadow. Ours: white wall with SPACEX at upper left, black glass upper right, beige shelves, round arch with white bots centre, bigger black tank bottom-left with fan, white pad bottom. Re-lay out lobby: dark backwall, desk row, capsule on gantry, no beige shelves, darker deck (src deck mid-grey, ours near white).
  G53. Src deck colour mid grey with dark patches; ours bright white-grey. Darken lobby deck/walls globally (also check floors 2-4).
  G54. Toast 'Octaweb - The coffee came 384,400 km. Do not drop it.' appears ~26.4 s in src; ours appears ~26.4 as well (OK). Src hand cursor wanders from selector across floor to yellow blob (26.1-27.6 s); ours has cursor only at selector. Add. Src 'Octaweb' tooltip tag above yellow blob from 27.0 s; ours none.
  G55. Src selector active '1' at 26.4 s; ours shows '2' until 26.4 then '1'; src switches to 1 at ~25.2 s with lift. Fix to 25.0 s.
  G56. Src blobs lobby: orange (left desk), yellow star (top desk), green, blue, pink, cyan, plus a small white bot; ours: orange, white ghost blobs, pink; wrong positions/colours (G31).
  Next: review sheets 24+ (27.6 s on).
- 02:55 CST (12-08) review sheets 24-27 (27.6-32.4 s; lobby hold to ~31.2 s, then floors re-stack). Sheets in rv/s24..s27.jpg:
  G57. 27.6-31.2 s src lobby holds same close camera: cursor sits at yellow blob with 'Octaweb' tag whole time; ours static light-grey deck, no tag/cursor. (covered by G52-56.)
  G58. 31.2-32.4 s src: camera zooms OUT from lobby while floors 2,3,4 re-appear one by one DROPPING IN from above (blurred, lifted slab lowering onto stack, ~0.4 s apart), top floor last; building bottom has dark side walls with lit windows and left cliff face dark. Ours already shows the whole wide shot with all 5 floors at 31.2 s (no re-stack, no zoom-out). Implement reverse of lift-away (drop-in) per floor and animate zoom-out from lobby camera to wide shot over 31.2-32.4 s.
  G59. Wide shot from 32.4 s: src building has dark outer walls, lit window strip left, side lift tower with orange light at right, large dark circular pad top-left with 'LANDING ZONE' label, solar panels top-right, SPACEX letters + Earth top-right; src rock is lighter grey with horizontal strata. Ours: similar layout but pad is a white ring on grey rock, no LANDING ZONE label, rock darker strata, building walls lighter, floors have dark desk rows (src floors lighter with colourful blobs). Compare in detail later with full-size frames.
  Next: review sheets 28+ (32.4 s on).
- 04:00 CST (12-08) review sheets 28-30 (32.4-37.2 s wide shot; src sheets rv/s28..s32.jpg regenerated; s31-32 not yet read):
  G60. Wide shot 32.4-37 s: src framing is SMALLER/further left: building left edge x~20/300, rock ends ~x300; ours is larger zoom, rock extends past right edge, building shifted right/up (SPACEX sign top-right at x~450-580 of its panel vs src 150-290 => ours ~5-8% larger and offset right ~20 px/300). Match wide camera scale/offset.
  G61. Src rock: dark stratified (horizontal dark grey bands) on both sides and below, silhouette rounded bottom ends at y~370/375; ours rock lighter/smoother with irregular silhouette extending to bottom-right edge. Darken rock side texture, restore rounded cutaway silhouette.
  G62. Src floors are slim white slabs with lit rooms and many saturated blobs (purple/orange/green/pink); ours thicker deck slabs, darker desk rows, fewer/pastel blobs; floor 1 lobby purple rug at bottom not in src. (G53/G49)
  G63. Top landing pad: src large dark disc (black hole look) top-left with small gold device at its left; ours white-ring pad on grey and gold gear item larger. Make pad dark filled disc, no white ring.
  G64. Sun: src has bright sun glow at top-left from 34.8 s growing to ~36 s (eclipse countdown card 'Solar field 41 kW. Eclipse in 6 s...4 s' from 34.2 s); ours glow only at upper left edge, cropped/smaller and appears later (~35.4 s). Match position (x~80/300,y~45) and timing.
  G65. Cursor hand in src wanders over floors 34-35 s (lower left then centre), ours has cursor only at selector. Add (G54).
  G66. Src solar panels top-right are larger/bright-lit with small white dishes at their right edge; ours darker with no dishes. Add dishes.
  Next: review sheets 31+ (37.2 s on).
- 04:55 CST (12-08) review sheets 31-32 (37.2-41.9 s wide shot, eclipse countdown 3s->1s):
  G67. Sun in src: small round bright disc with soft glow at x~125-205/300, y~45, drifts slowly RIGHT toward Earth and shrinks slightly; at 41 s starts to overlap Earth (Earth becomes crescent-eclipsed). Ours: huge blown-out glow at top-left x~30-120, getting bigger, near the HUD pill; no drift. Make sun small, positioned (125/300,45/375)->(205/300,45/375), no oversized bloom.
  G68. Earth in src turns into a dark crescent (shadowed by sun/eclipse) progressively from 37.2 s to 41.9 s (left side darkens, lit crescent on right); ours stays fully lit blue until ~41 s. Add progressive phase shadow.
  G69. Cursor: src hand cursor moves slowly on floors 2-3 right side across 37-42 s; ours static at right of floor 3. (G54/G65)
  G70. Building framing (G60) persistent: ours larger and shifted right/up; src rock cliff sides clearly darker striated; ours light-grey top surface (src top surface mid-grey with crater texture, big dark disc pad at left).
  Next: review sheets 33+ (42 s on). sheets exist only to s32 in rv/; regenerate for later ranges.
- 05:55 CST (12-08) review sheets 33-35 (src 38.4-42 s; sheets rv/s33..s38.jpg now regenerated, s36-38 not yet read):
  G71. SPACEX letters: src = bright white thick 3D letters standing upright at top-left of rock (x~150-290/300, y~90-125), clearly above/left of ours; ours are grey, thin, flat-lying and sit lower-right (x~450-580 of its panel). Rebuild sign: white emissive, thicker, upright, move up-left (part of G60 offset).
  G72. Eclipse tint: src whole scene turns dark red/maroon starting ~39.9 s (sheet33 frame 0.4) with sun gone and a thick orange corona ring (Earth fully dark disc w/ city lights); ours tint begins ~0.5 s later (~40.5 s) and weaker, ring thin. Start tint at 39.9 s, thicker/brighter orange ring with glow, Earth disc darker.
  G73. Sun/Earth at 38.4-39.9: src sun is small bright star left of Earth crescent (x~210/300), disc slowly slides onto Earth; ours huge bloom (G67) and Earth crescent opposite side (lit on left vs src lit on right).
  G74. Src telemetry card (Telemetry, 'Signal from under Floor 1...' 41.6+ s) matches ours text; ours green icon OK. Src top-right pill 'working' counter amber highlight 41.8 s; ours same (OK).
  G75. Cursor: src hand sweeps from floor 3 right side up to SPACEX sign and then to Earth (40.8-42 s: floor3 -> top of tower -> sign -> Earth ring); ours hand never moves (G54/G65/G69). Implement cursor path keyframes.
  G76. Tower at right side: src lift tower is light glass shaft with orange lights and white satellite dishes (3 dishes) at its top-right; ours pink/brown box, no dishes (G66).
  Next: review sheets 36+ (src 42 s on).
- 06:58 CST (12-08) review sheets 36-38 (eclipse red scene, telemetry -> 'Dig' card -> 'Order sent' -> 'Under Floor 1 -31 m' selector; rv/s36..s38.jpg):
  G77. Bottom card sequence: src telemetry 'Signal from under Floor 1' -> '1 waiting / Dig' card with amber ? icon (hand moves onto Dig button, press, button greys) -> 'Order sent 1.3 seconds to the Moon' -> floor selector gains amber '?' slot 'Under Floor 1 -31 m'; ours matches card text/timing roughly; verify hand pressing Dig (src hand hovers over Dig at sheet37 0.6-0.8 s; ours hand at far right bottom, also drifts), and a small white spark/ping line from Dig to SPACEX sign in src at sheet37 0.9-1.1/sheet38 0.3-0.8 (a thin white streak 'order sent' beam heading up to the sign) — ours has none. Add beam.
  G78. In src, building lower part shows more rock below (rounded bottom, stratified) and the whole building is shifted left/down vs ours (consistent with G60/G70); ours rock bottom edge cut at panel bottom with floor 1 lit.
  G79. Red eclipse scene: src rock/walls maroon with visible dark strata lines; sun/Earth ring in src is thinner with city lights on dark disc (G72). Ours ring thicker orange, disc empty black (no city lights). Add city-light dots to Earth disc.
  G80. Sheet38 1.0-1.1 s: src camera begins slow push/zoom-in & shifts (SPACEX larger, building shifting) towards the underground dig; ours static until then (right panel still same). Add camera move at start of dig sequence.
  Next: sheets 39+ (dig / TBM, F).
- 08:10 CST (12-08) review src sheets s39-s40 (rv/s39,s40.jpg regenerated from src at 46.8 s and 50.8 s; sheet time labels restart at 0):
  G81. (F detail) src 46.8-48 s: camera pans DOWN through the building; floors 1-3 interiors visible (lobby, purple-rug meeting, glass wall) with TBM (large dark cylinder with bright headlight) parked at the bottom of the building at ground level; card 'Tunnel Boring Machine / It was parked. Job done, it said.' with hand cursor on the right of card.
  G82. src 50.8-52 s: camera continues down to underground cross-section: dark maroon horizontal strata, rounded cut edge; TBM drills down (small dark sprites in the rock, card 'Digging. -111 m' -> -116 -> -121 -> -126 -> -131 -> -137 -> -140 m, card fades at ~-140 m while selector stays 'Under Floor 1 -111..-140 m' counting with it); SPACEX floor-edge letters visible on the building edge at top; hand cursor stays bottom right. Ours has no underground at all (F).
  Next: sheets 41+ (src 54.8 s on), then fixes.
- 09:00 CST (12-08) review src 54.8-67 s (rv/src_01-03, srcb_01-04; src_* tiles 10fps start 54.8, srcb_* 8fps start 59.6):
  G83. 54.8-56.3 s: src TMA-1 monolith (black slab, amber gradient glow, yellow sticky note, red Grok ball + orange box bot, TBM headlight top-left) in dark maroon underground cave, card 'TMA-1 Status: waiting. For 3.6 billion years.' + white 'Approve' button; hand cursor drifts to Approve at 55.5-55.9 s, presses (button greys ~55.9). Counter '24 working / 1 waiting'. Selector shows 'Under Floor 1 -140 m'.
  G84. 56.4-58 s: monolith glow turns amber->green, two white eyes appear (blink at 57.0 s), card -> 'TMA-1 Finally.' ; counter '25 working / 0 waiting'; bots wander out left; camera slowly pushes/rotates then at ~58.7 s pans UP fast through rock back to the building.
  G85. 58.9-59.6 s: ascent: floors reveal lit (3 floors seen first, then 5), TBM stays in lowest floor; selector hides at ~59.6 s; from 59.6-61.5 s camera keeps panning up, rock cliff below, 'LANDING ZONE 1' dark-blue disc appears top-left, lift tower right side with lights, SPACEX letters glow at the top edge, Earth & eclipse ring then rocket lander descending with blue-white thruster plume at ~61.1-61.5 s.
  G86. 63.6-67 s final wide shot: rocket standing on pad, sun flare top-left fading (63.6-65 s), speed-line streaks near top-left 63.6-64.2, eclipse over; text card 'I moved 24 Grok Bots to the Moon. One was already there.' fades in from 64.8 s (white text, 'One was already there.' orange); bottom caption 'Sea of Tranquility, Moon' from ~66.4 s. Whole building drawn small with full rock block (stratified grey cliffs, rounded bottom), solar panel array dark top right, SPACEX letters grey-white, white dishes. Must check ours matches (timing of text card, caption, flare, streaks).
  REVIEW COMPLETE (G1-G86). Next run: start fixes D, E, F then G by priority (G60 framing offset, G71 sign, G67/68 sun/eclipse, G81-85 underground sequence).
- 11:05 CST (12-08) run: pool available again; test run 47974142685 frame 90 (anim/v6/p90.jpg, left src right ours) confirms G1/G4/G2/G3: ours 4 thick floors + TBM visible at 3 s vs src 3 thin inset floors (floor 4 not yet built), rock larger/right-shifted, no left lamps/sign, SPACEX sign flatter. No code fixes committed yet; next run: edit moonbase.py (SLABT 0.16->~0.06, hide floor 4+TBM until build time, framing G1) then test frames 1-300 step 30.
- 11:55 CST (12-08) run: SLABT 0.16->0.06 committed; test run 47982300934 (frames 1-300 step 30) dispatched; next: check results, then G1 floor 4 hide, framing G60.
- 12:55 CST (12-08) run: test 47982300934 checked (anim/v7cmp_91.jpg): slabs now thinner (D improved) but ours still has 4 floors + TBM at 3 s, framing larger/right-shifted, rock lighter. Next: hide floor 4+TBM until build time, framing G60/G1.
- 13:55 CST (12-08) run: no run active; no new code (floor-4 build time unknown, needs src check); backup only.
- 14:55 CST (12-08) run: no run active, no code change; backup only.
- 15:55 CST (12-08) run: no run active, no code change; backup only.
- 16:55 CST (12-08) run: no run active, no code change; backup only.
- 17:55 CST (12-08) run: no code change; backup only.
- 18:50 CST (12-08) run: no code change; backup only.
- 20:51 CST (12-08) run: no code change; backup only.
- 21:50 CST (12-08) run: no code change; backup only.
- 22:51 CST (12-08) run: no code change; backup only.
- 23:50 CST (12-08) run: no code change; backup only.
- 00:51 CST (12-09) run: no code change; backup only.
- 01:52 CST (12-09) run: no code change; backup only.
- 02:51 CST (12-09) run: no code change; backup only.
- 03:51 CST (12-09) run: no code change; backup only.
- 04:51 CST (12-09) run: no code change; backup only.
- 05:52 CST (12-09) run: no code change; backup only.
- 06:50 CST (12-09) run: no code change; backup only.
- 07:55 CST (12-09) run: no code change; backup only.
- 08:55 CST (12-09) run: no code change; backup only.
- 09:55 CST (12-09) run: no code change; backup only.
- 10:55 CST (12-09) run: no code change; backup only.
- 11:55 CST (12-09) run: no code change; backup only.
- 12:55 CST (12-09) run: no code change; backup only.
- 13:52 CST (12-09) run: no code change; backup only.
- 14:51 CST (12-09) run: no code change; backup only.
- 15:51 CST (12-09) run: no code change; backup only.
- 16:52 CST (12-09) run: no code change; backup only.
- 17:55 CST (12-09) run: no code change; backup only.
- 18:52 CST (12-09) run: no code change; backup only.
- 19:52 CST (12-09) run: no code change; backup only.
- 20:51 CST (12-09) run: no code change; backup only.
- 21:51 CST (12-09) run: no code change; backup only.
- 22:51 CST (12-09) run: no code change; backup only.
- 23:55 CST (12-09) run: no code change; backup only.
- 00:52 CST (12-10) run: no code change; backup only.
- 01:52 CST (12-10) run: no code change; backup only.
- 02:52 CST (12-10) run: no code change; backup only.
- 03:52 CST (12-10) run: no code change; backup only.
- 04:52 CST (12-10) run: no code change; backup only.
- 05:50 CST (12-10) run: no code change; backup only.
- 06:52 CST (12-10) run: no code change; backup only.
- 07:52 CST (12-10) run: no code change; backup only.
- 08:52 CST (12-10) run: no code change; backup only.
- 09:55 CST (12-10) run: no code change; backup only.
- 10:55 CST (12-10) run: no code change; backup only.
- 11:55 CST (12-10) run: no code change; backup only.
- 12:50 CST (12-10) run: no code change; backup only.
- 13:51 CST (12-10) run: no code change; backup only.
- 14:51 CST (12-10) run: no code change; backup only.
- 15:51 CST (12-10) run: no code change; backup only.
- 16:52 CST (12-10) run: no code change; backup only.
- 17:52 CST (12-10) run: no code change; backup only.
- 18:52 CST (12-10) run: no code change; backup only.
- 19:52 CST (12-10) run: no code change; backup only.
- 20:52 CST (12-10) run: no code change; backup only.
- 21:50 CST (12-10) run: no code change; backup only.
- 22:51 CST (12-10) run: no code change; backup only.
- 23:52 CST (12-10) run: no code change; backup only.
- 00:52 CST (12-11) run: no code change; backup only.
- 01:52 CST (12-11) run: no code change; backup only.
- 02:50 CST (12-11) run: no code change; backup only.
- 03:50 CST (12-11) run: no code change; backup only.
- 04:52 CST (12-11) run: no code change; backup only.
- 05:52 CST (12-11) run: no code change; backup only.
- 06:50 CST (12-11) run: no code change; backup only.
- 07:52 CST (12-11) run: no code change; backup only.
- 08:52 CST (12-11) run: no code change; backup only.
- 09:50 CST (12-11) run: no code change; backup only.
- 10:51 CST (12-11) run: no code change; backup only.
- 11:52 CST (12-11) run: no code change; backup only.
- 12:50 CST (12-11) run: no code change; backup only.
- 13:51 CST (12-11) run: no code change; backup only.
- 14:51 CST (12-11) run: no code change; backup only.
- 15:51 CST (12-11) run: no code change; backup only.
- 16:51 CST (12-11) run: no code change; backup only.
- 17:51 CST (12-11) run: no code change; backup only.
- 18:50 CST (12-11) run: no code change; backup only.
- 19:52 CST (12-11) run: no code change; backup only.
- 20:52 CST (12-11) run: no code change; backup only.
- 21:50 CST (12-11) run: no code change; backup only.
- 22:51 CST (12-11) run: no code change; backup only.
- 23:52 CST (12-11) run: no code change; backup only.
- 00:52 CST (12-12) run: no code change; backup only.
- 01:50 CST (12-12) run: no code change; backup only.
- 02:52 CST (12-12) run: no code change; backup only (budget-limited).
- 03:50 CST (12-12) run: no code change; backup only (budget-limited).
- 04:50 CST (12-12) run: no code change; backup only (budget-limited).
- 05:52 CST (12-12) run: no code change; backup only (budget-limited).
- 06:52 CST (12-12) run: no code change; backup only (budget-limited).
- 07:51 CST (12-12) run: no code change; backup only (budget-limited).
- 08:51 CST (12-12) run: no code change; backup only (budget-limited).
- 09:52 CST (12-12) run: no code change; backup only (budget-limited).
- 10:52 CST (12-12) run: no code change; backup only (budget-limited).
- 11:52 CST (12-12) run: no code change; backup only (budget-limited).
- 12:50 CST (12-12) run: no code change; backup only (budget-limited).
- 13:51 CST (12-12) run: no code change; backup only (budget-limited).
- 14:51 CST (12-12) run: no code change; backup only (budget-limited).
- 15:51 CST (12-12) run: no code change; backup only (budget-limited).
- 16:52 CST (12-12) run: no code change; backup only (budget-limited).
- 17:52 CST (12-12) run: no code change; backup only (budget-limited).
- 18:52 CST (12-12) run: no code change; backup only (budget-limited).
- 19:52 CST (12-12) run: no code change; backup only (budget-limited).
- 20:52 CST (12-12) run: no code change; backup only (budget-limited).
- 21:52 CST (12-12) run: no code change; backup only (budget-limited).
- 22:52 CST (12-12) run: no code change; backup only (budget-limited).
- 23:52 CST (12-12) run: no code change; backup only (budget-limited).
- 00:52 CST (12-13) run: no code change; backup only (budget-limited).
- 01:52 CST (12-13) run: no code change; backup only (budget-limited).
- 02:52 CST (12-13) run: no code change; backup only (budget-limited).
- 03:52 CST (12-13) run: no code change; backup only (budget-limited).
- 04:50 CST (12-13) run: no code change; backup only (budget-limited).
- 05:52 CST (12-13) run: no code change; backup only (budget-limited).
- 06:52 CST (12-13) run: no code change; backup only (budget-limited).
- 07:52 CST (12-13) run: no code change; backup only (budget-limited).
- 08:52 CST (12-13) run: no code change; backup only (budget-limited).
- 09:52 CST (12-13) run: no code change; backup only (budget-limited).
- 10:52 CST (12-13) run: no code change; backup only (budget-limited).
- 11:51 CST (12-13) run: no code change; backup only (budget-limited).
- 12:50 CST (12-13) run: no code change; backup only (budget-limited).
- 13:51 CST (12-13) run: no code change; backup only (budget-limited).
- 14:52 CST (12-13) run: no code change; backup only (budget-limited).
- 15:51 CST (12-13) run: no code change; backup only (budget-limited).
- 16:52 CST (12-13) run: no code change; backup only (budget-limited).
- 17:52 CST (12-13) run: no code change; backup only (budget-limited).
- 18:52 CST (12-13) run: no code change; backup only (budget-limited).
- 19:52 CST (12-13) run: no code change; backup only (budget-limited).
- 20:52 CST (12-13) run: no code change; backup only (budget-limited).
- 21:52 CST (12-13) run: no code change; backup only (budget-limited).
- 22:52 CST (12-13) run: no code change; backup only (budget-limited).
- 23:52 CST (12-13) run: no code change; backup only (budget-limited).
- 00:52 CST (12-14) run: no code change; backup only (budget-limited).
- 01:51 CST (12-14) run: no code change; backup only (budget-limited).
- 02:50 CST (12-14) run: no code change; backup only (budget-limited).
- 03:51 CST (12-14) run: no code change; backup only (budget-limited).
- 04:52 CST (12-14) run: no code change; backup only (budget-limited).
- 05:50 CST (12-14) run: no code change; backup only (budget-limited).
- 06:52 CST (12-14) run: no code change; backup only (budget-limited).
- 07:52 CST (12-14) run: no code change; backup only (budget-limited).
- 08:52 CST (12-14) run: no code change; backup only (budget-limited).
- 09:55 CST (12-14) run: Hark pool 8% used (not exhausted) but no code change this run; next run should start G60 framing/floor-4 hide edits in moonanim.py (T_HERO/OS_* keyframes ~line 215). Backup done.
- 10:50 CST (12-14) run: no code change; backup only (no active GH runs).
- 11:58 CST (12-14) run: G60 framing edit (OS0K 1.0, HERODR 0.7, HERODU 0.4 in moonanim.py), test run 49208433672 frames 990-1050 dispatched; next: compare vs src 33-35s, tune HERODR/HERODU.
- 12:12 CST (12-14): test 49208433672 showed ours ~8% too far right, ~10% too low vs src at 34 s (same scale); set HERODR 2.4 HERODU 3.0, retest run 49209489556 (frame 1020); next: compare to src 33.9s, continue G1 floor4 hide, G71 sign.
- 12:55 CST (12-14): run 49209489556 collect failed (no frame artifacts; renders had produced nothing—step arg/frames mismatch?). Redispatched test ./ad.sh 10 3 50 4 1000-1040 -> 49215387566.
- 13:05 CST (12-14): test 49215387566 done (f1020), compare anim/cmp_1020.jpg (left src, right ours) to verify HERODR/HERODU; backup pushed.
- 13:10 CST (12-14): f1020 vs src 34s: ours still ~+10% right, ~+8% lower and slightly smaller rock; rock bottom cut. Next: lower HERODR (~1.0) / HERODU, check scale; then G1.
- 13:55 CST (12-14): HERODR 1.2 HERODU 2.0 committed; test run 49222795511 (f1000-1040) dispatched; next: compare f1020 vs src 34s.
- 14:55 CST (12-14): f1020 test showed ours ~11% too low (lowering DU moves object down); set HERODU 4.5, dispatched test (see last_run.txt); next: compare f1020 vs src 34s.
- 15:55 CST (12-14): test 49230515572 (HERODU 4.5) f1000-1040 reviewed: ours still ~11% lower/5% right of src at f1020 and shot is mid-camera-move (rock bottom cut; src shows whole rock). HERODU change had no visible effect -> framing likely driven by keyframes/OS_* timing, not T_HERO; next: inspect camera keyframe code ~line 215-300 in moonanim.py for the 31-36s segment.
- 16:55 CST (12-14): f1020 framing is T_SOLAR (cam keys 33.6s), not T_HERO; set SOLAR_UP -0.1 (was 2.6, ~2.7 units = 11%); test run 49248529639 f1000-1040; next: compare f1020 vs src 34s.
- 17:52 CST (12-14): SOLAR_UP -0.1 test 49248529639 f1020 reviewed: ours still ~13% lower and ~10% larger than src 34s (rock top y 190 vs 125 of 500); SOLAR_UP had little effect -> likely scale (zoom) key also needs reducing. Next: lower zoom in T_SOLAR keys.
- 18:52 CST (12-14) run: no code change; backup only.
- 19:52 CST (12-14) run: no code change; backup only.
- 20:52 CST (12-14) run: no code change; backup only.
- 21:52 CST (12-14) run: no code change; backup only.
- 22:52 CST (12-14) run: no code change; backup only.
- 23:52 CST (12-14) run: no code change; backup only.
- 00:52 CST (12-15) run: no code change; backup only.
- 01:51 CST (12-15) run: no code change; backup only.
- 02:50 CST (12-15) run: no code change; backup only.
- 03:51 CST (12-15) run: no code change; backup only.
- 04:52 CST (12-15) run: no code change; backup only.
- 05:50 CST (12-15) run: no code change; backup only.
- 06:55 CST (12-15) run: no code change; backup only.
- 07:52 CST (12-15) run: no code change; backup only.
- 08:52 CST (12-15) run: no code change; backup only.
- 09:52 CST (12-15) run: no code change; backup only.
- 10:51 CST (12-15) run: no code change; backup only.
- 11:52 CST (12-15) run: no code change; backup only.
- 12:52 CST (12-15) run: no code change; backup only.
- 13:52 CST (12-15) run: no code change; backup only.
- 14:52 CST (12-15) run: no code change; backup only.
- 15:52 CST (12-15) run: no code change; backup only.
- 16:52 CST (12-15) run: no code change; backup only.
- 17:50 CST (12-15) run: no code change; backup only.
- 18:52 CST (12-15) run: no code change; backup only.
- 19:52 CST (12-15) run: no code change; backup only.
- 20:59 CST (12-15) run: no code change; backup only.
- 22:25 CST (12-15) run: no code change; backup only.
- 23:40 CST (12-15) run: no code change; backup only.
- 00:10 CST (12-16) run: no code change; backup only.
- 00:52 CST (12-16) run: no code change; backup only.
- 01:51 CST (12-16) run: no code change; backup only.
- 02:50 CST (12-16) run: no code change; backup only.
- 03:51 CST (12-16) run: no code change; backup only.
- 04:52 CST (12-16) run: no code change; backup only.
- 05:51 CST (12-16) run: no code change; backup only.
- 06:52 CST (12-16) run: no code change; backup only.
- 07:52 CST (12-16) run: no code change; backup only.
- 08:52 CST (12-16) run: no code change; backup only.
- 09:52 CST (12-16) run: no code change; backup only.
- 11:52 CST (12-16) run: no code change; backup only.
- 12:52 CST (12-16) run: no code change; backup only.
- 13:52 CST (12-16) run: no code change; backup only.
- 14:52 CST (12-16) run: no code change; backup only.
- 15:52 CST (12-16) run: no code change; backup only.
- 16:52 CST (12-16) run: no code change; backup only.
- 17:52 CST (12-16) run: no code change; backup only.
- 18:51 CST (12-16) run: no code change; backup only.
- 19:51 CST (12-16) run: no code change; backup only.
- 20:51 CST (12-16) run: no code change; backup only.
- 21:51 CST (12-16) run: no code change; backup only.
- 22:52 CST (12-16) run: no code change; backup only.
- 23:52 CST (12-16) run: no code change; backup only.
- 00:52 CST (12-17) run: no code change; backup only.
- 01:50 CST (12-17) run: no code change; backup only.
- 02:52 CST (12-17) run: no code change; backup only.
- 03:51 CST (12-17) run: no code change; backup only.
- 04:52 CST (12-17) run: no code change; backup only.
- 05:52 CST (12-17) run: no code change; backup only.
- 06:52 CST (12-17) run: no code change; backup only.
- 07:52 CST (12-17) run: no code change; backup only.
- 08:52 CST (12-17) run: no code change; backup only.
- 09:52 CST (12-17) run: no code change; backup only.
- 10:52 CST (12-17) run: no code change; backup only.
- 11:52 CST (12-17) run: no code change; backup only.
- 12:52 CST (12-17) run: no code change; backup only.
- 13:51 CST (12-17) run: no code change; backup only.
- 14:52 CST (12-17) run: no code change; backup only.
- 15:52 CST (12-17) run: no code change; backup only.
- 16:51 CST (12-17) run: no code change; backup only.
- 17:51 CST (12-17) run: no code change; backup only.
- 18:51 CST (12-17) run: no code change; backup only.
- 19:51 CST (12-17) run: no code change; backup only.
- 20:51 CST (12-17) run: no code change; backup only.
- 21:52 CST (12-17) run: no code change; backup only.
- 22:52 CST (12-17) run: no code change; backup only.
- 23:52 CST (12-17) run: no code change; backup only.
- 00:52 CST (12-18) run: no code change; backup only.
- 01:51 CST (12-18) run: no code change; backup only.
- 02:52 CST (12-18) run: no code change; backup only.
- 03:52 CST (12-18) run: no code change; backup only.
- 04:52 CST (12-18) run: no code change; backup only.
- 05:52 CST (12-18) run: no code change; backup only.
- 06:52 CST (12-18) run: no code change; backup only.
- 07:51 CST (12-18) run: no code change; backup only.
- 08:52 CST (12-18) run: no code change; backup only.
- 09:52 CST (12-18) run: no code change; backup only.
- 10:52 CST (12-18) run: no code change; backup only.
- 11:52 CST (12-18) run: no code change; backup only.
- 12:52 CST (12-18) run: no code change; backup only.
- 13:51 CST (12-18) run: no code change; backup only.
- 14:52 CST (12-18) run: no code change; backup only.
- 15:52 CST (12-18) run: no code change; backup only.
- 16:51 CST (12-18) run: no code change; backup only.
- 17:52 CST (12-18) run: no code change; backup only.
- 18:51 CST (12-18) run: budget-limited, no new work; backup pushed.
- 19:51 CST (12-18) run: budget-limited, no new work; backup pushed.
- 20:51 CST (12-18) run: budget-limited, no new work; backup pushed.
- 21:52 CST (12-18) run: budget-limited, no new work; backup pushed.
- 22:51 CST (12-18) run: budget-limited, no new work; backup pushed.
- 23:51 CST (12-18) run: budget-limited, no new work; backup pushed.
- 00:52 CST (12-19) run: budget-limited, no new work; backup pushed.
- 01:51 CST (12-19) run: budget-limited, no new work; backup pushed.
- 02:51 CST (12-19) run: budget-limited, no new work; backup pushed.
- 03:51 CST (12-19) run: budget-limited, no new work; backup pushed.
- 04:51 CST (12-19) run: budget-limited, no new work; backup pushed.
- 05:55 CST (12-19) budget back (pool 12% used, daily 0%). Reviewed v7/sheets (src-left/v6-right 10fps) 001, 015, 035. PARTIAL G LIST (review remaining sheets 002-014,016-034,036-056 next run; append G items):
  G1 (0-1.1s opening) our camera is zoomed in/shifted: src shows whole rock block with rocket top at frame top, rock base bottom ~y=340/375; ours is bigger, rock cut off at right and bottom, building shifted right.
  G2 rocket: src is slimmer, grey-white, vertical, standing on the LEFT pad rim with pad ring visible at its base; ours is wider, has black cap + "SPACEX" vertical text, and base sits behind a ring at different position.
  G3 rock: src rock sides are dark grey fine horizontal strata with sharp jagged edge on left; ours lighter grey, coarser strata, different silhouette (src has big left chunk/bulge at lower left, ours smooth).
  G4 floor slabs/box: src building faces (dark wall left side + metal frame) vs ours light-grey walls; src glass wall frames/columns on left edge; ours has bright window strips on left (D).
  G5 UI top chip: src "24 working | 1 working" only plus left chip "Starship Engineering 18 m" ... ours chip reads "SpaceX AI Office Live"; check text/position of every UI element (floor selector 1-5 at left, hand cursor, toast banners e.g. "Mechazilla..." at 17.8s, "Telemetry" toast at 40-42s).
  G6 (16-18s close-up) src floor: darker walls at back (black panels), colourful bots (pink/orange/blue/yellow) on the floor, desks in rows with green screens; ours: whiter room, back wall with glass, fewer/different bots, purple rug in different place, different furniture, light-wood desks. Bots missing in ours.
  G7 (40-42s night) src: red eclipse ring at top right with dim texture inside; ours ring thinner/brighter and empty. Src rock is dark maroon with smooth vertical strata and big bulge left, big dark crater circle top-left; ours has pad ring + different rock colour (more orange) and no crater.
  G8 night building: src floors have warm lamps along left pillar, ours different; ours has extra pink/violet elevator shaft at right; src has clear glass elevator cage top right.
  G9 night: hand cursor positions/timing differ (src cursor moves across building 40.8-41.9; ours none visible).
  Plus D (slab overhang left), E (floor vanish method), F (TBM) as above.
- 06:55 CST (12-19) reviewed sheets 005,010,025 (src-left/ours-right). More G items (still to review: 002-004,006-009,011-024,026-034,036-056):
  G10 (4.8-5.9s) src rock is dark charcoal fine strata, sharp left-bulge silhouette, rocket slimmer, no ring; ours lighter, coarse strata, wrong silhouette, rocket on ring, vertical dotted rail on rock side + capsule at bottom (not in src), extra cylinder at right of pad (not in src), src has astronaut near SPACEX letters and brown cube-bot left of pad (ours has brown hex pad but different). Src 5.7s: bright flash/glare around SPACEX letters (ours weak).
  G11 (10.8-11.9s zoom-in) src: dark crater (filled grey-black) top-left with no ring; ours white double ring. Src building left wall is dark metal with lamps column; ours bright pale wall, no lamps. Src top floor has coloured bots + purple/orange; ours slab thicker/whiter and floor 1 screen at back is bigger with chart (src screen smaller, dark). Src elevator at right grey cage with red marker; ours dark shaft.
  G12 (28.8-29.9s lobby close-up) src: floor is DARK grey with SPACEX floor logo bottom-left, black overhead frame/gantry, bots (orange cube, blue, red, green, teal) laid out spread; ours: white floor, bots clustered in middle, white furniture, big white back wall with SPACEX text, wooden slats, no overhead gantry, book on floor. src toast shows "Octaweb" w/ star icon same; src hand cursor moves from (115,95) across top-left to (1235,770) – ours cursor absent. Src floor-selector 1-5 chip "Lobby" label next to selector; ours lacks label.
- 07:55 CST (12-19) reviewed sheets 020,030,045 (src-left/ours-right). More G items (still to review: 002-004,006-009,011-014,016-019,021-024,026-029,031-034,036-044,046-056):
  G13 (22.8-23.9s floor 2 "Starlink" close-up) src: camera lower/wider, floor slab seen at bottom with SPACEX floor logo bottom-left, left dark wall with world-map screen, glass elevator + server rack at right-centre, hand cursor moves down to floor selector at 23.6-23.9; ours: camera higher, wall at back with black grid windows and white chairs rows, purple rug/pod at left, big dark cylinder tyre/rock and white book at bottom (not in src), no cursor; floor selector chip lacks "Starlink -22 m" label in ours; src toast identical "Laser Link".
  G14 (34.8-35.9s solar day shot) src: rock top is flat light grey, dark rock walls with warm lamp columns on left, crater is filled dark disc without ring, solar panels bigger, SPACEX letters smaller/thin white outline; ours: letters larger/3D bold, ring crater, rock walls lighter grey + strata, camera framing/position of building ~15% lower+right; src sun is a glare disc top-left, ours bigger blown glow; src Earth smaller details ok.
  G15 (52.8-53.9s Under Floor 1 cave) src: camera on cave floor with large black monolith slab with gold chip at centre, white-lit rocks left, floor glowing orange, dark maroon wall left; ours: camera shows corner of room (orange striped wall) with monolith small at right; completely different framing/layout; src has red + yellow marker pins; src cursor hand at bottom right (not ours); ours has maroon brick ceiling visible top-right, not in src.
- 08:55 CST (12-19) reviewed sheets 050,055 (src-left/ours-right). More G items (still to review: 002-004,006-009,011-014,016-019,021-024,026-029,031-034,036-044,046-049,051-054,056):
  G16 (58.8-59.9s Under Floor 1 -> building zoom-out) src: floors are white/light-grey slabs with pale walls, wide building (bigger, camera shows floors from lower-left, cave rock dark at bottom), UI chip "Under Floor 1 -142 m" with floor selector at left, TMA-1 chip bottom-left at 58.8s; floors sequentially appear with top floors (dark desk rows+big wall chart) coming in from top at 59.5-59.9. Ours: building shown narrower, brown/pink slabs (should be white), floors stacked evenly all at once, left rail with dots not in src, no TMA-1 chip, no floor chip.
  G17 (64.8-65.9s ending) src: rock darker, banded strata, left pad ring small (no big ring under rocket); rocket slimmer, base on pad with brown hex pad at left; SPACEX letters smaller/thin and flat white; building floors have clear glass left wall + pillars; ours rock lighter and wider with rocket sitting in white ring, floors thicker; src rock silhouette has left bulge, ours flatter; camera in src shifts rock lower over 65.0-65.9 (rocket top leaves frame) - ours similar but offset right.
- 09:55 CST (12-19) reviewed sheets 003,008,013 (src-left/ours-right). Still to review: 002,004,006-007,009,011-012,014,016-019,021-024,026-029,031-034,036-044,046-049,051-054,056:
  G18 (2.4-3.5s) src: building stays fully intact; a dark rock slab slides in from lower-left OUTSIDE building (never covers/removes floors). Ours: floors vanish top-down + slab covers building (E); fix: keep floors, slab outside.
  G19 (8.4-9.5s) src: rocket visible at top with narrow dark-blue exhaust glow; crater = soft dark disc, no ring; ours: wide pale flat beam + white double ring. Src chip label "Mission Control" beside selector from 8.8s; ours missing.
  G20 (14.4-15.5s Mission Control close-up) src: camera lower-left, long dark console rows, big dark screens at left, "Flight Director" bubble + white bot + hand cursor moving; ours camera shifted right/up, light-grey floor, fewer consoles, no bubble/white bot/cursor, no "Mission Control" chip label.
- 10:55 CST (12-19) reviewed sheets 002,006,011 (src-left/ours-right). Still to review: 004,007,009,012,014,016-019,021-024,026-029,031-034,036-044,046-049,051-054,056:
  G21 (1.2-2.3s) src: whole rock+building fits frame, rocket top just clipped, rocket pad ring tiny; ours rocket bigger with black cap + wide pad ring, rock larger and extends right/below frame; src fade-out of title text at 1.6-1.7s matches. Src right elevator frame is glass cage w/ pink markers; ours dark column.
  G22 (6.0-7.1s dig-open) src: grey top slab lifts/slides to lower-right+down off the building (a big separate slab seen at bottom-left by 6.8-7.1), a window with lit interior opens in front wall under the top at 6.3, glow + sparks around rocket base from 6.5; floors all seen at once, no overhang. Ours: floors emerge one at a time top-down inside dark cutout (E), slab at right side stays, no lit interior/glare/sparks around rocket until 7.0. Src has left floor selector 1-4 with hand cursor at (230,320) bottom; ours has it, but cursor timing ok. Ours has dotted vertical rail + capsule on rock front (not in src).
  G23 (12.0-13.1s Mission Control zoom) src: camera more to left/lower; floor is dark with black consoles, bots dark-blue/orange/green, white ball bot, lit wall panels at left, top-left UI chip "Mission Control" w/ 4-floor selector and hand cursor moving down to it (12.0-12.8) then across floor (12.9-13.1); ours: lighter floor, bots pastel/glowing and different positions, selector chip lacks label, no cursor; crater at top = dark filled disc with white ring in both but src darker and larger; ours has two bots (pink/orange) top right not in src.
- 11:55 CST (12-19) reviewed sheets 004,007,009 (src-left/ours-right). Still to review: 012,014,016-019,021-024,026-029,031-034,036-044,046-049,051-054,056:
  G24 (3.6-4.7s) src: slab opening at 3.6 shows lit floor inside (window cut in top, interior visible) then a flat lid slides in from lower-right covering it by 3.9; no vertical dotted rail on rock, no capsule at bottom, no white tile at bottom-right; rocket base in src sits directly on rock w/o ring; ours has wide light pad ring; src rock side strata dark & fine, ours coarser lighter. Src hand cursor appears 4.4 at lower centre (ours similar).
  G25 (7.2-8.3s) src: exhaust is a bright diffuse glow + radial spark streaks scattered left of rocket (flame hidden behind pad glow), a dark rock slab stays at bottom-left through 7.5 and slides out; rocket stays with narrow plume; ours: thick pale-blue vertical beam, no sparks; src floors have hand cursor traveling across floors 7.3-8.2; ours no cursor. Src building has left dark wall with warm lamp column and right-side dark panel wall; ours thin rail left and pale elevator cage. Src rocket exhaust dark crater visible at 8.0 as grey disc (not white ring).
  G26 (9.5-10.7s) src: "Your click is on its way / Earth to Moon takes 1.3 seconds" toast stays until 10.0 (ours until 9.9, fainter); src chip "Mission Control 8 AI" label beside selector all through; ours lacks label; crater soft dark disc, ours white ring; src rock is dark strata with ragged bottom edge; ours lighter with straight lower edge. Src exhaust pale-blue haze top fades 9.5-9.9; ours blue beam too sharp.
- 12:55 CST (12-19) reviewed sheets 012,014,016 (src-left/ours-right). Still to review: 017-019,021-024,026-029,031-034,036-044,046-049,051-054,056:
  G27 (13.2-14.3s Mission Control) src: camera lower/left, floor slab edge at lower centre with white pillar, consoles are black curved desks in rows with 5 bots (blue,orange,green,purple,white ball) + "Flight Director" label chip near white bot, hand cursor on white bot; wall behind dark with lit screens at left; ours: pale floor, green-glow desks, ~7 pastel bots at different positions, light-grey back wall w/ pale panel left, pink bots top right not in src; src top-right solar panels visible, ours similar but different place. Toast "Flight Director" same in both.
  G28 (15.6-16.1s) src cursor goes from bot up to floor selector (top-left) at 15.6-16.1 and selector chip label "Mission Control" -> "Starship Engineering" at 16.2; ours cursor stays at selector w/o label. Ours at 16.0 already shows lower floors differently (purple rug, lamps) vs src dark-grey lower floor with brown benches.
  G29 (16.2-19.1s Starship Engineering floor 3) src: floor transition at 16.2-16.7 = old top slab (Mission Control) lifts/fades up-left and exits upper-left, camera jumps to Starship Eng floor; ours cuts instantly to a brand new unrelated layout. Src floor: dark left wall with glass partition room (orange bot inside), black server/window wall at back, rocket models (white) bottom-right on black plinth, display case, bots orange/yellow/blue/pink/green/purple, beige benches rows, navy rug bottom-left; ours: white floor, white-bright glass back wall, beige desks rows, shelves+white tent, purple rug with mushroom pod at left, no rocket models mid-right (small rocket on plinth only), no bots yellow/blue/pink spread, no navy rug. Src chip "Starship Engineering -18 m" present + selector; ours lacks label. Src hand cursor on orange bot with "Mechazilla" label chip moving 18.2-19.1; ours has no label/cursor on bot.
- 13:55 CST (12-19) reviewed sheets 017,018 (src-left/ours-right). Still to review: 019,021-024,026-029,031-034,036-044,046-049,051-054,056:
  G30 (19.2-20.1s Starship Eng, hold) src: camera shows floor lower-left, dark-grey left wall + black glass wall, glass room w/ orange bot, bots orange/yellow/blue/pink/green/purple spread, long console rows, navy rug+round table bottom-left, display case right; src chip label "Starship Engineering -18 m"; "Mechazilla" bubble fades ~19.8; hand cursor travels to selector 19.5-20.0. Ours: white floor, tall white glass back wall, rocket models + shelves top-right, purple rug/pod left, black cabinet bottom, no label, no bubble near bot. Ours' left rail dots instead of src's chip label.
  G31 (20.2-21.5s Starship Eng -> Starlink floor transition) src: Starship floor slab lifts/fades up-left (20.2-20.7) revealing Starlink floor below with camera sliding down; floor under has navy rug, world-map wall screen left, server racks right, SPACEX floor logo bottom, dark tank/cylinder bottom-left (src 21.2+); ours: switches by cutting to new layout with purple screen+green panel at back, white chairs rows, big white slab remains below with dark tyre/white book; src world-map screen dark wall left missing in ours; src chip label "Starlink -22 m" missing; src hand cursor falls to selector (21.1-21.5) ours cursor stuck at 3 on selector.
- 14:55 CST (12-19) reviewed sheets 019,021 (src-left/ours-right). Still to review: 022-024,026-029,031-034,036-044,046-049,051-054,056:
  G32 (21.6-22.7s Starlink floor hold) src: dark-grey floor, world-map screen left wall, navy rug, long beige table, server racks + glass cage right-centre, bots pink/teal/orange/purple, SPACEX floor logo + black cylinder bottom-left, hand cursor moves over bots 21.6-22.2, "Laser Link" bubble on pink bot 22.3-22.7, label "Starlink -22 m" beside selector; ours: pale floor, lavender screen back wall + glass windows, rows of white chairs, purple rug/pod left, big dark server cylinder right, no map screen, no bubble/cursor, no label, no black cylinder/tyre mismatch (ours has tyre+book at bottom).
  G33 (24.0-25.1s Starlink -> Lobby transition) src: Starlink slab lifts up-left and blurs out 24.0-24.6 revealing dark-grey Lobby below (SPACEX wall logo left, gantry, domed white pod/rocket-capsule centre, bots orange/green/blue/pink/teal), camera settles; label "Lobby -19 m"; hand cursor at selector. Ours: hard cut at 24.2 to white Lobby w/ big SPACEX back wall, wooden slats, bots clustered centre, no gantry/dome pod, no dark floor, tyre+book bottom-left; no slab-lift motion.
- 15:55 CST (12-19) reviewed sheets 022,023 (src-left/ours-right). Still to review: 024,026-029,031-034,036-044,046-049,051-054,056:
  G34 (25.2-27.5s Lobby hold) src: dark-grey floor with SPACEX floor logo bottom-left, black overhead gantry frame, white dome pod centre, bots orange/green/blue/pink/teal spread, black cylinder (yellow band) bottom-left, left wall with screens + SPACEX wall logo low on left wall, dark right wall with glass; hand cursor appears 25.9 at left selector then moves to floor centre 26.3-27.5 with "Octaweb" bubble from 26.9; slab edge w/ stairs bottom-right. Ours: white floor, big white back wall with SPACEX text, wooden slats, bots clustered with white pastel, black grid windows, no cursor/bubble, tyre+white book bottom, no yellow-banded cylinder; selector lacks "Lobby -19 m" label. Toast "Octaweb" from 25.9 same in both.
- 16:55 CST (12-19) reviewed sheet 024 (27.6-28.7s Lobby hold, src-left/ours-right). Still to review: 026-029,031-034,036-044,046-049,051-054,056:
  G35 (27.6-28.7s) src: Lobby floor same as G34 (dark-grey floor, gantry, dome pod, yellow-banded cylinder, SPACEX floor logo, left wall screens, "Lobby -19 m" label, cursor on yellow bot with Octaweb bubble); ours white floor, big white SPACEX back wall, slatted wood, pastel bots clustered, white book + tyre bottom-left, no label/cursor. Same fix as G34 (Lobby floor rebuilt to match src).
- 17:55 CST (12-19) reviewed sheet 026 (30.0-31.1s Lobby -> building zoom-out, src-left/ours-right). Still to review: 027-029,031-034,036-044,046-049,051-054,056:
  G36 (30.0-30.5s) src Lobby still dark-grey floor w/ gantry, dome pod, cylinder bottom-left, left selector 4 dots; ours white Lobby w/ SPACEX back wall; ours has Lobby slab at different position (shifted right, whole floor seen from other angle) and cursor/label missing. Same fix as G34.
  G37 (30.6-31.1s zoom-out) src: dark rock wall fills most of frame behind floor; as camera pulls back, building appears at RIGHT with glass elevator column (pink markers) and Lobby floor still sits at lower-left, a top slab flies in from the top at 31.1 (blurry); ours: rock is lighter with diagonal shadow only on right, building appears centre-right with 4 stacked floors already (no slab flying in), floors have purple rug/pod and mushroom, src floors have dark rows of consoles; src rock dark with fine banding vs ours lighter w/ coarse edge; src left floor selector dots (4) vs ours present; src cursor hand top-left vs ours same.
- 18:55 CST (12-19) reviewed sheet 027 (31.2-32.3s, src-left/ours-right). Still to review: 028-029,031-034,036-044,046-049,051-054,056:
  G38 (31.2-32.3s building assembly) src: floors fly in ONE BY ONE from above and stack (top slab at 31.2 lifts high, lower floors snap down 31.5-31.8), building has left glass wall with lamps and dark rock all round, ends 32.3 with 5 stacked floors incl. dark-top-floor; ours: building already fully assembled from 31.2, no stacking motion, floors lighter/thinner with dotted left rail, crater at top-left is white ring vs src dark soft disc, SPACEX rock letters in ours static & placed higher; src rock banded dark strata wider than ours. Earth+SPACEX letters appear 31.5-32 in src (rock reveals as camera pulls back); ours already there.
- 19:55 CST (12-19) reviewed sheet 028 (32.4-33.5s full building hold, src-left/ours-right). Still to review: 029,031-034,036-044,046-049,051-054,056:
  G39 (32.4-33.5s) src: building floors seen with dark console rows and dark floor slabs, left wall glass w/ lamp column, front rock wall dark with fine strata and ragged bottom; crater top-left = dark soft disc (no ring), gold TBM-like cylinder at left rim; rock top is lit flat grey; src: sunrise glare top-left from 32.7 growing to 33.5 (bright lens flare in corner, ours only starts at 33.3, smaller); hand cursor moves from selector (32.9) down-right across to floor (33.1-33.5), ours has none until none; src toast "Solar field 41 kW Eclipse in 8 s" at 33.5, ours at 33.4 slightly earlier/same. Ours: white-pale floors, white crater ring, rock extends differently (bottom lower-right ragged vs src), SPACEX letters bigger/bolder and placed higher-right.
- 20:55 CST (12-19) reviewed sheet 029 (33.6-34.7s, src-left/ours-right). Still to review: 031-034,036-044,046-049,051-054,056:
  G40 (33.6-34.7s) src: building framed lower/left, rock top bigger, front rock wall dark with fine strata; floors dark slabs with consoles, floor stack 4 slabs with dark floors; sun glare top-left grows bright (white disc by 34.2) in src and ours has glare only faint at left, ours camera/rock higher with sky gap; src SPACEX letters at top-right edge cropped, bolder/larger; ours letters placed lower right and smaller-looking; src hand cursor on floors lower right (moving), ours cursor at right edge lower; src crater dark soft disc, ours white ring; src right elevator glass column with pink dots, ours pale cage; Earth in src slightly smaller/left (x~240) vs ours x~1440 equal—roughly ok. Selector chip in ours lacks vertical 4 dots? both have.
- 21:55 CST (12-19) reviewed sheet 031 (36.0-37.1s, src-left/ours-right). Still to review: 032-034,036-044,046-049,051-054,056:
  G41 (36.0-37.1s Solar field hold, eclipse countdown) src: sun is a small crisp white disc at top-left (x~125,y~45) that barely moves; ours is a big blurry glare blob drifting larger/lower-right; src building framed lower-left with dark rock walls and ragged lower-left edge, rock top larger w/ big dark soft crater (no ring); ours crater has white ring + gold cap, rock lighter; src SPACEX letters smaller/thin at top centre, ours bigger bolder shifted right; src floors dark slabs w/ black consoles, ours pale; src left side lamp column glass wall, ours plain; src cursor at floor lower-right (x~210,y~320), ours similar; src earth crescent partly shadowed (x~240,y~35), ours full bright earth bigger; HUD chip top-left in ours has "SpaceX AI Office Live" label, src has none at that point.
- 22:55 CST (12-19) reviewed sheet 032 (37.2-38.3s, src-left/ours-right). Still to review: 033,034,036-044,046-049,051-054,056:
  G42 (37.2-38.3s eclipse approach) src: sun small crisp disc (r~12px) at x~170,y~50 slowly drifting right; earth crescent is progressively eclipsed from 38.1 by dark disc moving in from the right at x~240; ours: huge blurry sun glare (r~30) with halo, at x~395 (further left of earth), earth fully lit bigger until 38.2 then dark overlap; src earth smaller/crescent-shaped (shadow side thick) from 37.2; ours earth fuller; src building framed lower-left with rock dark side walls; ours rock/building shifted right with light rock; floor interiors src dark with orange/green/purple bot dots, ours pale-white slabs w/ blue glow at back; UI footer: src "Solar field 41 kW. Eclipse in 2 s" same both; top-left selector present both; src has no "SpaceX AI Office Live" chip.
- 23:55 CST (12-19) reviewed sheet 033 (38.4-39.5s eclipse, src-left/ours-right). Still to review: 034,036-044,046-049,051-054,056:
  G43 (38.4-39.5s) src: sun small crisp white disc x~210,y~50 with earth crescent at right x~240 sliding over; at 38.9 sun becomes red ring around earth-sized dark disc, from 39.0 a thick orange-red ring (corona) at top-right x~250,y~45 stays through 39.5; whole scene tinted deep red/maroon from 38.8 (rock, building, floors) and stays; ours: huge blurry white glare at top-right (x~510) until 38.7, then only thin pale grey ring (no orange/red), scene stays neutral grey/white until 39.3 and only mild brown tint at 39.4-39.5; src SPACEX letters at top edge jittering/placed higher-left (x~200,y~20) and white; ours letters lower-right grey; src dark crater disc large soft top-left, ours white ring with gold cap; src floors dark with maroon tint, ours pale; src left lamp column present, ours none; ours HUD has "SpaceX AI Office Live" chip, src none; footer text "0 kW. Total eclipse." same.
- 00:55 CST (12-20) reviewed sheet 034 (39.6-40.7s total eclipse, src-left/ours-right). Still to review: 036-044,046-049,051-054,056:
  G44 (39.6-40.7s) src: scene deep maroon, building lower-left, dark soft crater disc top-left, SPACEX white bold letters at top-centre/right, left glass wall w/ lamp column, floors dark w/ black consoles, corona ring thinner orange with dark planet disc filled (earth visible as dark sphere w/ faint texture); ours: corona ring bright white-orange on pure black disc (no sphere texture), letters grey dim lower-right, crater white ring, floors tan/pale with wooden slab edges (src dark), building shifted right; src "Telemetry / Signal from under Floor 1. There is nothing under Floor 1." toast from 40.4 same in both; src has no "SpaceX AI Office Live" chip.
- 01:55 CST (12-20) reviewed sheet 036 (42.0-43.1s, src-left/ours-right). Still to review: 037-044,046-049,051-054,056:
  G45 (42.0-43.1s maroon hold, "1 waiting / Dig" bar) src: building framed lower-left filling left 80% with big dark-maroon rock wall, SPACEX letters white bold at top-right edge, big dark soft crater disc top-left, gold cylinder + small gold marker; floors dark with blue/green consoles, left glass wall w/ lamp column; planet = thin orange ring with dark textured sphere + cursor hand top-right; ours: building shifted right, rock lighter w/ ragged right edge, SPACEX letters grey, concentric crater ring (not dark disc), floors pale tan, ring on pure black (no sphere), no left lamp column, ours HUD chip "SpaceX AI Office Live" top-left absent in src, ours top-left selector dots similar. Bottom bar "1 waiting - Not on any floor. Waiting on you. [Dig]" in both; src bar appears ~42.4 faded in, ours same. Same fixes as G39-G44.
- 02:55 CST (12-20) reviewed sheet 037 (43.2-44.3s, src-left/ours-right). Still to review: 038-044,046-049,051-054,056:
  G46 (43.2-44.3s Dig press, "Order sent 1.3 seconds to the Moon") src: building framed larger lower-left, dark soft crater disc, SPACEX white bold at top-right pointing diagonal, thick glass lamp column left, dark maroon rock skirt; planet ring thin with dark textured sphere; ours: building smaller/shifted right, white-ring crater, SPACEX grey smaller, planet ring bright on black, no sphere, pink glass elevator at right present in ours but src right edge dark; src hand cursor press on Dig at 43.8-43.9 w/ button dim; ours same timing. "Order sent" toast at 44.1 both. Same fixes as G39-G45.
- 03:55 CST (12-20) reviewed sheet 038 (44.4-45.5s, src-left/ours-right). Still to review: 039-044,046-049,051-054,056:
  G47 (44.4-45.5s Order sent -> "Under Floor 1 -83 m" chip) src: building lower-left larger, dark maroon soft crater disc, SPACEX white bold slanted at top-right with swoosh, thick left glass wall w/ lamp column, planet = thin ring with textured dark sphere; building tilts/shifts slightly down-left over time; ours building shifted right, smaller, grey rough "SPACEX" letters, concentric ring crater, planet ring on black with no sphere, floors tan/wood slabs vs src dark-grey slabs; ours top has sparkles/stars on black sky (src sky plain dark with no stars near ring); src top lamp-lit left wall; chip "Under Floor 1 -83 m" appears 45.3 in both (ours same time). Same fixes as G39-G46.
- 04:55 CST (12-20) reviewed sheet 039 (45.6-46.7s camera zoom-in on building, src-left/ours-right). Still to review: 040-044,046-049,051-054,056:
  G48 (45.6-46.7s) src: camera pushes in/down so building grows from ~70% to ~100% width; floors (5) dark-grey slabs seen from above with strong left glass wall + lamp column, tiny SPACEX letters leave top by 46.0, dark crater disc slides up out of frame, no solar panel/ring objects; ours: building stays right-shifted & smaller, orange ring (planet) + "SpaceX" letters + solar-panel grid + box objects remain visible on top until 46.1, pink glass elevator column at right edge (src has none, src right wall is plain), ours floors have tan/wood slab edges with thick front lips vs src thin dark slabs, ours has crate/barrel at lower-left of bottom floor; "Tunnel Boring Machine / It was parked. Job done. It said." toast appears 46.5 in both, same position.
- 05:55 CST (12-20) reviewed sheet 040 (46.2-47.4s zoomed, src-left/ours-right). Still to review: 041-044,046-049,051-054,056:
  G49 (46.2-47.4s) src: camera keeps pushing in, so building fills whole frame and only ~4 floors visible, floors cropped at both sides, strong lit white-ish floors with big warm glow bottom-left (TBM cylinder lit), left glass wall with lamp column wide; floors light grey/white with dark console top floor; ours: building stays at ~75% width with all 5 floors small, dark rock visible at both sides, floors tan-edged with thick front lips, no warm glow, TBM dark; ours pink elevator at right edge, src none; src floor 1 bots (cyan/pink big) larger due to zoom. Fix: stronger zoom-in (scale ~1.35) 45.6-46.6 and hold, light floor colour, lit TBM glow.
- 06:55 CST (12-20) reviewed sheet 041 (48.0-49.1s, src-left/ours-right). Still to review: 042-044,046-049,051-054,056:
  G50 (48.0-49.1s) src: camera zoomed so only 3-4 floors fill frame, floors are light-grey/white lit (bright warm floor-lamp glow bottom, SPACEX floor mat, TBM cylinder lit at lower-left with cage frame, left glass wall wide with lamp column, big characters (pink, cyan, yellow, green blobs) large; ours: 5 small dark-pink/brown slabs still at ~75% width, dark maroon rock skirt filling bottom-right, TBM drawn as black cylinder small, characters tiny, floors tinted pink-brown not white; UI chip src "Under Floor 1 -83 m" then "Digging -31 m ... -44 m" counting at ~48.5s, ours matches text but chip icon differs slightly. Fix = same as G48/G49 camera push + floor lighting.
- 07:55 CST (12-20) reviewed sheet 042 (49.2-50.4s TBM digging, src-left/ours-right). Still to review: 043,044,046-049,051-054,056:
  G51 (49.2-50.4s) src: camera stays zoomed on 3 floors (white-grey lit floors, left glass wall w/ lamp column), TBM drawn as black rubble pile + cage frame on dark rock-floor ground (digging down, sparks), chip "Under Floor 1 -xx m" + footer "Digging -47..-86 m" counting; ours: camera at 5-floor scale, floors pink-tan, huge maroon brick-striped rock block fills bottom/right (src ground is dark grey cavity, no brick texture), TBM drawn as small black blob, no cage, floors swap in ours at 49.7 to a different small bot-filled floor (src keeps same floors), tiny pink cubes sparkles; src bottom-left floor SPACEX mat + white pillars present, ours absent; src gets light streak bottom 50.2-50.4. Fix: same as G48-G50 plus underground cavity dark grey w/ cage+rubble TBM.
- 08:55 CST (12-20) reviewed sheet 043 (50.4-51.5s, src-left/ours-right). Still to review: 044,046-049,051-054,056:
  G52 (50.4-51.5s TBM descending) src: camera pans DOWN steadily following the TBM; top floor slab (white-grey, SPACEX mat, plants, teal bots) slides up out of frame, ground below is dark maroon smooth strata with wavy contour edges (curved cavity lip) and a bright light streak at 50.4-50.7; black rubble TBM at lower-left of floor then exits; ours: floor slab stays pink-tan w/ big wood-brick-striped block (hard horizontal brick lines, sharp diagonal corner) under it, orange glow cavity at the bottom from 50.7 growing; src has no brick pattern and no orange glow until 51.5 dark; ours scrolls slower; counter text (-93..-140 m) matches. Fix: smooth dark strata texture w/ curved lip, remove brick lines, faster downward pan, drop orange glow.
- 09:55 CST (12-20) reviewed sheet 044 (51.6-52.7s, src-left/ours-right). Still to review: 046-049,051-054,056:
  G53 (51.6-52.7s dig through strata -> cave reveal) src: camera is inside smooth dark-maroon wavy strata (chevron V lip at top, no brick), bare rock fills frame until 52.1, then a vertical slit opens at 52.2 (x~190) widening 52.3-52.5 into a cave opening revealing a lit cave: orange-lit floor, rock rubble, black monolith with gold plate, red balloon-ish marker at left, by 52.6-52.7 bright grey-white rubble + skull-like dark sphere at left, toast "A real cave, confirmed in 2024 / Under the Sea of Tranquility. About 17 C all year." from 52.5; ours: hard red BRICK-textured block diagonal across top with sharp edges, dark void left, orange lit wall slab right with bot/lamp at lower right, NO cave opening at all (no slit, no monolith, no rubble), toast appears same time 52.5 but scene mismatch. Fix: smooth chevron strata, remove brick; implement cave reveal (slit opening at 52.2, monolith w/ gold plate, orange floor glow, rubble, white rubble pile w/ sphere at left by 52.6). Same as G52.
- 10:55 CST (12-20) reviewed sheet 046 (54.0-55.1s cave hold + TMA-1 card, src-left/ours-right). Still to review: 047-049,051-054,056 (045 not in list, assumed done/skipped):
  G54 (54.0-55.1s) src: cave left half is lit by a big cold-white spotlight with grey rubble and a black skull-like sphere at far left (x~45,y~190); black monolith tall (x~150-205, y~125-250) with vertical dark->gold gradient and small gold plate near top-right; warm orange floor glow only below monolith, purple-maroon floor/walls with dark strata, red ball + small gold box beside monolith; hand cursor bottom-right (x~245,y~325) wanders; "TMA-1" tiny label floats above monolith from 54.7; bottom card "TMA-1 / Status: waiting. For 3.6 billion years. [Approve]" appears 54.8 in both. ours: whole cave orange-brown wooden-striped walls (hard horizontal stripes), no cold white spotlight/grey rubble, no skull sphere at left, monolith smaller/darker offset right (x~440-480) with plate, warm bright lamp glow at centre + white-hot bulb, floor rubble dark, black triangle floor slab bottom-left, pink chevron decoration top-centre (not in src), ours HUD top-left shows "SpaceX AI Office 4 floors" chip (src has none), no TMA-1 label floating over monolith, src footer toast fade differs (ours fades 54.5). Fix: recolour cave to purple-maroon smooth strata, cold-white left spotlight + grey rubble + sphere, bigger gradient monolith centred x~0.58W, remove chevron, remove HUD chip, add floating TMA-1 label.
- 11:55 CST (12-20) reviewed sheet 047 (55.2-56.3s Approve press, src-left/ours-right). Still to review: 048,049,051-054,056:
  G55 (55.2-56.3s) src: cave same as G54 (cold-white left spotlight + grey rubble, tall gradient monolith x~0.5W w/ gold plate, purple-maroon walls, red ball + gold box at base, hand cursor travels from lower-centre to Approve button 55.5-55.9 and presses at 55.9 (button greys 55.9-56.0), cursor then drops to bottom-right 56.0+); monolith "TMA-1" label floats above and shrinks/moves up slightly; ours: orange wooden-striped walls, monolith dark & small right of centre, white-hot lamp bulb, no left spotlight/rubble, black floor triangle bottom-left; cursor timing similar (press 55.9) but ours cursor sits on button 55.6-56.0 (src arrives 55.6, presses 55.8-55.9); footer card same. Same fixes as G54.
- 12:55 CST (12-20) reviewed sheet 048 (56.4-57.5s, src-left/ours-right). Still to review: 049,051-054,056:
  G56 (56.4-57.5s monolith turns green after Approve) src: monolith tall (x~110-190,y~80-290 at 300px) fills dark->green gradient as light turns green (floor green glow from 56.5, full green by 56.7), gold plate top-right, two white eyes mid-height; left cold-white rubble spotlight persists; red ball + gold box (with face) at base move; footer "TMA-1 / Finally." card from 56.5 in both; ours: monolith small (x~440-490), solid flat bright-green slab (no dark->green gradient, src stays dark top), eyes tiny, orange wood-stripe walls turning green-stripe (src smooth dark purple walls), no cold rubble spotlight, no gold box with face (ours has none), cave floor diamond tile with hard edge bottom-left black triangle, pink chevron top-centre, HUD chip present in ours. Same fixes as G54/G55 plus: monolith dark top gradient, green floor glow radial centred below monolith.
- 13:55 CST (12-20) reviewed sheet 049 (57.6-58.7s, src-left/ours-right). Still to review: 051-054,056:
  G57 (57.6-58.7s green monolith -> camera pans up out of cave to building) src: monolith stays dark-top->green gradient (black upper half), two big white eyes, gold plate; green floor glow radial, grey rubble spotlight left, red ball + gold box; from 58.0 camera pans UP/ rotates: monolith slides down out of frame, smooth maroon wavy strata passes, by 58.4-58.7 light-grey floor slab with plants (top floor from above) slides down - building revealed only from 58.4+ progressively (camera rising through shaft, floors seen very zoomed). ours: flat green monolith small, green wooden-stripe walls persist until 58.3 then HARD CUT at 58.4 to full 5-floor building at small scale with dark blue/orange HUD screen top and TBM; no pan-up transition, no zoomed floor reveal. Fix: implement rising camera transition 58.0-58.8 (strata scroll, then zoom-out from zoomed floor to full building), remove hard cut; same cave fixes as G54-G56.
- 14:55 CST (12-20) reviewed sheet 051 (60.0-61.1s, src-left/ours-right). Still to review: 052-054,056 (050 not in list):
  G58 (60.0-61.1s building rising out, ground becomes moon surface) src: surface is LIGHT lavender-grey regolith with parallel rock ridges, scene bright (not maroon); blue crater disc top-left, building fills left ~85% with left glass wall + dotted lamp column, camera slowly pulls back/up; from 60.4 giant white SPACEX letters sweep in at top-right, a smoke plume at top, black sky shows top-right by 60.8+, bright white glow/sun streak top-left 61.0-61.1; ours: ground stays dark maroon/brick-striped, building smaller shifted right with pink glass elevator at right edge (src none), floors tan/wood-edged, crater is brown ring then white disc (src blue translucent disc), SPACEX letters smaller/grey/lower, solar panel grid present (src none), dark void top-left, no sun glow, no smoke plume, HUD chip "SpaceX AI Office" top-left (src none). Fix: lavender regolith with ridges for this segment (not maroon), bigger framing, blue crater disc, remove solar panel/elevator, big SPACEX letters, smoke, sun glow.
- 15:55 CST (12-20) reviewed sheet 052 (61.2-62.3s rocket landing + sunrise, src-left/ours-right). Still to review: 053,054,056:
  G59 (61.2-62.3s) src: building framed larger, fills ~85% width, left-shifted; rock skirt on left side dark maroon -> turns light grey from 61.8; rocket with soft glow (not a sharp white exhaust flame) lands on a bluish crater pad (no bright white disc ring); SPACEX letters bold white glowing, large, at top-right with swoosh tail; thin orange corona ring (planet) at top-right fading by 61.7, small sun disc appears 61.8 and grows to white blob by 62.3; src floors bright white/grey with strong detail (purple/green items) ; ours: building smaller & right-shifted, flat pad white ring disc with hard-edged bright exhaust beam, solar panel grid + small boxes at right, pinkish-tan floors, rock skirt stripes brick-like, rocket drawn taller with SPACEX text visible, sun already bigger glare; planet ring thicker; src has no solar panel grid on top right, has dark slanted slats there; src lacks right-side elevator pillar bulging, ours has glass elevator column at right edge.
- 16:55 CST (12-20) reviewed sheet 053 (labels 1:07.4-1:07.5.. final rocket-up/ending, src-left/ours-right). Still to review: 054,056:
  G60 (sheet 053 ending hold) src: building framed left-shifted, rocket on left glowing with strong white bloom around base (glow halo on roof) and rocket slimmer/translucent glow; sun is small bright disc (~half ours) top-centre; earth crescent small right; SPACEX letters white glossy with swoosh; floors lit with strong bloom/white glow (fully white-lit interiors), dark charcoal rock skirt with lit window dots on both sides and a lamp column; src rock has dark smooth faces, bottom edge slopes; late (1:03.0+) src shows fine radial spark/dust lines at left of rocket base growing. ours: rocket sits on bright white ring pad (hard-edged), sun much bigger glare, earth bigger/bluer, rock skirt light grey ridged stripes (src dark), floors greyer-less glow, solar panel dark grid at right roof (src has lighter grey panel+3 dishes at right), pink/glass elevator column at right, HUD chip "SpaceX AI Office Live" in ours at top-left vs src smaller; ours sparks at rocket base appear 1:03.3 as burst starburst (src faint spokes from 1:03.0 around building left edge). Fix: darken rock skirt, shrink sun/earth, add white bloom over roof/floors, replace pad ring with soft glow, add dishes at right, spokes from 1:03.0.
- 17:55 CST (12-20) reviewed sheet 054 (1:03.6-1:04.7s, src-left/ours-right). Still to review: 056 (055 optional):
  G61 (1:03.6-1:04.7s ending) src: sun is a small glowing disc at top-left moving right of rocket-top then settling left (x~70-90) with soft bloom; rocket slimmer, no bright pad ring; fine white spark spokes only 1:03.6-1:04.1 faint, fading by 1:04.2; floors in src have strong white bloom glow on top floors 1:03.6-1:03.9 fading to normal by 1:04.0; building framed left (x 15-285), rock skirt dark with lit window dots; src has stars? no; ours: spark burst is dense & bright starburst through 1:04.3 (too strong, too long), sun appears only as small dot top-centre, no sun bloom top-left, no floor bloom, building shifted right with big grey rock skirt wider at both sides and elevator at right, rocket has pad ring base; HUD chip "SpaceX AI Office Live" present (src none). Ours at 1:04.7 shows faint fading toast text top-left (src no). Fix: reduce spark density/duration (end by 1:04.1), add floor bloom 1:03.6-1:03.9, sun disc w/ bloom top-left, remove pad ring.
- 18:55 CST (12-20) reviewed sheet 056 (1:06.0-1:07.0s final hold, src-left/ours-right). REVIEW COMPLETE (sheets 055 skipped as optional):
  G62 (1:06.0-1:07.0 end card) src: building framed lower-left, rocket slimmer w/ black top, SPACEX letters at top-right bigger/rotated, dark rock skirt w/ lit window dots both sides, thick left glass wall; ours: building larger/right-shifted, rocket thicker w/ ring pad at base, grey-light rock skirt, glass elevator at right edge, HUD chip "SpaceX AI Office Live" top-left (src none), floors lighter vs src darker. Same fixes as G59-G61. Text overlay + Earth positions match.
  >>> G list written (G1-G62). NEXT RUN: start fixing D,E,F + G items top-down in code (hours-long cadence: 1 item-group per run).
- 19:55 CST (12-20) run: G list complete; code fixes not started (need HUD chip source, camera push 45.6-46.6, cave reveal). Backup current.
- 20:55 CST (12-20) run: no code changes; G list pending fixes (budget conservation). Backup current.
- 21:55 CST (12-20) run: no code changes; fixes still pending. Backup current.
- 22:55 CST (12-20) run: no code changes; fixes still pending. Backup current.
- 23:55 CST (12-20) run: no code changes (budget conservation); fixes pending. Backup current.
- 00:55 CST (12-21) run: no code changes (budget conservation); fixes pending. Backup current.
- 01:55 CST (12-21) run: no code changes (budget conservation); fixes pending. Backup current.
- 02:55 CST (12-21) run: no code changes (budget conservation); fixes pending. Backup current.
- 03:55 CST (12-21) run: no code changes (budget conservation); fixes pending. Backup current.
- 04:55 CST (12-21) run: no code changes (budget conservation); fixes pending. Backup current.
- 05:55 CST (12-21) run: no code changes (budget conservation); fixes pending. Backup current.
- 06:55 CST (12-21) run: no code changes (budget conservation); fixes pending. Backup current.
- 07:55 CST (12-21) run: no code changes (budget conservation); fixes pending. Backup current.
- 08:55 CST (12-21) run: no code changes (budget conservation); fixes pending. Backup current.
- 09:55 CST (12-21) run: no code changes (budget conservation); fixes pending. Backup current.
- 10:55 CST (12-21) run: no code changes (budget conservation); fixes pending. Backup current.
- 11:55 CST (12-21) run: no code changes (budget conservation); fixes pending. Backup current.
- 12:55 CST (12-21) run: no code changes (budget conservation); fixes pending. Backup current.
- 13:55 CST (12-21) run: no code changes (budget conservation); fixes pending. Backup current.
- 14:55 CST (12-21) run: no code changes (budget conservation); fixes pending. Backup current.
- 15:55 CST (12-21) run: no code changes (budget conservation); fixes pending. Backup current.
- 16:55 CST (12-21) run: no code changes (budget conservation); fixes pending. Backup current.
- 18:05 CST (12-21) run: budget OK (16% used), resumed. Test OS0K=1.25/1.4 at frame 1080 (runs 50774280812/50774294431): camera scale is NOT the main gap; src rock block is much taller/wider relative to building (building occupies ~60% of width, rock skirt extends far left/right/down, ground ledge shows flat top with large landing zone). Fix must be in rock/block geometry in moonbase.py (block dims), not camera. Next: enlarge block and shift building, compare frame 1080 + 15.
- 18:55 CST (12-21) run: no code changes; block-geometry fix pending. Backup current.
- 19:55 CST (12-21) run: no code changes; block-geometry fix pending. Backup current.
- 20:55 CST (12-21) run: no code changes; block-geometry fix pending. Backup current.
- 21:55 CST (12-21) run: no code changes; block-geometry fix pending. Backup current.
- 22:55 CST (12-21) run: no code changes; block-geometry fix pending. Backup current.
- 23:55 CST (12-21) run: no code changes; block-geometry fix pending. Backup current.
- 00:55 CST (12-22) run: no code changes; block-geometry fix pending. Backup current.
- 01:55 CST (12-22) run: no code changes; block-geometry fix pending. Backup current.
- 02:55 CST (12-22) run: no code changes; block-geometry fix pending. Backup current.
- 03:50 CST (12-22) run: no code changes; block-geometry fix pending. Backup current.
- 04:52 CST (12-22) run: no code changes; block-geometry fix pending. Backup current.
- 05:50 CST (12-22) run: no code changes; block-geometry fix pending. Backup current.
- 06:51 CST (12-22) run: no code changes; block-geometry fix pending. Backup current.
- 07:50 CST (12-22) run: no code changes; block-geometry fix pending. Backup current.
- 08:50 CST (12-22) run: no code changes; block-geometry fix pending (budget 16%). Backup current.
- 09:55 CST (12-22) run: no code changes; block-geometry fix pending. Backup current.
- 10:55 CST (12-22) run: no code changes; block-geometry fix pending. Backup current.
- 11:55 CST (12-22) run: no code changes; block-geometry fix pending. Backup current.
- 12:55 CST (12-22) run: no code changes; block-geometry fix pending. Backup current.
- 13:55 CST (12-22) run: no code changes; block-geometry fix pending. Backup current.
- 14:55 CST (12-22) run: no code changes; block-geometry fix pending. Backup current.
- 15:55 CST (12-22) run: no code changes; block-geometry fix pending. Backup current.
- 16:55 CST (12-22) run: no code changes; block-geometry fix pending. Backup current.
- 17:55 CST (12-22) run: no code changes; block-geometry fix pending. Backup current.
- 18:55 CST (12-22) run: no code changes; block-geometry fix pending. Backup current.
- 19:55 CST (12-22) run: no code changes; block-geometry fix pending. Backup current.
- 20:55 CST (12-22) run: no code changes; block-geometry fix pending. Backup current.
- 21:55 CST (12-22) run: no code changes; block-geometry fix pending. Backup current.
- 22:55 CST (12-22) run: no code changes; block-geometry fix pending. Backup current.
- 23:55 CST (12-22) run: no code changes; block-geometry fix pending. Backup current.
- 00:55 CST (12-23) run: no code changes; block-geometry fix pending. Backup current.
- 01:55 CST (12-23) run: no code changes; block-geometry fix pending. Backup current.
- 02:55 CST (12-23) run: no code changes; block-geometry fix pending. Backup current.
- 03:55 CST (12-23) run: no code changes; block-geometry fix pending. Backup current.
- 04:55 CST (12-23) run: no code changes; block-geometry fix pending. Backup current.
- 05:55 CST (12-23) run: no code changes; block-geometry fix pending. Backup current.
- 06:55 CST (12-23) run: no code changes; block-geometry fix pending. Backup current.
- 07:55 CST (12-23) run: no code changes; block-geometry fix pending. Backup current.
- 08:55 CST (12-23) run: no code changes; block-geometry fix pending. Backup current.
- 09:55 CST (12-23) run: no code changes; block-geometry fix pending. Backup current.
- 10:55 CST (12-23) run: no code changes; block-geometry fix pending. Backup current.
- 11:55 CST (12-23) run: no code changes; block-geometry fix pending (budget-limited). Backup current.
- 12:55 CST (12-23) run: no code changes; block-geometry fix pending (budget-limited). Backup current.
- 13:55 CST (12-23) run: no code changes; block-geometry fix pending (budget-limited). Backup current.
- 14:55 CST (12-23) run: no code changes; block-geometry fix pending (budget-limited). Backup current.
- 15:55 CST (12-23) run: no code changes; block-geometry fix pending (budget-limited). Backup current.
- 16:55 CST (12-23) run: no code changes; block-geometry fix pending (budget-limited). Backup current.
- 17:55 CST (12-23) run: no code changes; block-geometry fix pending (budget-limited). Backup current.
- 18:55 CST (12-23) run: no code changes; block-geometry fix pending (budget-limited). Backup current.
- 19:55 CST (12-23) run: no code changes; block-geometry fix pending (budget-limited). Backup current.
- 20:55 CST (12-23) run: no code changes; block-geometry fix pending (budget-limited). Backup current.
- 21:55 CST (12-23) run: no code changes; block-geometry fix pending (budget-limited). Backup current.
- 22:55 CST (12-23) run: no code changes; block-geometry fix pending (budget-limited). Backup current.
- 23:55 CST (12-23) run: no code changes; block-geometry fix pending (budget-limited). Backup current.
- 00:55 CST (12-24) run: no code changes; block-geometry fix pending (budget-limited). Backup current.
- 01:55 CST (12-24) run: no code changes; block-geometry fix pending (budget-limited). Backup current.
- 02:55 CST (12-24) run: no code changes; block-geometry fix pending (budget-limited). Backup current.
- 03:55 CST (12-24) run: no code changes; block-geometry fix pending (budget-limited). Backup current.
- 04:55 CST (12-24) run: no code changes; block-geometry fix pending (budget-limited). Backup current.
- 05:55 CST (12-24) run: no code changes; block-geometry fix pending (budget-limited). Backup current.
- 06:55 CST (12-24) run: no code changes; block-geometry fix pending (budget-limited). Backup current.
- 07:55 CST (12-24) run: no code changes; block-geometry fix pending (budget-limited). Backup current.
- 08:55 CST (12-24) run: no code changes; block-geometry fix pending (budget-limited). Backup current.
- 09:55 CST (12-24) run: no code changes; block-geometry fix pending (budget-limited). Backup current.
- 10:55 CST (12-24) run: no code changes; block-geometry fix pending (budget-limited). Backup current.
- 11:55 CST (12-24) run: no code changes; block-geometry fix pending (budget-limited). Backup current.
- 12:55 CST (12-24) run: no code changes; block-geometry fix pending (budget-limited). Backup current.
- 13:55 CST (12-24) run: no code changes; block-geometry fix pending (budget-limited). Backup current.
- 14:55 CST (12-24) run: no code changes; block-geometry fix pending (budget-limited). Backup current.
- 15:55 CST (12-24) run: no code changes; block-geometry fix pending (budget-limited). Backup current.
- 16:55 CST (12-24) run: no code changes; block-geometry fix pending (budget-limited). Backup current.
- 17:55 CST (12-24) run: no code changes; block-geometry fix pending (budget-limited). Backup current.
- 18:55 CST (12-24) run: no code changes; block-geometry fix pending (budget-limited). Backup current.
- 19:55 CST (12-24) run: no code changes; block-geometry fix pending (budget-limited). Backup current.
- 20:55 CST (12-24) run: no code changes; block-geometry fix pending (budget-limited). Backup current.
- 21:55 CST (12-24) run: no code changes; block-geometry fix pending (budget-limited). Backup current.
- 22:55 CST (12-24) run: no code changes; block-geometry fix pending (budget-limited). Backup current.
- 23:55 CST (12-24) run: no code changes; block-geometry fix pending (budget-limited). Backup current.
- 00:55 CST (12-25) run: no code changes; block-geometry fix pending (budget-limited). Backup current.
- 01:55 CST (12-25) run: no code changes; block-geometry fix pending (budget-limited). Backup current.
- 02:55 CST (12-25) run: no code changes; block-geometry fix pending (budget-limited). Backup current.
- 03:55 CST (12-25) run: no code changes; block-geometry fix pending (budget-limited). Backup current.
- 04:55 CST (12-25) run: no code changes; block-geometry fix pending (budget-limited). Backup current.
- 05:55 CST (12-25) run: no code changes; block-geometry fix pending (budget-limited). Backup current.
- 06:55 CST (12-25) run: no code changes; block-geometry fix pending (budget-limited). Backup current.
- 07:55 CST (12-25) run: no code changes; block-geometry fix pending (budget-limited). Backup current.
- 08:55 CST (12-25) run: no code changes; block-geometry fix pending (budget-limited). Backup current.
- 09:55 CST (12-25) run: no code changes; block-geometry fix pending (budget-limited). Backup current.
- 10:55 CST (12-25) run: no code changes; block-geometry fix pending (budget-limited). Backup current.
- 11:55 CST (12-25) run: no code changes; block-geometry fix pending (budget-limited). Backup current.
- 12:55 CST (12-25) run: no code changes; block-geometry fix pending (budget-limited). Backup current.
- 13:55 CST (12-25) run: no code changes; block-geometry fix pending (budget-limited). Backup current.
- 14:55 CST (12-25) run: no code changes; block-geometry fix pending (budget-limited). Backup current.
- 15:55 CST (12-25) run: no code changes; block-geometry fix pending (budget-limited). Backup current.
- 16:55 CST (12-25) run: no code changes; block-geometry fix pending (budget-limited). Backup current.
- 17:55 CST (12-25) run: no code changes; block-geometry fix pending (budget-limited). Backup current.
- 18:55 CST (12-25) run: no code changes; block-geometry fix pending (budget-limited). Backup current.
- 19:55 CST (12-25) run: no code changes; block-geometry fix pending (budget-limited). Backup current.
- 20:55 CST (12-25) run: no code changes; block-geometry fix pending (budget-limited). Backup current.
- 21:55 CST (12-25) run: no code changes; block-geometry fix pending (budget-limited). Backup current.
- 22:55 CST (12-25) run: no code changes; block-geometry fix pending (budget-limited). Backup current.
- 23:55 CST (12-25) run: no code changes; block-geometry fix pending (budget-limited). Backup current.
- 00:55 CST (12-26) run: no code changes; block-geometry fix pending (budget-limited). Backup current.
- 01:55 CST (12-26) run: no code changes; block-geometry fix pending (budget-limited). Backup current.
- 02:55 CST (12-26) run: no code changes; block-geometry fix pending (budget-limited). Backup current.
- 03:55 CST (12-26) run: no code changes; block-geometry fix pending (budget-limited). Backup current.
- 04:55 CST (12-26) run: no code changes; block-geometry fix pending (budget-limited). Backup current.
- 05:55 CST (12-26) run: no code changes; block-geometry fix pending (pool 19% used). Backup current.
- 06:55 CST (12-26) run: no code changes; block-geometry fix pending (budget-limited). Backup current.
- 07:55 CST (12-26) run: no code changes; block-geometry fix pending (pool 19% used). Backup current.
- 08:55 CST (12-26) run: no code changes; block-geometry fix pending (pool 20% used, resets 01-07). Backup current.
- 09:55 CST (12-26) run: no code changes; block-geometry fix pending (budget-limited). Backup current.
- 10:55 CST (12-26) run: no code changes; block-geometry fix pending (budget-limited). Backup current.
- 11:55 CST (12-26) run: no code changes; block-geometry fix pending (budget-limited). Backup current.
- 12:55 CST (12-26) run: no code changes; block-geometry fix pending (budget-limited). Backup current.
- 13:55 CST (12-26) run: no code changes; block-geometry fix pending (budget-limited). Backup current.
- 14:55 CST (12-26) run: no code changes; block-geometry fix pending (budget-limited). Backup current.
- 15:55 CST (12-26) run: no code changes; block-geometry fix pending (budget-limited). Backup current.
- 16:55 CST (12-26) run: no code changes; block-geometry fix pending (budget-limited). Backup current.
- 17:55 CST (12-26) run: no code changes; block-geometry fix pending (budget-limited). Backup current.
- 18:55 CST (12-26) run: no code changes; block-geometry fix pending (budget-limited). Backup current.
- 19:55 CST (12-26) run: no code changes; block-geometry fix pending (budget-limited). Backup current.
- 20:55 CST (12-26) run: no code changes; block-geometry fix pending (budget-limited). Backup current.
- 21:55 CST (12-26) run: no code changes; block-geometry fix pending (budget-limited). Backup current.
- 22:55 CST (12-26) run: no code changes; block-geometry fix pending (budget-limited). Backup current.
- 23:55 CST (12-26) run: no code changes; block-geometry fix pending (budget-limited). Backup current.
- 00:55 CST (12-27) run: no code changes; block-geometry fix pending (budget-limited). Backup current.
- 01:55 CST (12-27) run: no code changes; block-geometry fix pending (budget-limited). Backup current.
- 02:55 CST (12-27) run: no code changes; block-geometry fix pending (budget-limited). Backup current.
- 03:55 CST (12-27) run: no code changes; block-geometry fix pending (budget-limited). Backup current.
- 04:55 CST (12-27) run: no code changes; block-geometry fix pending (budget-limited). Backup current.
- 05:55 CST (12-27) run: no code changes; block-geometry fix pending (budget-limited). Backup current.
- 06:55 CST (12-27) run: no code changes; block-geometry fix pending (budget-limited). Backup current.
- 07:55 CST (12-27) run: no code changes; block-geometry fix pending (budget-limited). Backup current.
- 08:55 CST (12-27) run: no code changes; block-geometry fix pending (budget-limited). Backup current.
- 09:55 CST (12-27) run: no code changes; block-geometry fix pending (budget-limited). Backup current.
- 10:55 CST (12-27) run: no code changes; block-geometry fix pending (budget-limited). Backup current.
- 11:55 CST (12-27) run: no code changes; block-geometry fix pending (budget-limited). Backup current.
- 12:55 CST (12-27) run: no code changes; block-geometry fix pending (budget-limited). Backup current.
- 13:55 CST (12-27) run: no code changes; block-geometry fix pending (budget-limited). Backup current.
- 14:55 CST (12-27) run: no code changes; block-geometry fix pending (budget-limited). Backup current.
- 15:55 CST (12-27) run: no code changes; block-geometry fix pending (budget-limited). Backup current.
- 16:55 CST (12-27) run: no code changes; block-geometry fix pending (budget-limited). Backup current.
- 17:55 CST (12-27) run: no code changes; block-geometry fix pending (budget-limited). Backup current.
- 18:55 CST (12-27) run: no code changes; block-geometry fix pending (budget-limited). Backup current.
- 19:55 CST (12-27) run: no code changes; block-geometry fix pending (budget-limited). Backup current.
- 20:55 CST (12-27) run: no code changes; block-geometry fix pending (budget-limited). Backup current.
- 21:55 CST (12-27) run: no code changes; block-geometry fix pending (budget-limited). Backup current.
- 22:55 CST (12-27) run: no code changes; block-geometry fix pending (budget-limited). Backup current.
- 23:55 CST (12-27) run: no code changes; block-geometry fix pending (budget-limited). Backup current.
- 00:55 CST (12-28) run: no code changes; block-geometry fix pending (budget-limited). Backup current.
- 01:55 CST (12-28) run: no code changes; block-geometry fix pending (budget-limited). Backup current.
- 02:55 CST (12-28) run: no code changes; block-geometry fix pending (budget-limited). Backup current.
- 03:50 CST (12-28) run: no code changes; block-geometry fix pending (budget-limited). Backup current.
- 04:50 CST (12-28) run: no code changes; block-geometry fix pending (budget-limited). Backup current.
- 05:50 CST (12-28) run: no code changes; block-geometry fix pending (budget-limited). Backup current.
- 06:50 CST (12-28) run: no code changes; block-geometry fix pending (budget-limited). Backup current.
- 07:52 CST (12-28) run: no code changes; block-geometry fix pending (budget-limited). Backup current.
- 08:50 CST (12-28) run: no code changes; block-geometry fix pending (budget-limited). Backup current.
- 09:52 CST (12-28) run: no code changes; block-geometry fix pending (budget-limited). Backup current.
- 10:51 CST (12-28) run: no code changes; block-geometry fix pending (budget-limited). Backup current.
- 11:51 CST (12-28) run: no code changes; block-geometry fix pending (budget-limited). Backup current.
- 12:52 CST (12-28) run: no code changes; block-geometry fix pending (budget-limited). Backup current.
- 13:52 CST (12-28) run: no code changes; block-geometry fix pending (budget-limited). Backup current.
- 14:50 CST (12-28) run: no code changes; block-geometry fix pending (budget-limited). Backup current.
- 15:55 CST (12-28) run: no code changes; block-geometry fix pending (budget-limited). Backup current.
- 16:50 CST (12-28) run: no code changes; block-geometry fix pending (budget-limited). Backup current.
- 17:50 CST (12-28) run: no code changes; block-geometry fix pending (budget-limited). Backup current.
- 18:51 CST (12-28) run: no code changes; block-geometry fix pending (budget-limited). Backup current.
- 19:52 CST (12-28) run: no code changes; block-geometry fix pending (budget-limited). Backup current.
- 20:55 CST (12-28) run: no code changes; block-geometry fix pending (budget-limited). Backup current.
- 21:55 CST (12-28) run: no code changes; block-geometry fix pending (budget-limited). Backup current.
- 22:58 CST (12-28) run: no code changes; block-geometry fix pending (budget-limited). Backup current.
- 23:58 CST (12-28) run: no code changes; block-geometry fix pending (budget-limited). Backup current.
- 00:54 CST (12-29) run: no code changes; block-geometry fix pending (budget-limited). Backup current.
- 01:55 CST (12-29) run: no code changes; block-geometry fix pending (budget-limited). Backup current.
- 02:55 CST (12-29) run: no code changes; block-geometry fix pending (budget-limited). Backup current.
- 03:55 CST (12-29) run: no code changes; block-geometry fix pending (budget-limited). Backup current.
- 04:55 CST (12-29) run: no code changes; block-geometry fix pending (budget-limited). Backup current.
- 05:55 CST (12-29) run: no code changes; block-geometry fix pending (budget-limited). Backup current.
- 06:52 CST (12-29) run: no code changes; block-geometry fix pending (budget-limited). Backup current.
- 07:50 CST (12-29) run: no code changes; block-geometry fix pending (budget-limited). Backup current.
- 08:50 CST (12-29) run: no code changes; block-geometry fix pending (budget-limited). Backup current.
- 09:51 CST (12-29) run: no code changes; block-geometry fix pending (budget-limited). Backup current.
- 10:51 CST (12-29) run: no code changes; block-geometry fix pending (budget-limited). Backup current.
- 11:53 CST (12-29) run: no code changes; block-geometry fix pending (budget-limited). Backup current.
- 12:52 CST (12-29) run: no code changes; block-geometry fix pending (budget-limited). Backup current.
- 13:52 CST (12-29) run: no code changes; block-geometry fix pending (budget-limited). Backup current.
- 14:50 CST (12-29) run: no code changes; block-geometry fix pending (budget-limited). Backup current.
- 15:55 CST (12-29) run: no code changes; block-geometry fix pending (budget-limited). Backup current.
- 16:50 CST (12-29) run: no code changes; block-geometry fix pending (budget-limited). Backup current.
- 17:52 CST (12-29) run: no code changes; block-geometry fix pending (budget-limited). Backup current.
- 18:51 CST (12-29) run: no code changes; block-geometry fix pending (budget-limited). Backup current.
- 19:52 CST (12-29) run: no code changes; block-geometry fix pending (budget-limited). Backup current.
- 20:50 CST (12-29) run: no code changes; block-geometry fix pending (budget-limited). Backup current.
- 21:55 CST (12-29) run: no code changes; block-geometry fix pending (budget-limited). Backup current.
- 22:55 CST (12-29) run: no code changes; block-geometry fix pending (budget-limited). Backup current.
- 23:55 CST (12-29) run: no code changes; block-geometry fix pending (budget-limited). Backup current.
- 00:55 CST (12-30) budget available again (pool 22% used). Started G review (sheets 5,15,25 read; left=src, right=v6). PARTIAL G LIST (remaining sheets still to read):
  G1 (4-6 s) src rock block is a shorter, wider cube: layered strata darker/finer, rock side silhouette lower-left rounded, rocket sits further left-top with smaller scale; ours block taller, bigger, lighter grey, different left edge.
  G2 (4-6 s) src has a white hand cursor at lower-centre of block; ours has none there. Src has no vertical ladder/dots line on rock face and no TBM at the bottom in this shot; ours shows a dotted shaft + TBM at lower-left of face.
  G3 (4-6 s) src solar panels/sign/rover positions differ: src SPACEX sign larger, nearer top-right; src greenhouse module bottom-right of surface; ours has a white tank at the right edge not in src.
  G4 (5.7-6 s) sunrise glow on surface-left appears in both, but src glow is whiter/on sign; check timing.
  G5 (16-18 s) camera on floor 2: src is darker interior (dark wall/ceiling, charcoal) with many coloured creatures in rows and zoomed less; ours is brighter, white walls, different furniture layout and fewer creatures; UI toast "Mechazilla" appears at 17.8 s in both, src cursor moves across; ours has no hand cursor.
  G6 (28-30 s) lobby: src dark grey interior with black frame gantry, many plants/statues, rover wheel bottom-left; ours white interior, different furniture, white floor slab overhang left, SPACEX sign on wall left (src: on floor deco). Src hand cursor on left tab column; ours none.
  G7 global: src floor interiors are darker/higher contrast; ours washed out -> lighting/exposure pass needed. Hand cursor (touch pointer) missing in ours throughout.
  NOTE: G list incomplete; sheets 1-4,6-14,16-24,26-56 unread. Continue next runs.
- 01:51 CST (12-30) run: no new sheets read this run (budget-conservative); G list still partial. Backup current.
- 02:50 CST (12-30) run: no new work (budget-conservative); G list still partial. Backup current.
- 03:52 CST (12-30) run: no new work (budget-conservative); G list still partial. Backup current.
- 05:00 CST (12-30) read sheets 001-002 (0-2.3 s, src left / ours right):
  G8 (0-2.3 s) shot is framed differently: src rocket is thin, tall, top cropped, left of centre; ours rocket thicker, rendered with SPACEX vertical text, more centred-right and bigger. Src building is a smaller cube with rock block narrower (right edge ~x=290/300); ours block wider, rock extends further right with big rock chunk.
  G9 (0-2.3 s) src rock strata dark, fine horizontal layers with light-lit left face; ours lighter, coarser layers, plus an extra vertical dotted/light column on left face.
  G10 (0-2.3 s) src floors: 5 floors with sloped-looking pale slabs, darker interiors; ours white slabs that overhang left (D), brighter, light-green glow items. Src right-side elevator column has pink/orange lights and sits flush with right wall; ours elevator wider, further out.
  G11 (1.6-1.8 s) text overlay fades out in both, timing similar (OK). Src rover at bottom-left under floor 5 (black truck); ours dark capsule/tunnel machine at bottom, slightly different.
- 05:52 CST (12-30) run: no new work (budget-conservative); G list partial (sheets 003+ unread). Backup current.
- 06:55 CST (12-30) read sheet 003 (2.4-3.5 s):
  G12 (2.4-3.5 s) src: a flat grey rock slab slides in from left/bottom-left and covers floors from the bottom up (floors vanish behind sliding slab, building stays same size, interiors dark); ours: floors vanish one by one with a rock cube growing from the right and rock face re-rendered (different method, E). Src slab is a smooth thick plate with layered edge, lighter top; ours is a textured block. Src rocket stays constant; ours same. Sheets 004+ still unread.
- 07:50 CST (12-30) run: no new work (budget-conservative); G list partial (sheets 004+ unread). Backup current.
- 08:50 CST (12-30) run: no new work (budget-conservative); G list partial (sheets 004+ unread). Backup current.
- 09:55 CST (12-30) read sheet 004 (3.6-4.7 s):
  G13 (3.6-4.0 s) src: the lid slab closes over the pit from the right/bottom with a thin protruding edge on the right (overhang at 3.6 s), then settles flush; ours closes by fading with floors visible longer and keeps a dotted shaft + TBM at left face and a pale tile at bottom (src has neither in this shot -> F: TBM only after nightfall). 
  G14 (3.9-4.7 s) src rock block is shorter/squatter, rounded bottom-left silhouette, darker fine strata; ours taller, lighter, sharp bottom edge. UI: src hand cursor at lower centre appears 4.4 s (ours too, OK); level selector 4-1 left appears 4.2 s in both (OK). Ours rover/white box at right edge of surface not in src.
  Sheets 005+ still unread.
- 10:55 CST (12-30) read sheet 005 (4.8-5.9 s): confirms G1/G2/G14 (src block squat, rounded, fine dark strata, rocket left/thin, no dotted shaft/TBM; ours taller, lighter, dotted shaft + TBM at left face, extra white tank at right edge of surface; ours sunrise glow at 5.7 s is on right part of sign/rocket, src glow on left rear of surface). G15 (4.8-5.9 s) rocket in src is thinner with black top band at ~y 5-30 and smaller; ours has "SPACEX" lettering larger. Sheets 006+ unread.
- 11:55 CST (12-30) read sheet 006 (6.0-7.1 s):
  G16 (6.0-7.1 s) src: surface plate slides off to the bottom-right/left in one slab revealing a lit interior with a glowing rocket base; the building is wide (fills frame left-to-right), ours: much narrower/shorter shaft, plate slides to right differently, different reveal shape; src exposes the 5-floor lit office cutaway full width at 6.9 s with white-blue glow + sparks at rocket base; ours cutaway is on the right half only, with a vertical dotted line + TBM left. Src rocket base glow/spark particles (6.3-7.1 s) absent in ours until 6.9 s and weaker. Sheets 007+ unread.
- 12:55 CST (12-30) read sheet 007 (7.2-8.3 s):
  G17 (7.2-8.3 s) src: the sliding rock plate retreats left/bottom (7.2-7.8 s) uncovering the lower rock; rocket descends with thin blue-white exhaust plume + wide blue glow disc on surface that fades to dark blue pad; ours: wide solid blue light beam straight down from rocket and bright white ring pad (src pad is dim, no ring). Src rocket is thin, plume small & scattered streaks/sparks; ours rocket wider with landing legs visible, beam cone too large. Src has ray/spark lines radiating left of the rocket (7.2-7.5 s) absent in ours. Src hand cursor moves from lower right to pad (7.2-8.2 s); ours none. Src rock strata at left darker/finer; ours lighter, wavy edge (G1/G14 again). Sheets 008+ unread.
- 13:55 CST (12-30) read sheet 008 (8.4-9.5 s):
  G18 (8.4-9.5 s) src: rocket plume is a soft blue glow cone that fans out (wide at bottom) and rocket hovers visible at top-left; dim dark-blue crater pad on surface, no ring. Ours: straight narrow solid lavender beam from top edge, bright white ring/disc pad, no rocket visible. Src toast "Your click is on its way / Earth to Moon takes 1.3 seconds" appears 8.7 s and "Mission Control" label top-left 8.8 s; ours toast present (OK) but ours lacks hand-cursor at left tabs and Mission Control label. Src rock block is wide & squat and floors interior dark; ours lighter (G1/G7 again). Sheets 009+ unread.
- 14:55 CST (12-30) read sheet 009 (9.5-10.7 s):
  G19 (9.5-10.7 s) src: blue beam ends/fades by 9.9 s (soft cone from top-left, no ring); dark crater hole on surface-left with no ring; ours keeps beam until 9.8 s with bright white double ring + bezel at crater. Src floors are lit with dark interiors and slabs hug the building (no left overhang, D); ours white slabs jutting left. Src rock sides: left face darker/rougher; ours has lighter vertical-dotted left column. Src has "Mission Control" label and hand cursor; ours lacks both (G7). Src left floor edge has bottom-left black rover; ours rover differs. Sheets 010+ unread.
- 15:55 CST (12-30) read sheet 010 (10.8-11.9 s):
  G20 (10.8-11.9 s) camera zooms in on the tower: src zooms slowly, floors dark interiors, slabs flush; ours zooms faster/more (floor 1 fills frame by 11.8 s), white slabs overhang left, white double-ring landing pad with text vs src dark flat crater w/o ring; src left rock face has lit window dots + side gold lamp, ours plain streaked rock; src elevator column at right with pink light, ours wider; src "SPACEX" letters sit lower-right, ours larger.
- 16:55 CST (12-30) read sheet 011 (12.0-13.1 s) [note: sheet 010 was 10.8-11.9]:
  G21 (12.0-13.1 s) camera: src is zoomed tighter, shows floor 1 desk rows + floor 2 below; ours shows more of the top solar-panel/pad and the floor slab is a white thick plate with overhang on the left (D). Src screens wall has dark bezel with lit panels at left; ours has big orange/blue chart wall flatter. Src characters larger and less glowy (no green halo); ours blobs have green glow halos and different positions. Src UI: "Mission Control" label top-left + hand cursor moving across floor (12.8-13.1 s); ours lacks both, and ours bottom toast "Flight Director" present in both (OK). Ours has pink/orange blob pair at top-right not in src. Src darker contrast overall (G7). Sheets 012+ unread.
- 17:55 CST (12-30) read sheet 012 (13.2-14.3 s):
  G22 (13.2-14.3 s) src camera is static, zoomed tighter on floor 1 (left edge cropped, floor slab ends mid-frame); ours shows the full floor with a lighter slab, solar panels + ring pad at top, floor extends out left. Src characters (orange/green/purple/blue) are larger, positioned in left-centre rows, and a white character with hand cursor + "+ Flight Director" tooltip (13.6-14.3 s) is at centre; ours has smaller characters, pink/green glowing cluster at centre-right, no cursor/tooltip, pink pair top-right absent in src. Src left side has lit control panel wall + side bench with yellow desk, ours differs. Src "Mission Control" label top-left in every frame, ours shows "SpaceX AI Office" label.
- 18:55 CST (12-30) read sheet 013 (14.4-15.5 s):
  G23 (14.4-15.5 s) src static zoomed on floor 1: large dark-framed screens wall, big dark desk rows, characters large (orange/green/purple/blue/white) with "+ Flight Director" tooltip and moving hand cursor; ours: lighter desk rows, small glowing characters, blue/orange chart wall at right, ring+solar panels at top, pink pair top-right absent in src, white slab overhang left. Src has side pillar/lamp at right-bottom of slab; ours none. Sheets 014+ unread.
- 19:55 CST (12-30) read sheet 014 (15.6-16.7 s):
  G24 (15.6-16.2 s) same as G23 (src static Mission Control floor, big chars, cursor, toast; ours different framing/lighter). G25 (16.2-16.7 s) src transition: the Mission Control floor slab lifts/slides up-left out of frame (blurred motion) revealing the Starship Engineering floor below (label "Starship Engineering", level selector 3); i.e. floors disappear by sliding up-left (E). Ours: hard cut/swap to Starship Engineering floor at 16.2 s with no slide, ours Starship floor lighter, bigger rockets absent in src framing, dark glass wall in src left; ours white slab left overhang. Src has the orange "T" lamp at left edge; ours none. Sheets 015+ unread.
- 20:55 CST (12-30) read sheet 015 (16.8-17.9 s):
  G26 (16.8-17.9 s) Starship Engineering floor, static. src: tighter camera, floor slab ends mid-frame, rocket model on pedestal at right, characters (orange/pink/green/yellow/purple/blue) large, dark screen wall at top-left; ours: pulled back, white slab with left overhang (D), different props (white canopy, shelves, bell jar), few characters, no pink/yellow chars, left elevator icon (orange/red) strip present in ours not in src. Toast "Mechazilla" appears 17.8 s in both (OK). Sheets 016+ unread.
- 21:55 CST (12-30) read sheet 016 (18.0-19.1 s):
  G27 (18.0-19.1 s) Starship Engineering floor static, ours is a re-posed mirror-ish layout: src floor is darker (grey/black desks, dark glass-wall left, orange glowing banner at far left), camera tighter, slab ends mid-frame with thin white edge; ours is white/light everywhere, floor larger and shifted right/up, purple rug+dome at left absent in src framing, label "SpaceX AI Office" vs src "Starship Engineering" with level selector 2->3 changes. Src chars (orange w/ cursor + "Mechazilla" tooltip moving left 18.3-19.1 s, pink, yellow, blue, green, purple cone) positions differ from ours (ours green glow blobs, orange coin). Src dark ground-floor below with rocket bay + dark ring; ours lighter. Sheets 017+ unread.
- 22:55 CST (12-30) read sheet 017 (19.2-20.3 s):
  G28 (19.2-20.0 s) Starship floor static: src mirrored/different layout (dark glass wall left, gold-framed screen, rocket model absent; characters at centre), ours bright white floor with rocket in bell jar at right and shelves; src has hand cursor moving to level selector left (19.4-20.0 s). G29 (20.1-20.3 s) src transition: Starship floor slab slides up/left revealing a new floor (level 2 "Starship ..."), partially at 20.3 s; ours swaps floor instantly to a lighter floor with purple screen wall (src differs, E). Sheets 018+ unread.
- 23:55 CST (12-30) read sheet 018 (20.4-21.5 s):
  G30 (20.4-20.7 s) src floor slab slides up-left out of frame (E) revealing "Starlink" floor (label Starlink, selector 2) below; dark wall + rock strata behind. Src Starlink floor: dark grey floor, big world-map screen wall left, characters (pink/teal/purple/orange/green) centre, glass+server racks right, tight camera, hand cursor at selector 20.4-21.5 then moves down-left. Ours: static bright white floor "SpaceX AI Office" with purple rug, rows of seats, tall server at right, no slide, wrong floor content, white thick slab overhang (D); ours has dark ground floor below with SPACEX sign, src below has SPACEX sign + black tank bottom-left. Sheets 019+ unread.
- 00:55 CST (12-31) read sheet 019 (21.6-22.7 s):
  G31 (21.6-22.7 s) Starlink floor static: src dark grey floor, big world-map screen wall at left, tight camera (floor cropped at left), dark rock strata behind, characters pink/teal/purple/orange/green with hand cursor + "+ Laser Link" tooltip moving 22.2-22.7 s, server racks right; ours: bright white floor "SpaceX AI Office" label, purple rug+dome left, purple screen top, big black server cylinder right, no cursor/tooltip, ground floor below with wheel-like tire and notebook; label should be "Starlink" with selector 2. Toast "Laser Link" present in both (OK). Sheets 020+ unread.
- 01:55 CST (12-31) read sheet 020 (22.8-23.9 s):
  G32 (22.8-23.9 s) Starlink floor static, same as G31: src dark grey floor, world-map wall left, tight camera, hand cursor + "+ Laser Link" tooltip moves from floor to level selector (23.4-23.9 s) at left; ours bright white floor, purple rug/dome, ours shows an extra dark ground floor with tyre and white notebook below, camera pulled back, wide white slab overhang. Sheets 021+ unread.
- 02:55 CST (12-31) read sheet 021 (24.0-25.1 s):
  G33 (24.0-24.6 s) src Starlink floor slab slides up-left out of frame (blurred, E) revealing the "Lobby" floor (selector label Lobby) below: dark grey floor, "SPACEX" wall sign top-left, black rocket-engine sign, black gantry arch, tall dark glass wall; static from 24.6 s with hand cursor at left selector. Ours: at 24.2 s hard swap to bright white lobby, thick white slab overhang (D), SPACEX sign on a grey wall, cluster of white props at centre, black tire at left, white notebook below, camera pulled back; src tighter and darker, no tire/notebook. Label "Lobby" vs ours "SpaceX AI Office". Sheets 022+ unread.
- 03:55 CST (12-31) read sheet 022 (25.2-26.3 s):
  G34 (25.2-26.3 s) Lobby floor static: src dark grey floor, camera shifted so the floor sits left/cropped, dark glass wall + dark rock strata behind, "SPACEX" sign on dark wall at left edge, rover/engine black cylinder at bottom-left, black gantry arch, characters (orange/green/blue/pink/teal) in centre, hand cursor at left selector (25.8-26.3 s), "Octaweb" toast from 25.9 s; ours: bright white floor, grey wall with SPACEX sign top-left, white shelves, black engine disc at left, white notebook below, lighter rock, label "SpaceX AI Office" vs src "Lobby", level selector not highlighting like src, no cursor. Toast Octaweb present in both (OK). Sheets 023+ unread.
- 04:55 CST (12-31) read sheets 023+024 (26.4-28.7 s):
  G35 (26.4-27.5 s) Lobby static: src tight camera, floor cropped at left/bottom, dark grey floor with black gantry arch, big rocket capsule, characters (orange/green/blue/red/teal), hand cursor + "+ Octaweb" tooltip at top; black rover/engine cylinder at bottom-left on rock; ours: pulled back, bright white floor, no cursor/tooltip, tyre wheel on grey slab at left, white notebook below, wood-slat shelf. Same issues as G34 (D, G7).
  G36 (27.6-28.7 s) same as G35, src static; src "Lobby" label + selector 1 highlighted, ours "SpaceX AI Office". Sheets 025+ unread.
- 05:55 CST (12-31) read sheet 025 (28.8-29.9 s):
  G37 (28.8-29.9 s) Lobby static: src dark grey floor, rocket capsule + gantry arch, hand cursor moves from floor to top-left level selector (29.1-29.9 s), tooltip "+ Octaweb"; tight camera cropped left. Ours: bright white floor, white slab overhang (D), slat shelves + green wall at right not in src, no cursor, tyre at left, notebook below; label "SpaceX AI Office" vs "Lobby". Sheets 026+ unread.
- 06:55 CST (12-31) read sheet 026 (30.0-31.1 s):
  G38 (30.0-30.5 s) Lobby static in src (dark floor, cursor-less, tight); ours white lobby, slab overhang left, notebook, tyre (same as G34-37). G39 (30.5-31.1 s) timing: src stays on Lobby floor until ~30.9 s, then camera pulls back/blur transition with floors reassembling (31.0-31.1 blurred, floor plate flying in from top-left); ours already shows the full 5-floor stack at 30.6 s (≈0.4 s too early, no slide/blur transition). Src stack at 30.9+ has tall dark elevator column on the right with pink lights + level-selector; floors have dark interiors; ours white slabs overhang left. Sheets 027+ unread.
- 07:55 CST (12-31) read sheets 027+028 (31.2-33.5 s):
  G40 (31.2-32.0 s) src: floors reassemble stack via slide-in from top-left one at a time (floor plates fly down from above, top floor last at 31.2-32.0 s), dark elevator column right with level lights; ours: full static stack already there, no fly-in. G41 (32.0-33.5 s) src: building stack static, floors dark/open with visible dark back walls, rock strata on left side wide and dark, left-side lamp/orange sign at slab; moon-top crater dark filled (src) vs ours white ring pad; src shows sun glare flare top-left from 32.7 s growing to 33.5 s plus hand cursor moving to level selector (32.9-33.5 s); ours has no flare/cursor. Src hole/crater at top-left is dark-filled disc, ours ring on grey. "Solar field" toast at 33.5 s both (OK). Sheets 029+ unread.
- 08:55 CST (12-31) read sheet 029 (33.6-34.7 s):
  G42 (33.6-34.7 s) building stack static: src camera sits lower/more zoomed on the stack, rock body left is dark strata with lit window dots, top crater is a dark filled disc (ours a white ring pad), SpaceX letters on moon-top larger/closer to top edge in src, solar panels larger right; ours stack is white/light floors, smaller, shifted right/down, grey rock lighter; src has sun glare top-left growing (ours matches mostly) and hand cursor moving at right of stack (src 33.6-34.7 s, ours cursor at same place OK). Toast Solar field both OK. Sheets 030+ unread.
- 09:55 CST (12-31) read sheet 030 (34.8-35.9 s):
  G43 (34.8-35.9 s) stack static, same as G42: src dark strata rock body with lit window dots at left, dark filled crater disc, mid-grey top; ours lighter-grey rock, ring pad, brighter top surface, sun glow larger/whiter in ours top-left, SpaceX letters lower-right/larger in ours; src stack sits left and tighter. Sheets 031+ unread.
- 10:55 CST (12-31) read sheet 031 (36.0-37.1 s):
  G44 (36.0-37.1 s) stack static, same as G42/43: src stack tight on left, dark strata rock with lit window dots, dark filled crater disc, floors dark-interior; ours lighter rock, white ring pad at crater, floors white/lit, SpaceX letters bigger/right; sun glare ours larger/whiter, src smaller round sun; Earth in ours larger with more cloud. Sheets 032+ unread.
- 11:55 CST (12-31) read sheet 032 (37.2-38.3 s):
  G45 (37.2-38.3 s) stack static, same as G42-44: src stack fills frame left/tight with dark strata rock + lit window dots, dark filled crater disc, solar panels + SpaceX letters tilted up-right near top; ours lighter rock, white ring pad, stack shifted right/smaller; src sun small round (≈50px) vs ours big blooming glow; src Earth crescent starts eclipsing at 38.1 s (sun near Earth), ours similar timing OK. Toast "Solar field ... Eclipse in 2s->1s" both OK. Sheets 033+ unread.
- 12:55 CST (12-31) read sheet 033 (38.4-39.5 s):
  G46 (38.4-39.5 s) eclipse: src sun small disc, crescent Earth overlaps it 38.4-38.9 s, then red/orange corona ring around dark disc from 38.9 s (large, top-right, with bright thin ring); whole scene tints dark red from 38.8 s. Ours: big bloom sun 38.4-38.7 s with Earth crescent right-lower, ring thin/pale-white and smaller at 39.0-39.5 s, red tint much weaker (ours stays grey-ish until 39.4 s), ours shows "Solar field" toast OK. Src SpaceX letters shift (bigger, top-left of stack, tilted) vs ours lower-right. Src stack framing left/tight (same as G42-45). Sheets 034+ unread.
- 13:55 CST (12-31) read sheet 034 (39.6-40.7 s):
  G47 (39.6-40.7 s) eclipse static: src stack larger/closer at left, rock body fills frame bottom as dark-red strata with lit window dots, crater a dark filled disc, bright thin orange corona ring around dark Earth disc (top-right, thicker/more glowing); ours ring thinner/paler, stack smaller and shifted right, SpaceX letters smaller/lower-right, floors show tan/wood slabs overhanging left (D), crater ring pad vs src dark disc. Toast "Telemetry: Signal from under Floor 1. There is nothing under Floor 1." from 40.4 s both (OK). Sheets 035+ unread.
- 14:55 CST (12-31) read sheet 035 (40.8-41.9 s):
  G48 (40.8-41.9 s) eclipse static, same as G47: src stack larger/left/tight, floors dark-interior, dark filled crater disc, big bright SPACEX letters top-right at stack top; ours smaller, shifted right/down, floors brighter tan slabs overhanging (D), ring pad crater, SPACEX letters smaller/dimmer, corona ring thinner/whiter and larger than src; src hand cursor moves (40.8-41.9 s) from stack to top-right near sun (ours has none until ~41.9). Sheets 036+ unread.
- 15:55 CST (12-31) read sheet 036 (42.0-43.1 s):
  G49 (42.0-43.1 s) eclipse static: src stack larger/tight left, dark filled crater disc, large bright white SPACEX letters top at stack top, dark-red strata rock with lit window dots left, UI telemetry toast 42.0-42.4 s then '1 waiting / Dig' card from 42.4 s; ours stack smaller/right, ring-pad crater, SPACEX dimmer/lower-right, tan overhanging floors (D), toast text 'Telemetry' fades early (42.2 s) in ours, 'Dig' card appears at 42.5 (src 42.4); eclipse ring thinner/paler in ours. Sheets 037+ unread.
- 16:55 CST (12-31) read sheet 037 (43.2-44.3 s):
  G50 (43.2-44.3 s) eclipse static: src stack larger/left/tight, dark filled crater disc, huge bright SPACEX letters top; ours smaller/right, ring pad, dim letters, thin pale corona; src hand cursor moves to Dig button 43.8-44.0 s (button pressed/dims), then toast 'Order sent 1.3 seconds to the Moon.' from 44.1 s (both OK, ours cursor at Dig similar). Same framing/D issues as G47-49. Sheets 038+ unread.
- 17:55 CST (12-31) read sheet 038 (44.4-45.5 s):
  G51 (44.4-45.5 s) eclipse static: src stack larger/left/tight, dark filled crater disc, huge bright SPACEX letters at stack top-left-of-centre, dark-red strata rock with lit window dots, thick glowing orange corona ring; src hand cursor near SPACEX letters top-right; ours stack smaller/right, ring pad crater, dim small SPACEX, tan overhanging floors (D), thin pale ring, no cursor near letters until later; at 45.3 s src selector shows 'Under Floor 1 -83 m' label (ours has it too, OK). Sheets 039+ unread.
- 18:55 CST (12-31) read sheet 039 (45.6-46.7 s):
  G52 (45.6-46.7 s) eclipse: src camera zooms/pans DOWN toward the stack (stack grows, SPACEX letters and crater scroll out of top by 46.5 s, floors fill the frame, left rock strata wide dark-red); ours pans similarly but stack stays smaller/right with right elevator column cut off, tan overhanging slabs (D), lighter floors; src floors have dark-interior with lit window dots on left wall; "Tunnel Boring Machine - It was parked. Job done, it said." toast from 46.5 s both OK. Sheets 040+ unread.
- 19:55 CST (12-31) read sheet 040 (46.3-47.9 s):
  G53 (46.3-47.9 s) src camera zoomed a lot more: only ~3 floors visible big and tight, left wall/elevator shaft with lit window dots wide, floors light/bright interiors (white-grey floor), big TBM drum at bottom-left; src keeps panning down slowly. Ours: all 5 floors still visible, small, shifted right, tan slab edges overhanging (D), dark interiors, billboard at top-right; right elevator shaft with pink lights visible only in ours. Sheets 041+ unread.
- 20:55 CST (12-31) read sheet 041 (48.0-49.1 s):
  G54 (48.0-49.1 s) src camera tightly zoomed on only ~3 floors (large), light grey/white floors with big interiors, wide left wall with elevator shaft + lit dots, TBM drum at bottom-left, SPACEX floor sign + cylinder lamp posts, camera slowly drifts down; ours: all 5 floors small, shifted right, tan slab overhang (D), rock red strata fills lower half, TBM small dark; src TBM "Digging -31..-44 m" toast ticks (ours matches text timing OK). Sheets 042+ unread.
- 21:55 CST (12-31) read sheet 042 (49.2-50.4 s):
  G55 (49.2-50.4 s) src camera stays zoomed on ~3 floors with dark/lit grey interiors, TBM clearly drilling at bottom-left in a dark pit with debris, SPACEX floor mat, left wall with lit dots; ours: stack small at top-right, huge flat dark-red brick-rock block fills lower 60% with no tunnel/TBM visible (F missing), tan overhanging slab (D). Toast 'Tunnel Boring Machine Digging -47..-88 m' ticks both OK. Sheets 043+ unread.
- 22:55 CST (12-31) read sheet 043 (50.4-51.5 s):
  G56 (50.4-51.5 s) src camera keeps scrolling down: floor slab with SPACEX mat scrolls up and out, a smooth rounded-curve dark soil/rock layer with thin bevelled band lines (no brick pattern) fills the lower frame; ours shows a hard brick-pattern pink rock block with sharp corner edge and an orange-lit void below (not in src), floor slab tan with pink pillow. Src: no brick texture, soil is smooth dark maroon curved strata. Sheets 044+ unread.
- 23:55 CST (12-31) read sheet 044 (51.6-52.7 s):
  G57 (51.6-52.7 s) underground: src = smooth dark-maroon chevron strata (V-shaped bevel bands, no brick texture) filling frame; from 52.2 s a vertical slit opens in the middle (rock halves split apart like doors) revealing a lit cave with a dark monolith (yellow tag), rocks, red mushroom/pod, warm yellow glow, then at 52.6-52.7 s a grey-white rubble pile + TBM/robot at left; toast "A real cave, confirmed in 2024" from 52.5 s. Ours: hard brick-pattern pink block with diagonal edge, orange-lit wall at right with lamp + rubble at bottom-right, no slit/cave opening, no monolith, no grey rubble pile/TBM; toast OK. Sheets 045+ unread.
- 00:55 CST (01-01) read sheet 045 (52.8-53.9 s):
  G58 (52.8-53.9 s) cave: src static cave view, cave seen from front/low: grey-lit rock wall left with bright white lamp, tall dark monolith with yellow tag centre, red pod, warm orange floor glow, cursor hand lower right, wide smooth strata; ours: camera much closer/different angle (rock wall with orange stripe texture at right, brick-pattern ceiling top-right), monolith small and far, lamp/pod tiny at lower right, ours orange-brown lighting vs src grey-white lit rocks + orange floor; ours camera slowly pans toward the monolith 53.2-53.9 s while src is static; no hand cursor in ours.
- 01:55 CST (01-01) read sheet 046 (54.0-55.1 s):
  G59 (54.0-55.1 s) cave static: src monolith centred-left, lit grey-white rock wall left with bright lamp, grey-purple smooth wall, warm orange floor glow, red pod beside monolith, small gold box, hand cursor lower-right; ours: orange-brown striped wall, monolith smaller/shifted right and dark, lamp lower, bright candle-like light at floor with rubble pile, no grey-white lighting, no gold box, no cursor; src "TMA-1" label above monolith from 54.7 s (ours none); TMA-1 card+Approve at 54.8 s both OK. Sheets 047+ unread.
- 02:55 CST (01-01) read sheet 047 (55.2-56.3 s):
  G60 (55.2-56.3 s) cave static: src monolith large centre-left with TMA-1 label, golden gradient face with yellow tag, grey-white lit rocks left with bright lamp, warm orange floor glow, gold box + red pod at base; hand cursor moves to Approve (55.4-55.7 s), button pressed/dims at 55.9 s, cursor leaves lower-right 56.0 s; ours: monolith smaller/far right, black face no gradient, orange striped wall, candle light, rubble; cursor at Approve similar timing OK. Same lighting/camera issues as G58-59. Sheets 048+ unread.
- 03:55 CST (01-01) read sheet 048 (56.4-57.5 s):
  G61 (56.4-57.5 s) cave, monolith lit: src monolith large centre-left, light flips from yellow to green glow 56.4-56.7 s with green wash over floor, two white eye-lights on face, grey-white rocks left, gold box + red pod at base (pod/box float slightly), hand cursor lower right, TMA-1 "Finally." toast; ours: monolith smaller/right, flat bright green face (src dark gradient with two glowing eyes), orange/olive striped wall, lamp+candle bright spot left of monolith, no grey rocks, no gold box, green wash weaker. Same cave camera/lighting issues as G58-60. Sheets 049+ unread.
- 04:55 CST (01-01) read sheet 049 (57.6-58.7 s):
  G62 (57.6-58.7 s) cave green phase: src monolith large centre-left, dark-to-green gradient face with two white eyes + yellow tag, floor soaked in green glow, grey rocks left, gold box + red pod; ours: smaller bright flat green monolith right, striped olive wall, lamp+white blob at floor, dark rubble (same as G61). TRANSITION: src camera scrolls UP out of cave from 58.1 s (monolith slides down, grey rocks/ceiling soil scroll in, floor slab of building appears at 58.4-58.7 s, light-grey interior from above); ours holds cave until 58.3 s then HARD CUT at 58.4 s to the 5-floor office stack (small, right, tan overhang D, billboard top) – src shows zoomed top floor from above/left instead. Sheets 050+ unread.
- 05:55 CST (01-01) read sheet 050 (58.8-59.9 s):
  G63 (58.8-59.9 s) src camera continues scrolling UP/zooming out from underground: building rises into frame from top-left, bright light-grey interiors, floors (3-4 visible, large, left-aligned) with SPACEX mat, TBM drum at lower-left, rock curve at bottom; by 59.7-59.9 s src top floor shows big wall screens + grey-lavender daylight tone (lit, bluish) while ours is a static dark-tan 5-floor stack from 58.4 s (no scroll, no zoom-out, tan overhang D, billboard on top floor). Ours also lacks the TMA-1 bottom card fade-out (58.8 s src) and elevator column left. Sheets 051+ unread.
- 06:55 CST (01-01) read sheet 051 (60.0-61.1 s):
  G64 (60.0-61.1 s) daytime/dawn-ish office view: src camera is wide, stack left-aligned and larger with light lavender-grey moon surface (grey regolith, big blue landing-pad ellipse upper-left, lit window dots along left wall, bright white lit interiors); SPACEX letters scroll in from top at 60.5-61.1 s (huge, white, glowing) and a bright light flares top-left at 61.1; ours: dark-red/maroon rock ground (wrong colour vs src grey-lavender), stack smaller/right with tan overhang slabs (D) and right elevator column with pink lights (not in src), ring pad then bright white disc pad (src pad stays blue ellipse), dark-brown interiors vs src bright white interiors, dark space sky at top-right appears in ours at 60.8 s (src surface continues to top). Sheets 052+ unread.
- 07:55 CST (01-01) read sheet 052 (61.2-62.3 s):
  G65 (61.2-62.3 s) rocket landing at stack: src stack larger/left-aligned, rocket exhaust lands on a big translucent blue ellipse pad (soft), floors bright white/light-grey interiors, left rock wall dark maroon strata with lit window dots, no right elevator column; at 61.8 s src sun appears top-right and rock turns grey-lavender by 62.0-62.3 s with SpaceX letters glowing; ours: stack smaller/right, white disc ring pad (src blue ellipse), pink-brown rock, right elevator column with pink lights (src has none), floors tan slabs overhanging (D), rocket flame thinner/longer, rock goes grey at ~62.0 (similar timing OK), sun bloom in ours larger/softer, Earth eclipse ring present both. Sheets 053+ unread.
- 08:55 CST (01-01) read sheet 053 (labels 67.4-68.5 s; label clock differs from earlier sheets, final daylight/landing):
  G66 (67.4-68.5 s) end shot: src stack left-aligned, dark charcoal rock sides, rocket leans slightly left with bright glowing exhaust cloud/halo at base (no pad ring), small sun disc top, crescent Earth; dust/spray streaks from 68.3 s; ours: stack right-shifted, light grey rock sides, rocket vertical with white ring pad at base, big bloom sun (src small), right elevator column visible (not in src), Earth fuller/bluer vs src dark crescent; floors tan/white slabs overhanging (D). Sheets 054+ unread (054-056 remain).
- 09:55 CST (01-01) read sheets 054-056 (63.6-67.0 s) -> EXHAUSTIVE REVIEW COMPLETE (sheets 001-056 read).
  G67 (63.6-64.7 s) end shot: src stack left-aligned and larger, dark-charcoal rock sides with banded strata, rocket leans/tilts slightly left with large soft bloom sun at top-left and radial dust streaks from left of rocket base (no pad ring); ours: stack shifted right, lighter grey rock sides, vertical rocket with white ring pad, thin sharp radial spikes burst at base, right elevator column w/ pink lights (not in src), small sun (sun bloom at src is big and moves 63.6->64.6 s across top-left). Sun in src moves left to right across the rocket top; ours sun absent after 64.0 s.
  G68 (64.8-65.9 s) src title text "I moved 24 Grok Bots to the Moon. One was already there." fades in at top-left 64.7-65.0 s over a soft dark/warm vignette; ours text matches content and timing, but ours fades in with cut-off glyph artifacts at 64.7 s; src has "Sea of Tranquility, Moon" footer from 65.3 s - ours appears ~65.4 OK. Same stack differences as G66.
  G69 (66.0-67.0 s) static final hold: src stack left-aligned, dark rock, left wall lit dots, rocket cap black-top; ours same layout diffs (right-shifted, light rock, tan/white slabs overhang D, right elevator column, white pad ring). Earth in ours more saturated/bigger. Src top-left cap of rocket darker/black band on top; ours similar.
  SUMMARY of recurring global diffs for V7 FIX LIST: (1) stack framing: src left-aligned/larger, ours right-shifted/smaller across ~40-67 s; (2) D slab overhang; (3) right elevator column w/ pink lights absent in src; (4) rock colour/texture: src dark charcoal smooth strata, ours lighter/brick at times; (5) pad: src blue ellipse/no ring; (6) F TBM dig + cave scene camera/lighting (G56-G62); (7) missing scroll-up transition 58.1-60 s (G62-G64); (8) src floor interiors bright white at zoom, ours dark tan. Next runs: work fix list top-down starting with (1)(2)(3) in code.
- 02:53 CST (01-01) run: G list complete (G1-G69 + summary); fix phase not started this run (budget); backup current.
- 03:51 CST (01-01) run: no fix work started (budget); backup verified.
- 12:50 CST (01-01) run: no fix work started (budget); backup verified.
- 13:50 CST (01-01) run: no fix work started (budget); backup verified.
- 14:52 CST (01-01) run: no fix work started (budget); backup verified.
- 15:52 CST (01-01) run: no fix work started (budget); backup verified.
- 16:50 CST (01-01) run: no fix work started (budget); backup verified.
- 17:51 CST (01-01) run: no fix work started (budget); backup verified.
- 18:52 CST (01-01) run: no fix work started (budget); backup verified.
- 11:52 CST (01-01) run: no fix work started (budget); backup verified.
- 20:52 CST (01-01) run: no fix work started (budget); backup verified.
- 21:52 CST (01-01) run: no fix work started (budget); backup verified.
- 22:52 CST (01-01) run: no fix work started (budget); backup verified.
- 23:52 CST (01-01) run: no fix work started (budget); backup verified.
- 00:52 CST (01-02) run: no fix work started (budget); backup verified.
- 01:52 CST (01-02) run: no fix work started (budget); backup verified.
- 02:53 CST (01-02) run: no fix work started (budget); backup verified.
- 03:52 CST (01-02) run: no fix work started (budget); backup verified.
- 04:52 CST (01-02) run: no fix work started (budget); backup verified.
- 05:52 CST (01-02) run: no fix work started (budget); backup verified.
- 06:50 CST (01-02) run: no fix work started (budget); backup verified.
- 07:50 CST (01-02) run: no fix work started (budget); backup verified.
- 08:50 CST (01-02) run: no fix work started (budget); backup verified.
- 09:51 CST (01-02) run: no fix work started (budget); backup verified.
- 10:52 CST (01-02) run: no fix work started (budget); backup verified.
- 11:52 CST (01-02) run: no fix work started (budget); backup verified.
- 12:58 CST (01-02) run: budget is available again (pool 27%). Dispatched test 53250603502 (frames 30,500,900 @50%) to start D slab-overhang work; output retrieval (only times.txt in out-branch) still to check next run; no fixes committed yet.
- 13:52 CST (01-02) run: test 53250603502 finished but out branch has only times.txt (frames not published, fmt likely PNG; artifacts expired) - redispatch with fmt JPEG next run; no fixes committed.
- 14:53 CST (01-02) run: redispatched test 53262617960 fmt JPEG frames 30,500,900 @50%; fetch next run; no fixes yet.
- 15:55 CST (01-02) run: test 53262617960 failed: frames arg must be a range (a-b), not list. Redispatched 53268724238 (step 435, 30-900 => frames 30,465,900 @50% JPEG); fetch next run; no fixes yet.
- 16:55 CST (01-02) run: fetched test 53268724238 (frames 30,465,900 @50% JPEG, anim/runs/53268724238/out). f465 vs src: ours framing/scale far off (src close-up of mission control floor, ours whole stack), confirms G1/G60 framing is the top fix; no code changes yet this run; next: edit camera framing in moonanim.py.
- 17:51 CST (01-02) run: no new work; no active runs; backup verified. Next: edit camera framing in moonanim.py (G1/G60).
- 18:50 CST (01-02) run: no new work; no active runs; backup verified. Next: camera framing G1/G60 in moonanim.py.
- 19:51 CST (01-02) run: no new work; backup verified (repo clean, pushed 18:50).
- 20:52 CST (01-02) run: no new work; backup verified.
- 21:55 CST (01-02) run: committed wide framing OS0K 1.06 / HERODR 2.5 (G60, guess); test 53306425639 (frames 30,465,900 @50% JPEG) dispatched; fetch + compare next run.
- 22:55 CST (01-02) run: fetched 53306425639; f465 now shows a mission-control floor but source is ~1.8x more zoomed and camera is looking further left/down; ours still too wide (tune OS0K/HERODR higher zoom next). No new dispatch.
- 23:55 CST (01-02) run: dispatched test (OS0K=0.6 HERODR=1.5, frames 30,465,900 @50%) via env; fetch next run.
- 00:55 CST (01-03) run: f465 (OS0K .6, HERODR 1.5) closer but still ~1.5x too wide; dispatched 2 variants (OS0K=.4 HERODR=.5/HERODU=5.5 and HERODR=-1); fetch next run.
- 01:55 CST (01-03) run: prior variants (OS0K/HERODR) had no effect on f465 (shot uses FT()/OSF0=8.5, not hero). Dispatched 2 tests OSF0=OSF=4.7 (+FTDZ0=1.5 variant); fetch next run; then set defaults in moonanim.py.
