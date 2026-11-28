# HandCannon (Paper 26.2, Java 25)

A comically oversized snubnose revolver (right-click to fire), a cartoon M1-style Tommy gun with a huge drum magazine
(hold right-click for full auto), a chunky sawed-off side-by-side shotgun (right-click for a blast of pellets),
the Pala-Pistol (a slow bolt of light that stuns), the Goo Cannon (a glob of honey that traps), the Holy Blade (a sword with an ankh hilt and animated, glowing edges), a stun grenade, a goo grenade and a
nail-studded baseball bat (hold right-click to wind up a home run), all with 3D models. No ammo, no reloading.

![preview](preview.png)

## Build
No JDK 25 handy? Push this folder to a GitHub repo: `.github/workflows/build.yml` builds the jar and the resource pack
and attaches both to the run (Actions tab, artifacts `HandCannon-jar` and `HandCannon-resourcepack`).
    gradle build            # needs JDK 25; jar ends up in build/libs/
Drop the jar in `plugins/`.

## Resource pack
    python3 tools/make_pack.py handcannon-resourcepack   # needs Pillow; writes handcannon-resourcepack.zip, prints its sha1, writes preview.png
Host the zip at a public URL, then set `resource-pack.url` and `resource-pack.sha1` in `plugins/HandCannon/config.yml`
and run `/hc reload`. Players are asked to accept it on join (`/hc pack [player]` resends it).
Without the pack the gun shows as a missing-texture block.
Set `FINISH` at the top of the textures section to `stainless` (bright frame, dark cylinder), `blued` or `black`.

The model is built from boxes in `tools/make_pack.py` (barrel points north, grip at the back). How it sits in first
person, third person, the inventory and item frames is the `DISPLAY` table near the bottom of the geometry section:
change a rotation, nudge or scale, re-run the script and re-host the zip.

## Commands
    /hc give [gun|tommy|shotgun|pala|goo|holy|flashbang|googrenade|crowbar|bat] [player]   give a Hand Cannon (default), Tommy Gun, Double Barrel, Pala-Pistol, Goo Cannon, Holy Blade, Stun Grenade, Goo Grenade, Tactical Crowbar or Nail Bat (op)
    /hc reload              reload config.yml (op)
    /hc pack [player]       resend the resource pack (op)
Permission `handcannon.use` (everyone by default) is needed to fire.

## Shooting
Right-click (air, blocks or point-blank on a mob) fires a hitscan shot: big muzzle blast, smoke trail, block chips or
crits where it lands. Hits do `damage` (x `headshot-multiplier` at head height) and shove the target; the shooter gets
pushed back and their view kicks up. The cooldown shows as the sweep on the item. All of it is in `config.yml`.

## Tommy Gun
Hold right-click for full auto, about 10 bullets a second: 10 damage (five hearts) each, with a little spread. Its settings are under `tommy:` in `config.yml` and apply right away.

## Double Barrel
Right-click fires a blast of 8 pellets with a one-second wait between shots. Anything caught in the blast takes
10 damage (five hearts) however many pellets hit it, and gets shoved harder the more pellets land. Settings are
under `shotgun:` in `config.yml`.

## Pala-Pistol
Right-click fires a glowing bolt of yellow light that flies slowly (you can watch it go) in a straight line. It does
no damage: whatever it hits is zapped and stunned for 3 seconds. It can't move, jump or attack, and little arcs of
lightning crackle over it, with sparks and a soft crackle, until the stun wears off. Misses fizzle out against blocks
or after 48 blocks. Settings are under `pala:`.

## Goo Cannon
Right-click lobs a glob of honey that arcs like a thrown snowball. It does no damage: whatever it hits is encased in a
honey-block shell and can't move, jump or fall for 3.5 seconds. A trapped player can mash Shift to break out early
(12 presses; a progress bar shows on the action bar). The canister's goo uses Minecraft's own honey block texture.
Settings are under `goo:`.

## Holy Blade
A sword whose handle and hilt are an ankh, with a cut ruby set in the loop and the blade rising out of it. Its edges
and tip are lined with thin radiant light that dims and brightens and glows in the dark, and a gleam sweeps along the
steel (both are animated textures). It swings like a vanilla sword and does 100 damage (fifty hearts); every hit
flares with light. Damage and speed are stamped on each sword when it is given (`holy:` in `config.yml`) and are
kept out of its tooltip. `/hc give ankh` still works.

## Flashbang (Stun Grenade)
A roleplay item, given with `/hc give flashbang` (`grenade` also works). Left-click pulls the pin and starts a
3-second fuse (a countdown shows on the action bar); right-click throws it in an easy underarm lob straight ahead,
no aiming. It tumbles and rolls, and when the fuse runs out it pops: a big burst of sparkles, light and smoke, then
several more flurries of sparkles with twinkling crackles over about a second and a half while the area glows and
fades. Held too long, it pops in the hand just the same. It never affects anyone: no damage, blindness, nausea or
screen flash. They stack to 16; each pin pulled and popped uses one. Settings are under `grenade:`.

## Goo Grenade
A corked glass flask of goo, thrown like a snowball (one from the stack; they stack to 16). It smashes where it lands
and leaves a honey puddle about 3 blocks across in every direction for 8 seconds. Anything standing in it walks at a
quarter of its usual speed and can barely jump until it wades out; it does no damage. Settings are under
`goo-grenade:`.

## Tactical Crowbar
A red crowbar with a rail clamped near the top carrying a holographic sight and a flashlight (its lens glows), and a
flashbang taped to its back (a small copy of the Flashbang's own model). A melee weapon: 10 damage (five hearts) per
full-strength hit, about an axe's swing speed, with a metal clang on every hit. Damage and speed are stamped on each
crowbar when it is given (`crowbar:` in `config.yml`). `/hc give crowbar`.

## Nail Bat
Left-click is a normal hit: 10 damage (five hearts) at full strength, a bit under one swing a second.
Hold right-click to wind up (the bat goes up over your shoulder); after a second there's a ding, and letting go
swings a home run: 10 damage and whatever is in front of you goes flying with a cloud trail. Let go early and
nothing happens. Left-click damage and speed are stamped on each bat when it is given (`bat.damage`,
`bat.attack-speed`); the rest of `bat:` applies right away. The bat is a stick underneath, so it is kept out of
crafting grids and furnaces.
