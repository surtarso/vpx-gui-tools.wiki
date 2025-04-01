## Adding VPinballX.ini explanations to the Configuration GUI menu

1. Create a fork of this repository and edit [`src/utils/vpx_tooltips.h`](https://github.com/surtarso/vpx-gui-tools/blob/main/src/utils/vpx_tooltips.h) with any text editor.

2. Follow the [structure](#Structure) of items already there.

3. Create a Pull Request.

## Structure

>[!IMPORTANT]
> _This is the accepted structure_
>
> `{"PUPFullDMDWindowWidth", "Controls the pixel width of the PUPFullDMD window.\nThis defines how wide the PUPFullDMD window will appear on the screen."},`

- Every new variable explanation is a key-value pair in the `VPX_TOOLTIPS` map: **`{"<variable name>", "<explanation>"}`**
- Both the variable name and explanation **must be quoted**.
>[!CAUTION]
> Make sure the variable name is EXACTLY like the vpinballx.ini, case sensitive, or it won't show up.
- End each entry with a comma " **,** " unless it’s the last entry in the map.
- Use **\n** to break to a new line within the explanation.
- Keep the explanation in a single line, no matter how long it is.
- Separate them in sections so it's easier to maintain. (e.g., Keep **[Standalone] vars** within `// STANDALONE`)

>[!TIP]
>`{"NewVarYoureAdding", "Explanation of said var.\nNext line so it's more readable."},`