- Install is the exact same for Fika and non-Fika SPT installs.

- The mod must be installed on ALL clients, including dedicated clients.

- The host's item data profile will be used.
    - UNLESS: you have the global_item_data_profile setting in the server mod config.json file enabled.
        - NOTE ABOUT THAT SETTING: if you have it enabled, DO NOT run multiple simultaneous raids on the same map or your item data profile will get out of sync, dupes will happen, and items could be lost. Either disable that setting, or commit to only 1 raid per map at a time.
    - If you have a dedicated client, the dedicated client's profile will be used, not the person who initiated the raid.

- All item data is stored in user/profiles/LeaveItThere-ItemData.

- It is HIGHLY recommended to have all settings inside the `Collision / Physics` section of the F12 menu synced between ALL clients. The mod will do it's best to account for different settings, but item position desync can still happen, especially with the Immersive Physics setting on. Should work well overall, though.

- The item data is not saved until the HOST's game ends, and any desync will be resolved to wherever the items are on the host's machine.

**THERE IS STILL SOME JANK**
- If you ever see an item duplicate, DO NOT PICK IT UP AND THEN TRY AND INTERACT WITH THE DUPLICATE. Let me know if this happens.. it is seemingly random so it is hard to debug. I recommend leaving the item alone if this happens, it should resolve itself next raid in the event that it does.

- In move mode, collisions are supposed to be disabled, but sometimes that doesn't work for some reason. Just, again, be careful and have fun prop surfing if it happens to you ;P