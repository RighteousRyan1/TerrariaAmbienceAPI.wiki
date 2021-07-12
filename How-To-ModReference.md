Before we start, do note that `Mod.Call` can be used in case you do not want to make players enable this mod while playing yours. This can be advantageous.

# Adding the Assembly Reference
In order to be able to add your sounds, you must get the `.dll` file. Click [here](https://cdn.discordapp.com/attachments/743141999846096959/847504410032341032/TerrariaAmbienceAPI.dll) to download it.

Once you have that, you can open Visual Studio. **Visual Studio Community 2019** is recommended, as it is an IDE.
Once you are in there, find this:

![](https://cdn.discordapp.com/attachments/743141999846096959/847505987418193950/image_-_2021-05-27T110427.826.png)

This is your list of Dependencies, containing Analyzers, Assemblies, and NuGet packages.

Once you click the drop-down, you will want to view your **Assemblies** from the **Assemblies** drop-down.

![](https://cdn.discordapp.com/attachments/743141999846096959/847506270977654834/image_-_2021-05-27T110717.919.png)

Be sure your assemblies contain:

`Ionic.Zip.Reduced` `log4net` `Microsoft.Xna.Framework` `Microsoft.Xna.Framework.Game` `Microsoft.Xna.Framework.Graphics` `Microsoft.Xna.Framework.Xact`
`Mono.Cecil` `Mono.Cecil.Mdb` `Mono.Cecil.Pdb` `MonoMod.RuntimeDetour` `MonoMod.Utils` `MP3Sharp` `Newtonsoft.Json` `NVorbis` `ReLogic` `Steamworks.NET` `System` `System.Core` `System.Data` `System.Drawing` `System.IO.Compression.FileSystem` `System.Numerics` `System.Runtime.Serealization` `System.ValueTuple` `System.Xml` `System.Xml.Linq` `Terraria` `TerrariaHooks`

Whew! That was a long list! Do make sure that all of these are present otherwise your mod will most likely fail to compile.

## Adding a `lib` Folder

Once all of that is checked and accounted for, you are going to have to navigate to your mod's folder inside of your `Mod Sources` folder.
When there, create a new folder by doing `right-click -> New -> Folder`

![](https://cdn.discordapp.com/attachments/743141999846096959/847506941663641630/image_-_2021-05-27T110955.765.png)

Now, rename this folder to `lib`

![](https://cdn.discordapp.com/attachments/743141999846096959/847506953621078046/unknown.png)

You now have your `lib` folder setup.

Now, move your `.dll` file for `TerrariaAmbienceAPI` to the new `lib` folder.
View the gif on how to [here](https://cdn.discordapp.com/attachments/743141999846096959/847517344753516544/6ff85406ae224229cf53d91c39395a86.gif).

## Completing the Process
Now, with the `.dll` file in the `lib` folder, our next step is to right-click on the **Assemblies** drop-down. Once you do that, you will want to click 
**Add Assembly Reference** as shown here.
![](https://cdn.discordapp.com/attachments/743141999846096959/847506496446529616/image_-_2021-05-27T110810.316.png)

Once you've clicked on that, you should see this:

![](https://cdn.discordapp.com/attachments/743141999846096959/847508045645742160/image_-_2021-05-27T111420.902.png)

You will then click browse.

Navigate to the `lib` folder with the `.dll` in it. Once you click it, click `Add`, then click `OK` on the Visual Studio Pop-up UI.

Congratulations! You can now do stuff with the Terraria Ambience API! To be sure it works, check the assembly references page or try using/importing a namespace from it by typing `using TerrariaAmbienceAPI` into a `.cs` file. 

![](https://cdn.discordapp.com/attachments/743141999846096959/847508531019120670/image_-_2021-05-27T111615.686.png)

Now that this is out of the way, visit the [Using the API](https://github.com/RighteousRyan1/TerrariaAmbienceAPI/wiki/Using-the-API) page to make your own ambient tracks for your mods!

Happy modding!