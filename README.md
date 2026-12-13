<h1 align="center">Color Finale 2 - Color Grading Plugin for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-2b8a3e?style=flat" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0a65c2?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6366f1?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-0a65c2?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-2026-dc2626?style=flat" alt="Release 2026"></p>

<p align="center"><i>Color Finale 2 - color grading plugin, LUT manager, film emulation, scopes, Windows color correction</i></p>

<p align="center"><img src="./assets/cover.png" alt="Color Finale 2 on Windows, reference page banner" width="100%"></p>

<h2 align="center">⬇️ Open Install Guide</h2>

<p align="center">
  <a href="https://debralabs.github.io/color-finale-2/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Color Finale 2

Color Finale 2 is a color grading plugin from Color Trix Ltd. that runs inside supported Windows editing hosts. It combines LUT management, video scopes, curves, and film emulation in one grading panel for color correction work.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 (64-bit) | Windows 11 (64-bit) |
| CPU | Intel Core i5 or AMD equivalent | Intel Core i7 or AMD Ryzen 7 |
| RAM | 8 GB | 16 GB or more |
| GPU | OpenGL 2.1 capable, 2 GB VRAM | Dedicated GPU, 4 GB VRAM or more |
| Storage | 1 GB free for plugin and LUTs | SSD with 5 GB free |
| Host | Supported NLE with plugin slot | Current build of the same host |
​
## Recipes

### Recipe 1: Apply a LUT to a clip

Load a lookup table onto a single clip and control its strength.

1. Select the clip on the timeline and open the Color Finale 2 panel from the host's effects or plugins menu.
2. Click the LUT tab, then click Load LUT and browse to a .cube file.
3. Pick the LUT from the list to apply it to the clip.
4. Drag the LUT Amount slider to blend the result against the original.

**Gotcha:** LUTs built for log footage look crushed on Rec.709 clips, so set the input color space before judging the result.
​
### Recipe 2: Balance a shot with the scopes

Use the built-in waveform and vectorscope to correct exposure and white balance.

1. Open the Scopes panel and enable Waveform and Vectorscope.
2. In the Color Wheels tab, adjust Lift, Gamma, and Gain to place skin tones near 70 IRE on the waveform.
3. Watch the vectorscope while nudging the tint control until the skin line sits on the target axis.
4. Toggle the bypass button to compare graded and ungraded frames.

**Gotcha:** The scopes read the plugin output, not the host viewer, so keep the host's own display LUT disabled while grading.

### Recipe 3: Build a film emulation look
​
Stack a film stock emulation and tune it for your footage.

1. Open the Film Emulation tab and choose a stock preset from the list.
2. Set the Grain amount and size sliders to taste.
3. Adjust the Halation control for highlight bloom around bright edges.
4. Save the tuned look with Save Preset so it can be reused on other clips.

**Gotcha:** Film emulation presets assume a normalized signal, so apply them after primary correction rather than before.

### Recipe 4: Organize a LUT library

Group third-party LUTs into folders so the panel stays usable.

1. Open the LUT tab and click Manage LUTs.
2. Create folders such as Camera or Creative and drag .cube files into them.
3. Add a star rating to the LUTs you use most.
4. Use the search field to filter by name when grading under time pressure.

**Gotcha:** Renaming a .cube file outside the plugin breaks its saved path, so reimport it after any file move.

### Recipe 5: Copy a grade between clips

Match a look across a scene without rebuilding it.

1. Grade the first clip fully, then right-click the panel and choose Copy Grade.
2. Select the target clips on the timeline.
3. Right-click again and choose Paste Grade.
4. Check each pasted clip on the scopes and trim the LUT Amount where needed.

**Gotcha:** Paste Grade overwrites every correction on the target clip, so save any existing grade as a preset first.

### Recipe 6: Export a LUT for another tool

Bake a finished grade into a .cube file for use outside the plugin.

1. Finish the grade and open the LUT tab.
2. Click Export LUT and pick a 17-point or 33-point cube size.
3. Name the file and save it to your LUT folder.
4. Import the .cube into the other application and verify on a test clip.

**Gotcha:** Export bakes only the plugin's own corrections, so any host-level effects are not included in the cube.

## FAQ

### How do I confirm the plugin is loaded in my host?

Check the host's effects or plugins list for Color Finale 2, apply it to a clip, and confirm the grading panel opens with the Scopes tab visible.

### Which LUT file formats does the plugin read?

The plugin imports .cube files. Other formats such as .look or .3dl need conversion to .cube before import through the LUT tab.

### Can I grade log footage without a conversion LUT?

Yes. Use the input color space control in the LUT tab to tell the plugin the source is log, then apply creative LUTs on top of that base transform.

### Why does the panel show a black viewer on some clips?

The viewer goes black when the GPU cannot allocate a texture at the clip's resolution. Lower the host's playback resolution or update the graphics driver.

## Notes

Color Finale 2 is a product of Color Trix Ltd. Windows, macOS, and other product names are trademarks of their respective owners. Feature names and menu labels follow the vendor's current documentation.

<!-- m:8cc1ddf952 -->

