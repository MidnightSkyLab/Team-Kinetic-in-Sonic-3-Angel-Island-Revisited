# Changelog
# Version 1.12 (8/9/2026)
## Ice Platforms
- Player can no longer take damage when hitting the ceiling on an ice platform
  - This was a problem in the beginning of Hydrocity Zone 2 where players could accidently kill themselves when spawning platforms in tight spaces.

## Bugfixes
- Fixed softlock in Hydrocity Zone 2 after standing on ice platforms when act 1 ends. (Hopefully)
- Fixed a bug where you could clip through the floor while standing on ice platforms after beating Carnival Night Zone 1's boss

# Version 1.11 (8/4/2026)
## General
- Removed "Shield Abilities"
  - While it is nice to have this in reference to his SRB2 counterpart, this feels really unnecessary to have. Consider that we are working with Sonic 3, having shield abilities on characters that isn't Sonic feels out of place. Plus, better off to wait for a mod that allows shield abilities for everyone. Don't ask me to do it.
- Removed Hyper Dash for Hyper Dirk
  - Not only Hyper Dash feels unnecessary to have, but it does make Hyper Dirk feel overpowered. We want the hyper form to feel strong, but balanced at the same time. Having three times the amount of duration for ice surf is powerful enough.
## Ice Surf
- Ice surf speed has been nerfed. Thanks Dynamic Lemons.
  - After a while of thinking it over, we thought that ice surf felt a bit overpowering when you are normal. With the nerfs, the ice surf feels like a combination between Tails' fight and Knuckles' glide. Besides, I want my characters to feel like they belong in the game as it did in the 1990s. It's how it was with the trio in Extra Character Framework, and I want to accomplish the same thing here.
## Bugfixes and Tweaks
- Prevented sound spam for ice shards
- Updated mod icons and save data icons
  - I forgot to apply the 36 index rule to those sprites. Whoops!

# Version 1.10 (7/31/2026)
## General
- Removed DEMO from Team Kinetic
  - I think I'm at a point where I shouldn't be calling this a demo, and the characters will come up one by one when they are good and ready.
- Updated sprites so they are more accurate to Sonic 3's multiple of 36.
- Reorganized some scripts by putting some pieces into their own lemon scripts.
  - For more organizations and conveniences.

## New Features
- Added in Shield Abilities
  - Dirk can now use the shield abilities if the option is on, and by pressing the jump button with no directional inputs if you obtain an elemental shield.
- Added in SRB2 sounds as alternate sounds
  - As an option, you can now swap between Sonic 3 and Knuckles and Sonic Robo Blast 2 sound effects. SRB2 styled sounds by VAdaPEGA.
 
## Ice Platforms
- Adjusted collision size and pivot point.
- Platforms now float to the water surface if spawned underwater.
  - Welcome to the ice age. Thanks Glentopher!
- Added bounce physics to the ice shards.

## Ice Surf
- Reworked controls
  - Ice Surf is fun, but we felt like it could be a lot better to be used. Complete with new surf sprites and behavior, Ice surf should now be twice as fun to control. Thanks Dynamic Lemons!
- Brand new Ice Surf trails
  - No more generic oval shapes. Ice Surf now looks like a proper surf trail. Includes new directional trails too!
- Better air control after surf canceling

# Bugfixes and other Tweaks
- Updated RenderQueues.
- Updated Ice Shine visuals.
- Fixed one of the teetering animations.
- Rewritten level end code when on ice platforms.
- Fixed Boss Top Rocket spawn issue if the player ice surfs before floor collapsing in Marble Garden Zone act 2's boss fight.
- Fixed an issue where the ice platforms get stuck in its vanishing state when being carried by various zone objects.
- Tons of quality of life fixes.

# Contributors
- Dynamic Lemons (Provided so much quality fixes that made Dirk more fun to play) 
- Glentopher (Provided some cool additions)
- VAdaPEGA (Sonic Robo Blast 2 styled sounds that were also used in the SRB2 Team Kinetic mod)

# Version 1.00 (7/11/2026)

- Initial Release
