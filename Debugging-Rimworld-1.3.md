# Debugging Rimworld 1.3

## Game Patching

According to https://github.com/dnSpy/dnSpy/wiki/Debugging-Unity-Games

There are two ways to debug Unity game.

First method is using a patched `mono-2.0-bdwgc.dll` file. I just get it from @Wiri : https://drive.google.com/file/d/1rtDM-ENXE7jNrokzspwuqQAV5Zoil04w/view

And set an environment variable called `DNSPY_UNITY_DBG2`. Set its value to `--debugger-agent=transport=dt_socket,server=y,address=127.0.0.1:56000,suspend=n,no-hide-debugger` (56000 is the default port used by VS)

Second method is using development version of Unity Player and update `boot.config` file

Both way work for me, but second way is much more slower.

## Select an appropriate debugger to debug Unity games

Dnspy is out-dated and has too many bugs. So I chose VS

You should install Install Unity support for Visual Studio, check [Getting Started with Visual Studio Tools for Unity | Microsoft Docs](https://docs.microsoft.com/en-us/visualstudio/gamedev/unity/get-started/getting-started-with-visual-studio-tools-for-unity?view=vs-2019&pivots=windows)

Now you can try to attach to Rimworld [1]: Launch Rimworld, Press "Attach Unity Debugger" in VS. If you use patched mono file, click "Input IP" on the pop up window and "OK"; If you use Unity Player, the Rimworld process will be listed here.

But you cannot actually debug currently, because there's no symbols for debugging

## Generating Source and Symbol

Decompilers like [ILSpy](https://github.com/icsharpcode/ILSpy) and [dotPeek](https://www.jetbrains.com/decompiler/) have a feature to export decompiled code. I personally prefer dotPeek.

I just download dotPeek, open `Assembly-CSharp.dll` and click "Export to Project"

After that, copy generated `Assembly-CSharp.pdb` to the same folder with `Assembly-CSharp.dll` (according to [Set symbol (.pdb) and source files in the debugger - Visual Studio (Windows) | Microsoft Docs](https://docs.microsoft.com/en-us/visualstudio/debugger/specify-symbol-dot-pdb-and-source-files-in-the-visual-studio-debugger?view=vs-2019))

Update the build settings of your csharp project and have it produce "Portable" debugging information.[Jkvzkyk.png (1469×857) (imgur.com)](https://i.imgur.com/Jkvzkyk.png) Uncheck "Optimize Code" if it is checked. Rebuild your project. (Rimworld acctually has some code to load these symbols, referring to `Verse.ModAssemblyHandler::ReloadAll()`)

Now symbols are all ready, you can debug like this [1]

If something goes wrong, check `Module` Window in VS. This will be very useful.

## Potential questions

1. Symbols not loaded: Check `Module` Window in VS. This may happens when there's no pdb file with the same name and path, or the pdb file is not portable format.
2. Loaded symbol, but cannot hit breakpoints: Maybe the pdb file doesn't link to valid source file, for example: the pdb file is not generated with source. Or the pdb file is out of date when dll is updated. VS will not warn you of any problem with the pdb file.
3. Cannot work with [Zetrith/HotSwap: Runtime code reloader for RW (github.com)](https://github.com/Zetrith/HotSwap): indeed

## References

- [Debugging Unity Games · dnSpy/dnSpy Wiki (github.com)](https://github.com/dnSpy/dnSpy/wiki/Debugging-Unity-Games#debugging-release-builds)
- [How I got RimWorld debugging to work · Fluffy Mods (fluffy-mods.github.io)](https://fluffy-mods.github.io//2020/08/13/debugging-rimworld/)
- [How to debug RimWorld from Visual Studio · Mhburg/AwsomeInventory Wiki (github.com)](https://github.com/Mhburg/AwsomeInventory/wiki/How-to-debug-RimWorld-from-Visual-Studio)
- Rimworld discord
