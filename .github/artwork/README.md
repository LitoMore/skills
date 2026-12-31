# LitoMore Daily Skills artwork

## README banner

![LitoMore Daily Skills with four slashes after LitoMore and a smiling stack of cards giving a thumbs-up](banner.webp)

## Social preview

![A smiling stack of cards walking beside the LitoMore Daily Skills title](social-preview.png)

## ImageGen prompts

### Social preview

The reference was the [original yellow preview](../social-preview/social-preview.png). Its [prompt](../social-preview/README.md) is archived alongside it.

> Make a faithful black-and-white edition of the provided yellow artwork. Keep the same 2:1 landscape composition, the same original smiling stack of skill cards walking with a thumbs up, same Git and terminal tabs, same classic two oval eyes and big open curved smile, white gloves, sneakers, motion lines and ground shadow. Keep the face completely bare. Preserve the bold left-aligned text block, spelled exactly "LitoMore" in bold monospace above two lines of heavy grotesk type "Daily" then "Skills". Leave clear space between individual letters and lines.
>
> Make only two design changes. First, switch to clean flat solid black ink on pure white: yellow and cream become white, orange shoe panels and terminal tab turn solid black with white detailing, white >_ icon. No gray shading or paper texture. Second, add a compact group of EXACTLY FOUR short thick black forward slash bars //// just to the right of "LitoMore" on the same baseline. Four separate identical solid parallelograms, slanting up to the right, white gaps, a bit shorter than the capital L. Reduce the byline size slightly if necessary so the four bars fit neatly above the title. No other patterns. No other text, no new clothing or accessories. Keep every element inside generous white margins on all four sides.

### README banner

The reference was the black-and-white social preview before resizing.

> Reflow this exact black and white artwork into an ultra-wide GitHub README header. Wide 3:1 pure white canvas. The design will be cropped vertically to 4:1, so keep the full drawing and typography in the central 62% of the canvas height. Leave completely blank white padding on top and bottom. No frame.
>
> Left 70%: place the words "Daily Skills" SIDE BY SIDE on one single horizontal baseline in the same extra-bold black grotesk face, with a clear word space. Just above, aligned flush left, place the smaller bold monospace "LitoMore" followed immediately by exactly FOUR short thick slanted parallel black bars ////. Match the four separate parallelograms in the reference. Preserve the exact case. No other text.
>
> Right 25%: reproduce the very same happy stack of walking skill cards, bare face with two solid black oval eyes and classic curved smile, thumbs up glove, same exaggerated sneaker stride, tiny ground shadow and Git and >_ terminal tabs. No added accessories. Scale mascot to just slightly taller than the entire two-line text block. Keep the character fully in frame, no touching the lettering. Balance the right and left margins. Crisp flat black on white. No additional elements, no background stripes.

## Export

The original social preview measures 1774 × 887 pixels. The banner starts at 2172 × 724 pixels. The second command trims vertical whitespace and adds white margins on both sides to fit the 4:1 layout.

```sh
magick social-original.png -resize 1280x640 -colorspace Gray -strip -depth 8 social-preview.png
magick banner-original.png -crop 2172x608+0+76 +repage -resize x400 -background white -gravity center -extent 1600x400 -colorspace Gray -strip -depth 8 banner.png
```

To rebuild the 1600 × 400 WebP banner for the README, run this command on the [PNG source](banner.png).

```sh
cwebp -q 90 -m 6 banner.png -o banner.webp
```
