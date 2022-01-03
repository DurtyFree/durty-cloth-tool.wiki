# GTA V Game Engine limits
Internally the game has a fixed amount of .ymt files that can be loaded in total. This limit seems to be **80** .ymt files **per gender** in total.
With every GTA: Online DLC that is pushed, R* adds new clothes and therefore takes up more .ymt files - until the limit is reached.

## Limits in detail
Every limit **applies to one gender only** for example, if we talk about 10 additional free .ymt slots available, it means you can add 10 .ymt slots for female & male ped.

Lets take a look at **how Rockstar Games takes up the free .ymt slots every update**:
* In game version **b1604** (mpchristmas2018) we had **14 additional free .ymt slots to be used**
* In game version **b1737** (mpvinewood) we had **12 additional free .ymt slots to be used**
* In game version **b1868** (mpheist3) we had **10 additional free .ymt slots to be used**
* In game version **b2060** (mpsum) we had **8 additional free .ymt slots to be used**
* In game version **b2189** (mpheist4) we had **6 additional free .ymt slots to be used**
* In game version **b2372** (mptuner) we had **4 additional free .ymt slots to be used**
* In **current** game version **b2545** (mpsecurity) we have **2 additional free .ymt slots to be used**

## Effects of reaching the limit
Using up more than the additional free .ymt slots for one gender in the given versions, will end up with your **game crashing or other weird issues**.

For example in **FiveM** you will end up with crashes like:
* b1604: `oven-happy-sad` || GTA5.exe!sub_1406B14FC (0xf)
* b2189: `earth-august-saturn` || FiveM_b2189_GTAProcess.exe!sub_1406D21B0 (0xf)
* b2372: `yellow-stairway-december` || FiveM_b2372_GTAProcess.exe!sub_14070E7A8 (0xf)

While you will be receiving errors in the console similar to:
```log
InvokeNative: execution failed: Error executing native 0x00a1cadd00108836 at address 0x1407a0b54.
SCRIPT ERROR: Execution of native 00a1cadd00108836 in script host failed: Error executing native 0x00a1cadd00108836 at address 0x1407a0b54.
```

## Why not put all clothes in one big .ymt file
Each .ymt file can define up to a **total of 128 (0-127) cloth items per drawable type, per gender**. Drawable types being jbib, feet, teef etc. - Each type representing model parts like pants, shirts, hats...

When this limit is reached, we have to create a new .ymt file in order to add more clothes.

# How to prevent the issues
The most simple way to not have any issues at all, is to just keep your addon cloth packs to a minimum. For example **don't try to have more than 1 addon cloth pack containing clothes for female & male ped** or **alternatively 2 addon cloth packs with each containing just male or female clothes**.

You will always need to keep in mind that every cloth collection created for one gender, will end up creating 1 .ymt file. Additionally if you have special flags enabled for any of your clothes (Like Is High Heels, Cut Hairs etc), one extra creaturemetadata.ymt file will be created. This one also counts up to the general .ymt limit per gender.

## Examples
Lets say we run the GTA with the latest GTA: Online Update `mpsecurity`.
We created one basic addon cloth pack with female and ped clothes, without any special flags (Is High Heels, Cut Hairs etc). This should work fine as we are now using up 2 of the 4 additional .ymt slots we have available. This would be enough to create one additional basic addon cloth pack.

Another example would be creating 2 basic addon cloth packs, each having male & female clothes without any special flags set. This should be fine as we are now using up 4 of the 4 additional .ymt slots. We will not be able to use any additional addon cloth pack.

Lets do another one with 1 advanced addon cloth pack. We have 1 addon cloth pack that contains female & male clothes + special flags set (high heels flag and cut hairs for example). This will end up using up 4 of the 4 additional .ymt slots available. We will not be able to use any additional addon cloth pack.

## Replacing clothes
In case these limits don't satisfy your needs of adding hundreds of more modding clothes, the only case to workaround these limits is currently by overwriting clothes provided by the game itself. (So called replace mods / clothes)

As Durty Cloth Tool doesn't support this yet, I will not go into detail on how to do this.

# Credits
Thanks to `FumaPraQue` for his deep research on this topic over at the FiveM forums: https://forum.cfx.re/t/setplayermodel-crash-when-you-have-too-much-ymts-assigned-to-a-freemode-ped-model/1934063