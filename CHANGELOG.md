# Street Heat changelog

Version rule: bump the MINOR number (1.7.0, 1.8.0) for new features and bundles,
and the PATCH number (1.6.1, 1.6.2) for fixes. The version lives in one place:
`const VERSION` near the top of the main script in index.html.

## v1.29.0 (2026-12-09)
- Shop cosmetics drop (items flagged nw:1): paints nightshade, copper, arctic, sunfade (anim 'fade', stops -> gradTex), carbon (anim 'carbon', paintCarbonTex), aurora (anim 'aurora', scrolling gradient + emissive); decals sharkbite, splatter, retrowave, hexplate, blades, comet; wheels rosegold, blade, triblade, toxicw, frost; smokes sunset, cotton, embers, ink, aurorasm (new SMOKE_MIX entries); shop-buyable underglows gsunset/gred/gice and nitros nviolet/ngold/nwhite.
- Aurora Pack bundle (aurorapack). TYPE_NAME covers glow/nitro/trail.
- Shop: NEW ARRIVALS row (newArrivals(), appended to FEAT so buy/try reuse data-feat); featured() skips nw items; FX items use iconFor in shop cards, bundle chips and try-on list; nitro try-on shows flames.

## v1.28.0 (2026-12-08)
- Touch button redesign: glass round buttons with colored rims (--c rgb var), SVG icons + labels, press scale/glow. Gas is a 100px circle with an SVG nitro ring (#gNos, gasNos(me,cap) called next to the #nos meter).
- Double-tap gas = nitro: a short tap then a press within 300ms sets NSRC.gas (keys.nitro=1, #bGas.boost pulse, vibrate) until gas is released; NOS button (NSRC.btn) still works. ctlReset() replaces the old .cb dn reset. One-time #gasTip (localStorage sh_gasTip) at race start.

## v1.27.0 (2026-12-06)
- Thumb wheel sensitivity settings (shown in Settings when steering = Thumb wheel, #stWheelSet): prefs.ws 1-10 (default 5 = old 62px full lock; full = 62*1.25^(5-ws)), prefs.wdz off/small/big centre dead zone (.08/.18, rescaled), prefs.wret snap/smooth (250ms ease back). Try-it wheel #wsTw with a steering bar. wheelOut(dx) + wheelPad(el,setV) replace the old #bWheel handler. Saved in S.prefs (cloud save).

## v1.26.0 (2026-12-05)
- Campaign missions 1-5 (missions.js: misSetupStory + MISSIONS table, routed from misSetup when mission!=='flight'). Missions are listed in order 1-6; each unlocks after the previous one is passed (campUnlocked).
- 1 Wheelman (night): pick up Mari at the Night Market, lose 3 Vultures (170m for 5s, fail if boxed in), drive to the Hideout.
- 2 Hot Delivery: swap into the gold Ember One at the junkyard, deliver to the docks under 50% impact damage, then lose the cops (setup).
- 3 Armored Run: ram the Vulture Secure truck on the freeway (150 armor) before it reaches x=390; slow-motion explosion, grab the ledger case.
- 4 Clean Getaway (night): APB, use the Free Ride car wash cutscene (frWashStart) to repaint, then sneak to the Hideout (suspicion meter near cops, roadblocks).
- 5 Rail Rush: beat the express monorail to the station.
- Mission fail reasons shown on the results screen; music level per mission stage (M.mlvl).

## v1.25.0 (2026-12-05)
- Campaign mode (MODES 'campaign' -> evTab 'campPick', campRender, CAMPAIGN list). Story: Seven (car #7) drives for Mari Vega's Ember Crew vs the Vultures and Captain Draven. Missions 1-5 listed as Coming soon.
- Mission 6 Last Flight Out (startMission -> startModeNow('cops',{role:'racer',mission})): misSetup at end of setupCops, finishCops -> misEnd. Start south side, heat 2, 2:00 to reach the airport (orange route on minimap + beam). Ember Cargo plane (cgBuild: high wing, 4 turboprops, T-tail, rear ramp + upper door) rolls west on the runway at 26 m/s once you're on the airport pad or time is up; lifts off at x=-300. Ramp/hold drivable via R.groundFn wrapper (cgGround), cops shoved off the ramp (cgCollide). Aboard: car reparented into the hold, hold camera then runway camera, letterbox, MISSION PASSED 2500 first / 600 replay (S.camp.done). Fail: busted or missed the flight. Crew radio box (misRadio). Airport airliners stay parked during the mission.
- Mission music (mismusic.js): live Web Audio, one track per mission in MM_THEMES with intensity matched to the mission (levels 1-3, minL/maxL, vol), win/lose stings, hooked into musicTick via mmTick. Respects mute / music off.
- Armored Run groundwork (atruck.js): Vulture Secure armored truck model, atExplode slow-motion explosion (fireball, shockwave, plates, wheels, doors, cash storm, hull roll), R.timeScale via atSlowTick in loop, atCam orbit. Not used until Mission 3 is built.

## v1.24.0 (2026-12-03)
- Cops & Racers (racer role) much harder to escape: 3 cops at start, cop top speed = player x0.98-1.03, wider sight (80+10*heat m, same street 360m), radio (R.radioT) shares your position for 4+2*heat s, cops lead your position, rubber-band up to 1.3x when far. Heat level R.heat 1->3 every 40s: reinforcements every 16/12/9s up to 5/7/9 cops (spawn within 300m), roadblocks via frRoadblock at heat 2/3 (frRbHold/frRbTick now check R.wanted||R.heat). Bust when a cop is <9m and you're <10 speed, or 2 cops <12m and <15 speed. Survive 2:30, escape bonus 750. HUD shows HEAT stars.
- Cops & Racers now uses the Free Ride city: setupCops always setCity(12); FW = shared world flag, FR = Free Ride rules only. C&R uses frWorldInit (peds, sky, fixed time of day from the night option) instead of frInit, and R.spots is nulled outside Free Ride. Any Free Ride map change now shows in C&R.
- City name: const CITY_NAME='Los Ardientes' (next to VERSION). Full map title, HUD area label, mode menus, new welcome billboard (boardTex 6, BOARDS=7).
- Los Ardientes International Airport on the north shore (apLayout/buildAirport/updAirport/apCollide): pad x -430..390, z -490..-722, runway z -680, taxiway z -630, gates x -262/-192/-122, terminal, tower, 3 hangars. Ardiente Air jets (lathe body, swept wings, podded engines): 2 cycle land -> gate -> board -> push back -> taxi -> take off, 2 parked. Jet bridges, stairs + boarding passengers, baggage train, jet blast, plane collisions, railing gaps at x -160/60, AIRPORT spot in Free Ride. Two north ships moved out of the airport.

## v1.23.0 (2026-12-02)
- Pit Bay: new pre-race screen (#prep, prepRace) between picking a race and the loading screen. Used by the event list, Tracks tab GO / ghost races and cup rounds; Race Again / Restart and online races skip it.
- Slow cinematic camera shots of the car (9s each, fade to black between, letterbox + vignette): front 3/4, wheel detail, side profile, rear 3/4, nose, overhead, tailpipes, low sweep. Tap to change shot.
- Buy upgrades in the Pit Bay: the camera cuts to that part (drivetrain, tire tread, ride height...) with sparks, flash and an INSTALLED stamp; engine revs, nitro flames, tires spin, suspension bounces.
- Heat Rating (100-600) from total upgrade levels.

## v1.22.1 (2026-12-01)
- Loading screen: once the track is built the live 3D view stays at least 2.8s (was 0.9s, which on phones meant a half-second flash because the build used up LD.min). Bar fills to 70% during build, then to 100% across the live view. The 2.8s countdown only starts after the live camera has actually rendered 3 frames (first frame can stall for seconds on iPhone while shaders compile); 8s fallback.

## v1.22.0 (2026-11-30)
- Mauler Monster Truck Pack (monsterpack): body monster (custom builder buildMonster, monsterWheel balloon tires with chevron lugs, solid axles, coilovers, hood blower, light bar, whip flag), paint volt, decal claw, wheel chomper, smoke mudspray, ENG monster, CK_THEME.monster (centre seat, round wheel, roll cage)
- Fix: garage list filter used !it.custom, hiding every custom-built body (tank, bus, excav, ratrod, buggy, orbiter, sleigh); now only custom===1 (user uploads) is filtered

## v1.21.0 (2026-11-30)
- Power-ups from golden crates (S.pu counts, loot type 'pu', always rollable): Speed Boost x2 and Slippery Road x2 (common), Slow Down and Double Earnings (uncommon), Double Crates (rare)
- Race HUD #puTray buttons; Speed Boost = 3s at 1.32x top speed; Slippery Road drops 3 oil slicks that spin out bots; Slow Down slimes all opponents to half speed for 4.5s
- Double Earnings / Double Crates switch on at race start and are used up only when the race is finished
- Offline races only (not online, ghost or cups); using one skips the leaderboard submit; bots never use them

## v1.20.2 (2026-11-30)
- Android: PLAY SIDEWAYS button on the portrait #rotate screen (non-iOS only). Tries fullscreen + screen.orientation.lock('landscape'); if the phone stays portrait (auto-rotate off) it sets html.rot90, which turns body 90deg with CSS, and remembers localStorage sh_rot=1 so later loads open sideways
- The ROT script (right after #rotate) remaps window.innerWidth/innerHeight, MouseEvent/Touch clientX/clientY and getBoundingClientRect while rotated, so all game code keeps landscape coordinates; vw/vh CSS rules get swapped overrides

## v1.20.1 (2026-11-30)
- Real circuits: pit building now placed on the straightest stretch near the start line and each block is skipped if any corner comes within hw+wallX+2.5 of the track (Nordschleife start curve had blocks on the road)

## v1.20.0 (2026-11-30)
- Online spectate: in party Race/Elimination, finishing or being eliminated sets R.meDone (race keeps simulating, own car hidden) and starts specBegin(); Derby does the same when wrecked. #specBar cycles remote humans still going (specLeft), camera/HUD follow R.specC.
- When no humans are left, specEnd shows results to everyone and netBackCount auto-returns to the lobby after 10 s.
- netRecv applies the remote finished flag (4) and hides finished+out cars (8); a member whose presence drops racing mid-race counts as left. Host bots no longer freeze when the host finishes.

## v1.19.0 (2026-11-29)
- 5 real race circuits in the Tracks tab after the regular tracks (always unlocked, REAL CIRCUIT tag): Nordschleife (20.7 km, 1 lap), Spa-Francorchamps, Monza, Suzuka (1 lap), Laguna Seca (2 laps). Events c_nord/c_spa/c_monza/c_suzuka/c_laguna with `circuit` key, pushed to EVENTS after TRACKS (not in cups/unlock chain)
- Layouts from OpenStreetMap (ODbL, via WebSim de-20832 and opentrackdata, direction/start fixed against f1-circuits), elevation + terrain grid from AWS Terrain Tiles; baked into CIRC_DATA (~87 KB varint strings)
- `N` is now `let`: buildRaceScene sets it per circuit (~4.5 m spacing, Nordschleife 4599 points) and dispatches buildCircuitRace (real terrain tiles, tree-line walls + instanced trees, armco, corner curbs/gravel, real corner name boards with sponsor names removed, pit building, start gantry, Suzuka crossover bridge)
- AI on circuits uses circAiSpeed (curvature grip limit + braking distance) and the earth unstuck reset; circuits are always daytime

## v1.18.2 (2026-11-29)
- Loading screen picture is now a LIVE render instead of a snapshot: once the track is built the main loop renders R.sc with LD.live.cam (slow 4s dolly, ldCamTick) behind a transparent #loading.live, and body.ldLive hides #hud/#ctl. The v1.17.1 render-target snapshot still showed nothing on iPhone.
- ldShow clears pending hide timers (LD.tm/LD.tm2)

## v1.18.1 (2026-11-30)
- Earth races: race walls (red/white barriers + cones) auto-placed where every side street leaves the route (T.bars, solid via W.collide), so the route is the only way through; invisible corridor tightened (wallX 30 -> 6.5)
- Orange guide arrows painted down the race route
- Player is put back on the route if wedged off-route for 2.2 s with gas held

## v1.18.0 (2026-11-29)
- New EARTH game mode (MODES 'earth' -> earthPick tab): real places built from Overture Maps / OpenStreetMap data, baked into EARTH_DATA (~43 KB varint strings)
- Buckley, WA: 1 mile square centered on Hwy 410 & Main St; 1,671 building footprints with real heights, 397 named streets, streams/ponds, parks/lots; pitched roofs on houses, brick storefronts with awnings and generic signs on downtown Main St (no real business names), trees, street lights, road-closed barriers at the edge, Mt. Rainier in its real direction
- Free roam (setupEarth): street-name HUD, map minimap, coins banked on quit; building footprint collisions
- Two route races through real streets (EVENTS e_buck_main Main Street Loop, e_buck_410 Highway 410 Run, 2 laps): buildEarthRace + T.earth; AI gets short look-ahead, corner slowdown and an unstuck reset; race minimap shows the town
- Wall textures snap to whole floors so windows are never cut off; brick/stucco colors baked into textures

## v1.17.1 (2026-11-29)
- Loading screen picture now renders into a WebGLRenderTarget + readRenderTargetPixels (same as frPlacePic) instead of drawImage on the WebGL canvas, which came back blank on iPhone Safari

## v1.17.0 (2026-11-29)
- Loading screen replaces the "BUILDING TRACK…" overlay (#loading): track name top-left (kind, difficulty, laps, Night/Rain), full-bleed snapshot of the built track (ldSnap renders the scene from behind the grid after ~4 frames), track outline map top-right, 18 rotating tips + loading bar
- Shown for startRace, startMode and replays (ldRun); stays up ~2.6s then fades; countdown frozen while ldHold()
- Online races keep their own sync wait screen
- Derby dirt floor gets polygonOffset so it never z-fights with the grass plane

## v1.16.0 (2026-11-29)
- Per-track world leaderboards: tapping a track opens a sheet (#tdM) with your best, world rank, START RACE, RACE #1 GHOST and the top 25 times
- New Supabase table streetheat_times + RPC streetheat_submit_time (keeps only the faster time); best runs upload with a 10Hz ghost path (~30KB)
- Ghost races: just you vs a translucent blue ghost of a leaderboard run (tap a row to pick whose), live ghost gap timer, ghost dot on the minimap; no unlocks, prize x0.6
- Ghost bonus coins: +300 first time beating a ghost run, +75 repeats, double for the #1 ghost

## v1.15.0 (2026-11-29)
- Godly crate opening sounds (crSndX, all Web Audio synth with a reverb/compressor bus): rising detuned drone with opening filter, a whoosh synced to the crate spin speed, accelerating heartbeat thumps, climbing sparkle pings
- Per-rarity layers: Rare crystal pad, Epic choir (formant-filtered saws), Legendary double choir + organ sub + timpani roll
- Colour-change chord stabs; explosion = noise sweep, crack, sub drop, choir hit, bell cascade (thunder for Legendary)
- New pop/chime sounds for Common and Uncommon

## v1.14.0 (2026-11-28)
- Golden Gold Rush map: gold brick road (goldRoadTex), gold/brown curbs, gold walls, stronger gold terrain tint, gold rocks and shoulder
- Floating gold dust particles and a big golden sun sprite; warmer sun light and sky
- Gold Rush always runs in daylight with no rain; 170 gold ore boulders (was 80)

## v1.13.0 (2026-11-28)
- Phoenix upgrade: tail-feather rear wing (7 fanned feathers with glowing edges), side scoops, front splitter with glow edge, slanted fire headlights + front glow strip
- Ember trail (SMOKE_MIX.ember) while driving; rebirth fire ring + phoenixCry() synth on nitro start (rising edge in fxTick)
- New engine sound 'Phoenix Scream V12'
- Phoenix Fire paint (anim flamegrad: red->gold gradient mapped along car length), granted with the Phoenix; migration grants it to existing Phoenix owners

## v1.12.1 (2026-11-28)
- Fix: Phoenix front wheels poked through the hood and black wheel liners showed (raised front profile, wz 1.5, wr .37); glowing side stripes and vents moved between the wheels

## v1.12.0 (2026-11-28)
- New track Gold Rush (event goldrush, env canyon + gold:1): gold-tinted terrain, gold ore boulders, timber mine headframes; unlocks after Neon City
- Golden crates: 8 per Gold Rush race (makeCrate, light beacon), HUD #crateBox, results row; opened after the race in #crateFx (own WebGLRenderer)
- Crate opening: common/uncommon hop + lid pop; rare/epic/legendary float, shake, seams glow blue->purple->gold, then burst into planks + golden flakes; "You Found <name>!"
- Crate-only rewards (season:1,crate:1, GOLDEN CRATE label on garage cards); no duplicates (crRoll picks unowned, falls back a tier; coins never run out); odds 52/26/13/7/2
- New equip slots + garage tabs: Underglow (4 neon colours), Nitro (flame colours), Trails (Light Trails, Lightning Trail, Ghost Mode)
- Prism (hue-cycling) and Lava (pulsing crack glow) paints, Flame Wheels, Phoenix hypercar (glowing panels, flame wings on nitro, Inferno V12)
- Every car now shows nitro flames when boosting (fxBuild/fxTick/fxCar)
- Crate-only items kept off bot cars

## v1.11.1 (2026-11-28)
- Fix: nav ribbon chevrons pointed backwards (frNavMesh plane rotated +PI so arrows and scroll face the travel direction)

## v1.11.0 (2026-11-28)
- Free Ride full-screen map: tap the minimap (or press M); districts, roads, freeways, monorail, all places with non-overlapping labels; +/- zoom and drag; game pauses while open
- Place cards with a 3D picture rendered from the nearest road, area name and distance
- Directions: road-grid route (R.nav), blue chevron ribbon on the road, route on minimap + map, turn-by-turn box (#frNav), auto re-route when off route, arrival message

## v1.10.0 (2026-11-28)
- Free Ride car grime: R.dirt builds as you drive; overlay meshes (dirt/soap/wet) with box-projected UVs
- Suds Car Wash rebuilt with a drive-in cutscene: letterbox, 4 camera shots, pre-soak, side + top bottle brushes (instanced foam fingers), rinse, dryer blow-off; tap to skip; +3 coins (once a minute)
- Hideout lot (Old Town): Street Eats food truck + picnic tables + string lights, container yard, covered project car, back parking lot, graffiti wall with up-lights
- Camp under Freeway 12 (block 1,4): tents, tarp shelter, carts, barrel fire, people, trash, mud puddles on faded dirt, bushes around it
- Rusty's Salvage junkyard (block 0,3): wrecks, crushed cubes, tyre pile, swinging crane with magnet, car crusher
- Starlight Drive-In (block 3,1): 7 original canvas movies, a different one each in-game night; marquee, snack bar, projector beam
- Night Market under Freeway 12 (block 3,4): 4 food trucks, tables, string lights, crowd

## v1.9.3 (2026-11-28)
- "Name is taken" in Pick Your Racer Name now offers THAT'S ME · SIGN IN (opens account sign-in), for players whose device got signed out

## v1.9.2 (2026-11-28)
- Replay TV/low cameras no longer spawn under the road on hilly tracks (Alpine Pass): placed above the terrain and raised until the car is in clear view; all replay cams floored above the ground

## v1.9.1 (2026-11-28)
- Shop featured items, bundle item chips and the try-on list use 3D renders (pictures for the open screen render first)
- Preset rename moved into the top input (SAVE NAME / CANCEL) so the iPhone landscape keyboard doesn't cover it; inputs 16px to stop iOS zoom

## v1.9.0 (2026-11-28)
- Account avatar opens a player profile: car render + 12 stats (race wins, cups won, coins earned, times busted, races played, podiums, derby wins, cop escapes, best drift, top speed, distance, online wins); tracking starts now, wins/cups seeded from old progress
- View other racers' profiles from Friends, the party lobby, or the new Top Racers board (sort by wins, level, cups, coins)
- Supabase: streetheat_profiles.stats jsonb (+ generated lb_cups/lb_coins, indexes); custom decal/wrap images stay private
- Car presets: name and save the current look (+ suspension tune), load/rename/delete, up to 24, saved with the account
- Garage item cards are 3D renders (wheel close-ups, soft smoke clouds) with an All / Owned filter

## v1.8.1 (2026-11-28)
- Garage: Account button (racer initial + level badge) opens the Account page
- Sound toggle moved into a gear menu with Settings

## v1.8.0 (2026-11-28)
- Free Ride cops: wider sight range, radio each other your position, much harder to lose
- Cops set up roadblocks (two cruisers plus breakable barriers) ahead of you while wanted
- Ambient cop life: cops chase down speeding NPCs and pull drivers over, officer walks up and talks to the driver
- Freeway ramps shortened so they no longer block the last cross street
- Removed the neon sign blocks from the Neon District buildings

## v1.7.0 (2026-11-28)
- What's New button in Settings
- Version number on the title screen

## v1.6.0 (2026-11-27)
- Accounts with email sign-in and cloud save, rename, admin tools
- Settings: steering buttons/wheel/mouse, minimap options, key binds
- Host custom rules for online parties (head start, damage, collisions, catch-up, nitro, upgrades)
- Custom decal and wrap upload
- Fixes: drift button now really drifts, economy rebalance, crowd lag on GP

## v1.5.0 (2026-11-27)
- Online mode picker: play Derby, Elimination and other modes with your party

## v1.4.2 (2026-11-27)
- Fixed downhill bounce

## v1.4.1 (2026-11-27)
- Online races now start at the same time for everyone

## v1.4.0 (2026-11-25)
- Christmas season challenges: sleigh, holiday decal, snow smoke, presents on track

## v1.3.0 (2026-11-25)
- Bedrock Excavator Pack

## v1.2.0 (2026-11-25)
- Homeroom Bus Pack

## v1.1.0
- Bulwark Tank bundle with moving treads

## v1.0.0
The base game:
- Career events (Harbor, Coast, Canyon, Alpine, Neon, GP) and cups
- Modes: Derby, Elimination, Cops, Free Ride, Stunt
- Garage, shop, upgrades, suspension tuning, try-on, replays, first-person cockpits
- Bundles: Street Starter, Gold Rush, Night Runner, Formula Pack, Stiletto, Orbiter, Lowrider, Kaze Drift, Rally Legend, Rust Bucket, Sandstorm
- Online parties (up to 4) and friends
