# Appearance

The Appearance page is in the Settings group of the sidebar, beside the General page. It sets the look, the colors, the decorations and the fonts of the app. Each change is saved as soon as you make it.

## Theme

The Theme card has these settings:

- **Look**: the look of the app. There are seven, and Dossier is the default.
  - **Dossier**: the app's own look, dark, with cut corners. It looks the same on every desktop.
  - **Material**: Google's Material Design 3, with rounder corners and its own colors.
  - **Slate**: a dense, calm panel for reading a lot of mods quickly.
  - **Pocket**: rounded, roomy cards with one loud color.
  - **Edge**: flat and high contrast, with a colored edge that shows the meaning at a glance.
  - **Gilt**: quiet and premium, with thin gold lines and serif titles.
  - **Cinder**: square and bold, with hard shadows and monospace labels.

  Under the picker, a line says what the look you picked is like. The look changes right away.
- **Colors**: the look's own colors, or your desktop's. Dossier has the app's own dark colors, or your desktop's. What each color means is on the [Colors](Colors) page.
- **Light or dark**: shown for a look that has a light version, when it uses its own colors. Your desktop's by default, or Light or Dark. Dossier is dark only.
- **Decorations**: Full, the default, or Plain. In Dossier, Plain squares off the cut corners, leaves out the popup's fade and rise, and shows a listing's gear score as text rather than in a ring. In the other looks, Plain leaves out the animation.

The setup guide has a **Pick a Look** step too, which saves the same choice.

## Fonts

The Fonts card has three settings:

- **Heading font**: the look's own heading font by default. You can pick the same font as the text, or any font installed on your computer.
- **Text font**: the look's own text font by default. You can pick any font installed on your computer.
- **Text size**: your desktop's size by default. Turn off "Use your desktop's text size" to set your own size, from 6 to 32 points. The controls and the spacing follow it.

These are the fonts each look uses by default. The app ships with all of them, except where it uses your desktop's.

| Look | Heading font | Text font |
| --- | --- | --- |
| Dossier | Big Shoulders Display | Spectral |
| Material | Your desktop's | Your desktop's |
| Slate | Alegreya SC | Inter |
| Pocket | Inter | Inter |
| Edge | Barlow Semi Condensed | IBM Plex Sans |
| Gilt | Cinzel | Inter |
| Cinder | Space Grotesk | Space Grotesk |

Cinder's labels, figures and stat chips use JetBrains Mono, and the app's name is set in Silkscreen, a pixel font.

Each look draws the gear score and the verdict its own way:

| Look | Gear score | Verdict |
| --- | --- | --- |
| Dossier and Material | The number with five diamonds under it for the grade | A tinted band with an edge |
| Slate | The number with its grade beside it and a thin bar under both | Plain words over a thin bar |
| Pocket | The number in a ring that fills up to the score | A rounded tile with the verdict in the accent |
| Edge | A thick edge in the grade's color, with a thin meter | A thick edge and a short label |
| Gilt | The number between two hairlines | A centered line between hairlines, with a diamond each side |
| Cinder | A bar of squares filled up to the score | An uppercase tag in a colored outline |

Outside Dossier and Material, the gear page's overall score, each slot row and each trade result show it in the look's tile too.

Pocket colors each stat chip by what the stat is for: resistances green, damage red, defences blue and the rest gray.

The font list only shows fonts that scale smoothly, so a bitmap font isn't listed. Each font is shown in its own face, and a sample line under the settings shows what you have picked.

If a font you picked isn't installed any more, the app uses the default for it and says which font is missing. Pick another font, or install the missing one.

The look and the fonts are saved in your settings file, as `appearance/design`, `appearance/headingFont`, `appearance/textFont` and `appearance/textSize`. See [Your Data and Privacy](Your-Data-and-Privacy) for where that file is.
