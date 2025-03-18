## Adding VPinballX.ini explanations to the Configuration GUI menu

1. Create a fork of this repository and edit `src/vpx_config.cpp` with any text editor.

2. Navigate to _line ~155_ and follow the [structure](#Structure) of items already there.

3. Create a Pull Request.

## Structure

>[!IMPORTANT]
> _This is the accepted structure_
>
> `explanations["PUPFullDMDWindowWidth"] = "Controls the pixel width of the PUPFullDMD window.\nThis defines how wide the PUPFullDMD window will appear on the screen.";`

- Every new variable explanation starts with **`explanations["<variable name between quotes>"]`**
- The explanations **must be quoted** and end with a " **;** " after the quotes.
- Use **\n** to break to a new line within the explanation.
- Keep the explanation in a single line, no matter how long it is.
- Separate them in sections so it's easier to maintain. (e.g. Keep **[Standalone] vars** within `// STANDALONE`)

>[!NOTE]
`explanations["NewVarYoureAdding"] = "Explanation of said var.\nNext line so it's more readable.";`

