# Lois Griffin for Haze

## Manual installation

1. Close Deadlock. In Deadlock Mod Manager, disable any conflicting Haze skin or Haze voice pack.
2. Choose **Mods Library → Add Local Mod** and select the single VPK. The square library image is optional.
3. Enable the mod and choose **Launch modded**. Check Haze in the hero picker, then try Bullet Dance in the sandbox. The game still decides when an ultimate line plays.
4. To revert, close Deadlock, disable this mod and relaunch.

## What’s included

The new model replaces Haze’s body, head, backpack and smoke mesh. Both guns use their original meshes and attachments. The top bar has three expressions. Hero select, kill feed and minimap use matching portraits. A second kill-feed texture covers the game’s alternate format.

The edited line runs 1.575 seconds, with about 0.3 seconds between the two phrases. All 15 ultimate-use recordings point to the same performance, including the enemy line and low-health variants. Other voice lines and subtitles stay as shipped.

## Editing and verification

Open the Blender 5.3 project and unhide **Haze Rig** in the Outliner. In Armature Data Properties, select **Rest Position** to edit the bind pose. The Action Editor has sample actions for weapon stance, running and Bullet Dance. The editable character has a fixed facial expression. Saving the Blender file does not rebuild the VPK.

Verified offline on Deadlock client 6965. All 30 resources matched after extraction. All four levels of detail preserved the original skeleton, weapon data, attachments, hitboxes and physics. The animation review sampled 22 clips at each detail level. The studio motion preview uses simplified weapon shading and slows down Bullet Dance.

The requested 240 × 320 top-bar portraits differ from Haze’s stock 280 × 380 textures. Source 2 Viewer decoded all seven portrait resources and reported the same missing `ui_hero_reveal.vnmclip_c` on the unmodified model and this replacement. In-game framing, lighting, invisibility, animation blending, clipping and voice playback still need a gameplay check.

VPK SHA-256

`b536ea3b5008e2c51fd8cf56a91ad1890801fad1508cc7f9f4c8a35a0e43cf39`
