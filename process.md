create .dyn parser
spent way to much time trying to reverse engineer the game and how it worked then found this: https://github.com/kylofon/acesofthepacific-enhanced
felt very stupid, but checked my findings against https://github.com/kylofon/acesofthepacific-enhanced. they were nearly the same
Ditched my almost complete effort for https://github.com/kylofon/acesofthepacific-enhanced; no need to create what is already working and well received.
examine how dynamic created their flight world.
map controls to flight.
map flight to camera.
create digital interpreter of planes - ignore names, simply recreate based on known in-game data and that in the manual.
python plane volumizer based on DYN files tested.
the manual contains many typo's.
create modern opengl display engine.
find out what in-game data holds up modern graphics.
created volumetric reconstruction so the original game elements are not lost and we do not have to create every "plane"; we can do this dynamically.
researched cheap game engine tricks for various flight elements (eg: distance, altitude, weather, reflections, lighting, etc.) - too many to remember accurately, but it was a lot.
assimilated AP, INTRO, and PS across 3 variants (disk, cd, and greatest hits version)
removed AP, INTRO, PS dependancies.
Repackaged *.DYN into a .PAK thereby allowing us more control over what the game engine can see.
Removed EMS dependancies.
Compared what actual cheap game engine tricks are actually valid for this game. Ultimately determined that supplementing our improved graphics engine while maintaining the original elements was the best of both worlds and allows a AOTP user to note both the original game elements while appreciating the enhancements. 
created a ruleset that whatever graphic element was changed only resulted in what the player sees and never alters how the game plays - as doing so would ruin the homage of what AOTP was.
created new explosions, smoke, and clouds.
special attention for prop function and visual redesign based on in-game events - we can't have a static circle animation.
reviewed commentary around https://github.com/kylofon/acesofthepacific-enhanced; many voices wanted different HUD, gamepad support etc., these elements were not in the original game; support for those aspects is a modified port not a graphics engine update.
created a new / updated free flight sim based on a single plan with to date discoveries. this allows the user to plan in a modern world and test improvements before connecting to the old game.
added Hollywood to guns - it's the purpose of the game!
planes need to be fat. adjust volume perception.
plug the check of out bullets, explosions, and everything else guns. It's a shooter. This is the best part of the game.

starting integration to base game.

Maximum presentation	Connected
Ship wakes	Connected
Historical terrain	Connected
Runway textures	Connected
Coastal reefs and surf	Initial connection
Vegetation and infrastructure	Next
Aircraft self-shadowing	Pending
Ground and carrier deck shadows	Pending
Touchdown effects	Pending
Contrails and vortices	Pending
Oil leaks and overheating	Pending
Modern cockpit instruments	Pending
Instrument illumination	Pending
Pilot vibration and inertia	Pending
Modern cinematic replay	Pending
