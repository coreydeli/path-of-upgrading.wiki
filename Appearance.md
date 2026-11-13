# Appearance

The Appearance page is in the Settings group of the sidebar, beside the General page. It sets the colors, the decorations and
the fonts of the app. Each change is saved as soon as you make it.

## Theme

The Theme card has two settings:

- **Colors**: Path of Upgrading's own dark colors, the default, or your
  desktop's.
- **Decorations**: Full, the default, or Plain. Plain squares off the cut
  corners, leaves out the popup's fade and rise, and shows a listing's gear
  score as text rather than in a ring.

They're saved as `appearance/theme` and `appearance/decorations`.

## Fonts

The Fonts card has three settings:

- **Heading font**: Big Shoulders Display by default, which is the font the app ships with.
  You can pick the same font as the text, or any font installed on your
  computer.
- **Text font**: Spectral by default, which is the font the app ships with. You
  can pick any font installed on your computer.
- **Text size**: your desktop's size by default. Turn off "Use your desktop's
  text size" to set your own size, from 6 to 32 points. The controls and the
  spacing follow it.

The font list only shows fonts that scale smoothly, so a bitmap font isn't
listed. Each font is shown in its own face, and a sample line under the
settings shows what you have picked.

If a font you picked isn't installed any more, the app uses the default for it
and says which font is missing. Pick another font, or install the missing one.

The choices are saved in your settings file, as `appearance/headingFont`,
`appearance/textFont` and `appearance/textSize`. See
[Your Data and Privacy](Your-Data-and-Privacy) for where that file is.
