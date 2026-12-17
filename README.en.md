# Silver Palace Fatal Error at 60% loading on Intel Iris Xe

[Português (Brasil)](README.md) · **English** · [View Engine.ini](Engine.ini) · [Download Engine.ini](https://raw.githubusercontent.com/ExtremestoneGG/silver-palace-60-percent-crash-fix-intel-iris-xe/main/Engine.ini)

If Silver Palace closes with a generic **Fatal Error** at **60%** after server selection, this community workaround may help. On one 11th-gen Intel Iris Xe laptop, the game crashed three times at world loading. After adding this file, the player confirmed they entered the world.

> Tested on December 17, 2026 with the Epic Games PC client. Iris Xe falls below the [published minimum GPU specifications](https://store.epicgames.com/p/silver-palace-9c18fb?lang=en-US). Results may vary with the game build, GPU and driver.

## Apply the workaround

1. **Exit the game and the Silver Palace launcher.** In Windows File Explorer, turn on **View → Show → File name extensions**.
2. Find your installation from the Epic library or the game shortcut. On the tested installation, this was the path relative to the `SilverPalaceLauncherEpic` folder.

   ```text
   epic\Game\Silver Palace Epic\SilverPalaceClient.exe
   ```

3. **Starting from the directory containing `SilverPalaceClient.exe`**, open the following folder. Leave `GameUserSettings.ini` alone.

   ```text
   SilverPalace\Saved\Config\WindowsClient\
   ```

   If you only see `Launcher.exe`, search the install directory for `SilverPalaceClient.exe`. If the config folder is missing, start the game once, reach the menu, quit and check the location again.

4. **No existing `Engine.ini`?** [Open the plain text file](https://raw.githubusercontent.com/ExtremestoneGG/silver-palace-60-percent-crash-fix-intel-iris-xe/main/Engine.ini) and press **Ctrl+S** to save it in that folder. Alternatively, paste the block below into Notepad and choose **Save as → All files**. Check that the filename is exactly `Engine.ini`. Watch for an extra `.txt` extension.
5. **Already have `Engine.ini`?** Back it up outside the game folder. Merge the entries below into the matching sections. Update existing keys and add missing ones. Keep unrelated settings and avoid duplicate sections or keys.
6. Launch through Epic as usual, select the same server and try loading the world. Windowed **1280 × 720 at 30 FPS** was already configured before the fix.

## Exact Engine.ini used

```ini
[/Script/WindowsTargetPlatform.WindowsTargetSettings]
DefaultGraphicsRHI=DefaultGraphicsRHI_DX11

[SystemSettings]
r.ShadowQuality=0
r.UniformBufferPooling=0
r.FidelityFX.FI.Load=0
r.XeFG.Load=0
r.Streamline.DLSSG.Load=0
```

No installers, registry changes, anti-cheat changes or read-only file attributes are needed.

## What changed?

The game reported `DXGI_ERROR_DEVICE_REMOVED` with `DXGI_ERROR_DRIVER_INTERNAL_ERROR` while creating a uniform buffer at `D3D11UniformBuffer.cpp:150`. A uniform buffer holds data for shaders. This tells us where the game detected the problem. GPU work runs asynchronously, so the original fault may have happened earlier.

- `DefaultGraphicsRHI_DX11` requests Direct3D 11. All three failed attempts already used D3D11.
- `r.UniformBufferPooling=0` disables uniform buffer reuse. It is the closest match to the failing operation and can increase resource creation overhead.
- `r.ShadowQuality=0` turns off dynamic shadows controlled by this setting, which can reduce visual quality.
- The three `.Load=0` settings request that frame generation integrations stay unloaded. The client may ignore unused settings.

We tested the settings together. The result does not identify a single decisive option. **No launch argument was needed for the change.** The [Unreal flag](https://dev.epicgames.com/documentation/unreal-engine/unreal-engine-command-line-arguments-reference?lang=en-US) is `-dx11`. An earlier typo, `-dxx11`, was left untouched during the successful test. Do not add it.

## If the crash returns

Check the filename, directory and contents after launch. Close unused apps if memory is tight. The integrated GPU shares system RAM. Even with 16 GB installed, available RAM dropped below 300 MB during the successful test.

Before starting the game again, check the latest files relative to `SilverPalace\Saved\`. The SDK log can be overwritten on launch.

- `HeSDKCrashDir\CrashReportLogs` — search for `Device->CreateBuffer`, `DXGI_ERROR_DRIVER_INTERNAL_ERROR` and `D3D11UniformBuffer.cpp`.
- `Crashes\UECC-Windows-…\CrashContext.runtime-xml` — look for `GPUCrash`, `RHIThread`, `D3D11` and the GPU name. [Detailed findings in Portuguese](DIAGNOSTICO.md).

For a different error or persistent instability, undo the change and contact [player support](https://silverpalace.elementagames.com/ko-kr/newsDetail?id=244). When reporting results, include only the game version, GPU, driver, failure stage and error codes. **Keep dumps, full logs, account IDs and login data private.**

## Undo

Exit the game and its launcher. Move the new `Engine.ini` out of `WindowsClient`, or restore your original backup if you edited an existing file. Relaunch. After a game update, try the default settings again.

## Credits

The community shared these settings in [How to Play the game on Intel iGPUs](https://www.reddit.com/r/SilverPalaceOfficial/comments/1ym0gp0/how_to_play_the_game_on_intel_igpus/) and [Fatal Error Crashed at 60%](https://www.reddit.com/r/SilverPalaceOfficial/comments/1yn3ypf/fatal_error_crashed_at_60_bright_red_and_white/). The second post credits `@t3nth`, `@hoshlko`, `@brentkang`., `@pizza` and `@InventoXtar`. This independent guide documents a test on the Epic Games build. It is unaffiliated with Elementa, Epic Games and Intel.
