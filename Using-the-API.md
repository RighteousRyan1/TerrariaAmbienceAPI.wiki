# The Basics
Using this mod is relatively simple- inherit from the `ModAmbience` class and start overriding properties and methods.

## Properties

`IsPlaying` - A `bool` returning whether the volume of the current `ModAmbience`'s `Volume` is greater than `0f`. This is `get` only and not overridable.

`Name` - a `string` of what the `ModAmbience`'s name is. Be sure to set this if you want to easily view and debug. This is `get` only and overridable.

`WhenToPlay` -  a `bool` returning when this `ModAmbience`'s volume should start increasing, thus allowing the player to hear it. This is `get` only and overridable. Be sure to set the value otherwise your `ModAmbience` will **never** play!

`VolumeStep` - A `float` value returning the amount of `%` you want the `ModAmbience`'s volume to increase or decrease depending on whether you are meeting the requirement of `WhenToPlay` or Terraria does not have focus. This is `get` only and overridable. You don't particularly have to override & assign this because it defaults to `0.0075f`.

`Sound` and `SoundInstance` - Be **absolutely** sure you set these in `Initialize()` otherwise your mod will throw errors once `Mod.PostSetupContent()` is called!
Simply assign these by doing:
`var mod = ModContent.GetInstance<T>();` Make sure `T` is replaced with your mod's class.
`Sound = mod.GetSound("Path/To/Sound");` Your mod's path is prepended to this string.
`SoundInstance = Sound.CreateInstance();`
There you go!

### Methods

`UpdateActive()` - This code is ran specifically when is `IsPlaying` is true.

`Initialize()` - Initialize things when `Mod.Load()` is called.

`SaveAndQuit()` - Run things like resetting variables such as volume (this `ModAmbience`'s volume decreases automatically in the menu) once the player saves and quits the world.