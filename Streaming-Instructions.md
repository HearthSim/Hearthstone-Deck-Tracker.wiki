## Streaming Instructions
This feature is available as of HDT v0.14.10.
The options menu can be found under `options (advanced) > overlay > streaming`.

### Getting Started
1. Start Hearthstone.
2. Enable `Show capturable overlay window`. 
3. For the purpose of this setup: make sure `options > overlay > general > hide in menu` is disabled.

#### OBS
1. In OBS, add a new window capture source (e.g. called "HDT Overlay").
2. Select `[Hearthstone Deck Tracker.exe] HDT - Captureable Overlay`, set `Window Match Priority` to `Window Title`, enable `Capture Cursor`.
3. Disable `Capture Cursor` for your Hearthstone source. Not doing this will cause the Cursor to show up beneath the overlay.
4. Rightclick the `HDT Overlay` source you just added and select `Filters`.
5. Add a new `Chroma Key` filter.
6. Set the `Key Color Type` to `Magenta` (default background color set above), `Similarity` to `350`, `Smoothness` to `80` and `Key Color Spill Reduction` to `1`. You may have to adjust these values a bit.
7. Close the Filter window, adjust the overlay size in OBS and start Streaming!

#### XSplit Broadcast
1. Add a new `Screen Capture`, select any window.
2. Rightclick the source you just added, set `Window Source` to `HDT - Capturable Overlay`.
3. Under `Color > Keying` select `Chroma Key`.
4. Enable `Legacy Mode` and with the `Eyedrop Tool` select the magenta of the overlay. This should set the first value to around `-142`.
5. Move the second slider to the right until you see no more magenta.
6. Adjust the size and Start streaming!


*Note: We are not streamers, these instructions are to the best of our knowledge. It is very possible better or easier ways exist. If you know of either (or want to add instructions for other software) feel free to edit this page.*