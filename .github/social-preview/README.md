# Social preview

![LitoMore Daily Skills on a yellow background next to a smiling stack of cards with Git and terminal icons](social-preview.png)

## Original ImageGen prompt

> Create a finished 2:1 wide horizontal GitHub social preview for LitoMore's developer skill collection. Edge-to-edge warm sunflower yellow background. Graphic art direction: joyful, exceptionally clean 1970s mascot screen-print meets contemporary Swiss typography. Very limited palette of golden yellow, ink-black, cream and a small pop of vivid vermilion orange. Subtle tactile ink texture, mostly solid clean flat fills.
>
> Left half: a beautiful tightly composed left-aligned type lockup. Set the small byline "LitoMore" in bold black monospace, with capital L and M, immediately above a huge very heavy tight black grotesk headline in two lines, "Daily" then "Skills". Tight leading, excellent kerning, round dots over the i's. The text is upright. Only those three words anywhere. No tagline, punctuation, frame or branding.
>
> Right half: one original charismatic cartoon mascot in a dynamic confident walking pose facing right. Its body is a little stack of three slightly fanned cream developer index cards with rounded corners, with two offset file tabs peeking up from behind, one bearing a simple Git branching icon and one a terminal prompt glyph >_. The front card has two tall black oval eyes and a big simple curved smile. Black rubber hose arms and legs, white mitten gloves, chunky orange low-top sneakers with cream soles and laces. One arm swinging, the other giving a thumbs-up. Big foreshortened forward shoe. Thick confident hand-inked black contour lines, screen-printed black shadow beneath the feet and two short speed lines. Expressive silhouette, expertly drawn like a die-cut sticker but NO outer sticker border. The mascot and type are equally prominent, optically balanced and vertically centered, comfortably separated with clear yellow space. Keep every element inside 8 percent safe margins, including shoes and byline. No gradients, no mockup, no additional objects.

## Export

To prepare a 2:1 source image for GitHub, save it as `original.png` and run this ImageMagick command from this directory.

```sh
magick original.png -resize 1280x640 -strip -depth 8 PNG24:social-preview.png
```
