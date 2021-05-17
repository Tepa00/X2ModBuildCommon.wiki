Asset cooking is a process that can yield great benefits but it's an advanced technique so to use it correctly (and to avoid making the situation worse) you must understand the [theory behind it](https://www.reddit.com/r/xcom2mods/wiki/wotc_modding/cooking). Note that that article was written before a workable way to cook mod assets was found.

> **IMPORTANT**: Do not skip or skim the link above. You will not understand what this article talks about

# How is mod asset cooking is implemented?

Unreal Engine has no concept of "projects" before version 4 - it does support DLC/mod ("usermode") cooking but FXS has made some changes to the cooker so that functionality no longer works as described in the UE3 docs. As such a different approach was taken. The mod assets are "injected" into the SDK's content and then we cook, for all intents and purposes, the game itself. However, before doing that, we also make some modifications to avoid cooking all the game's packages for a few reasons:

* to save time during the build (duh)
* to avoid "polluting" (filling with unneeded content) the `.tfc`s that will be generated (and shipped) for your mod

As such any assets referenced by those which need to be cooked will be included in your SF packages or TFCs.

# Use cases for cooking

Cooking mod assets works well in 2 cases:

* When all the assets are custom (made by you)
* When you reference game's assets which are not part of a seekfree standalone package

In the first case you can expect ~10x package size reduction on average. In the second case, inlining the SF standalone missing assets into your mod is likely to take less space than including the original `.upk` from SDK (the editor).

In case your assets reference objects that reside within packages that were already shipped as SF standalone with the game, the only benefit would be a slight loading time boost for players with a HDD, but the price you pay is bloating your mod by duplicating game's assets.

# Cooking your assets

> **Heads up**: Cooking has been tested only with the `full_content` version of the SDK. Cooking will likely fail otherwise, even if you plan to cook exclusively custom assets

As mentioned before, not all assets are good candidates for cooking. As such, the build script expects a new folder in your mod - `ContentForCook`. The maps and packages there will be run through the cooker and only the SF versions will be shipped with your mod - not the originals.

> **Important**: assets in the `ContentForCook` directory cannot reference objects from your packages inside the `Content` folder - the cooker will simply not find the latter. This limitation is on purpose - it prevents you from accidentally duplicating your own assets

After you prepared your assets for cooking, you need to tell the build script what you want to do with them. To do that, you must first setup [[ContentOptions.json]] and then set the cooking options (setting any of them enables asset cooking, otherwise it's skipped).

* `sfStandalone` - each element of the array is the name of a package (sans the extension, `.upk`) which will be made SeekFree Standalone
* `sfMaps` - each element of the array is the name of a map (sans the extension, `.umap`) which will be made SeekFree
* `sfCollectionMaps` - extremely advanced, see section below

Remember - not every package needs to be seekfree. It's perfectly fine (and intended) to have packages which are meant to be only referenced by other packages (or levels) and never loaded directly. Since the cooker will "pack" everything together anyway, you can separate your packages however you wish - by content type (e.g. specific packages for animations, materials, meshes, etc.), by max size, etc.

## Collection maps

TODO

# Cooking output

The cooking process will add a new folder to the final version of the built mod - `CookedPCConsole`. It will contain the seekfree packages (all extensions will be changed to `.upk`, even for maps) and the TFCs - if you provide/reference any textures that go there (e.g. UI textures do not).

However, the actual cooking process produces more files, which do not need to be shipped with your mod, such as `GlobalPersistentCookerData.upk` and others. These are required to maintain the cooking process, "cache" it (avoid recooking SF packages when the original(s) did not change) or are simply unavoidable due to how the cooker is implemented (e.g. they would be used if we were cooking the actual game). These files (together with the original copies of the SF packages + TFCs) reside in `BuildCache\PublishedCookedPCConsole` of your mod project. Delete this folder if you want to force a full recook

# Pitfalls and peculiarities of cooking

First of all, cooking assets is an extremely new practice and you should make sure to test

* your assets in-game to make sure they work as expected
* the file sizes of cooked packages to make sure that any inlining of base game assets (e.g. by mistake) isn't negating the compression advantages

It's also a good idea to defer cooking until your asset(s) are ready and have been tested in-game - this makes it easier to figure out whether the problem is with the asset itself or with the (usage of) cooker.

## Opening cooked packages

Recall that as part of cooking process the editor-only data is removed from the packages - this makes opening them with the editor impossible (just like it's impossible to open a `ModShaderCache` despite it using a `.upk` extension). It's a good idea to provide a link to the original packages, e.g. a GitHub repository

## Textures loaded by UI

When the UI (scaleform/flash) attempts to load **from disk** a texture (either as a visual for your custom UI or an image/icon for research, item, ability, etc.) it will fail if the texture resides in a SF standalone package **and is inside a grouping** (e.g. `SomePackage.SomeGrouping.SomeTexture` instead of `SomePackage.SomeTexture`). There are two ways to avoid this problem

1) Move the texture to the root of the package
2) Make sure the texture is already loaded in memory when the UI attempts to load it

FXS always uses either of these options, if not both at the same time (which is why they probably were not aware of this issue). 

Using the first option is the simplest, albeit likely tedious as you have to go and change all the usages. Using the 2nd option will depend on how/when your textures are used. 

For example, if the texture is a part of a custom UI that the player will interact with while in strategy you can force your package to be always loaded while in strategy, by adding the following code to `XComContent.ini`:

```ini
[Content.MapContent]
.Map=Avenger_Root
+Package=YourPackageWithTexture
```

> **IMPORTANT**: If you use `+Map`, your config will be ignored if the player doesn't have DLC2

Note: this is the approach that FXS uses for their UI