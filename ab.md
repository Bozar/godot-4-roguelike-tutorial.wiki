# Appendix B

This article shows how to turn off font ligatures in Godot game (not the editor).

Double click your font file (`FiraCode-Regular.ttf`, for example) in Godot editor. This should open a new window to tweak `Advanced Import Settings`. Click `Rendering Options` tab, which is selected by default.

In the right side panel, search `Metadata Overrides`. Click `Add Feature` button. In the pop-up menu, select `Alternates - Contextual Alternates`. TURN OFF this option (see Figure 1, below). Lastly, click `Reimport` button on the bottom row.

![IMAGE: Advanced Import Settings](../wiki/image/ab/ab_01.png)

Figure 1: Advanced Import Settings

