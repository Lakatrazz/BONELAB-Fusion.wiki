In order to load assets such as cosmetics, machines, UI, and music, Fusion stores content within two Marrow pallets:

- Fusion Content
    - This contains all of the _required_ assets such as the BitMart, Achievement Board, Info Board, Music, and Menu. All assets are made by 172, AlexTheBaBa, Riggle, and some from BONELAB.
- Fusion Cosmetics
    - This contains optional cosmetics purchasable in the BitMart made using the Fusion SDK. All models are made by AlexTheBaBa and Riggle.

Both pallets are contained in the same Unity project named __FusionBundles__. It can be found in the source code [here](https://github.com/Lakatrazz/BONELAB-Fusion/tree/main/LabFusion/FusionBundles).

## Troubleshooting
### Stuck in Loading Screen OR Pallet Pack Dedupe Error
Deduping has been enabled in the SDK, which does not work properly. Move into Project Settings and disable Pack with Dedupe.