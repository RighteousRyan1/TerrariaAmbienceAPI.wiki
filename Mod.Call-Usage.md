### Note
Using this cool inter-mod feature called `Mod.Call` can be a great way of not having to depend on this mod and still getting the features you normally would, but in tandem, you also lose features if `TerrariaAmbienceAPI` is not enabled.

# Using the Method
First off, you have to get an instance of the `TerrariaAmbienceAPI` mod. Do it by writing this. **DO MAKE SURE YOU ARE DOING THIS ALL IN** `Mod.Load`!

`var nameThisAnything = ModLoader.GetMod("TerrariaAmbienceAPI");`

Now that you have this, you can simply just do `nameThisAnything?.Call(`
Notice the `?` before the `.Call(`. This makes this method only run if `nameThisAnything` is not null, in this case, if `nameThisAnything` is null, the mod is not loaded.

Now that you have this, you can start writing parameters. The `Mod.Call` method expects `params object[]` arguments.

Anyway, with this, there are **9** arguments expected in this Mod's Call method and Constructor.

Direct Arguments (for mod dependency, constructor):
```cs
Mod mod, string path, string name, float maxVolume, float volumeStep, Func<bool> playWhen
```
`Mod.Call` Argument Order
```cs
Path (string), Max Volume (float), Volume Step (float), Playing Parameters (Func<Bool>)
```
The following are the parameters to `ModAmbience`'s constructor.

- `Mod` is the mod associated with the sounds you are inputting. In most cases, since you are using `Mod.Call`, just put `this`.
- `Path` is the path to your ambient track. Do note that your mod's internal name is passed in, for for example, `YourMod/` is prepended before `path`.
- `Name` is the name of this `ModAmbience` track.
- `MaxVolume` is the maximum volume this `ModAmbience`'s ambience track can achieve. Do note that `Main.ambientVolume`/the ambient slider affect this ambience's `volume`. This should always be less than `1f` and more than `0f`, otherwise issues will happen.
- `VolumeStep` is the rate of change in volume depending on when the sound should/should not be playing. This is recommended to be between `0.001f` and `0.01f`. For example: When the sound should be playing, the volume increases by `volumeStep` every tick until the volume is `maxVolume`.
- `PlayWhen` is a variable tracking whether or not this ambience track should be playing or not. If you wish to pass in a method for the bool, pass in the method name as `MethodName` in the example -> `new Func<bool>(MethodName)`. For fields, write `new Func<bool>(() => fieldName)`.

---

The following are the parameters to `FootstepSound`'s constructor.

- `Mod` is the mod associated with the sounds you are inputting. In most cases, since you are using `Mod.Call`, just put `this`.
- `Style` is the `Terraria.Audio.SoundStyle` used with this sound. When the player puts their foot down or lands from being midair, this sound will play depending on whether you are stepping (`stepVol`) or landing (`landVol`).
- `Name` is the name of this `FootstepSound`.
- `StepVolume` is the volume of `style` when the player is walking.
- `LandVolume` is the volume of `style` when the player lands from a fall.
- `TileIds` is an array of `int`s representing Tile IDs. For example, providing `new int[] { TileID.Grass, TileID.Dirt }` will only play the `FootstepSound` when the player is walking on either grass or dirt.

##
That's it! You're ready to go!