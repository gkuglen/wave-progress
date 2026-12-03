# Wave Progress

An animated, looping progress bar: a wave of whitewater rolls across a sea scene, then fades out and starts again. Plain HTML and CSS: no JavaScript, no dependencies.

![Wave Progress preview](media/preview.gif)

**[Live demo](https://[YOUR-USERNAME].github.io/wave-progress/)**

## Use it

1. Download `wave-progress.css` and add it to your page:

   ```html
   <link rel="stylesheet" href="wave-progress.css">
   ```

2. Paste this markup where you want the bar (also in `snippet.html`):

   ```html
   <div class="wave-pb wave-pb--loop" role="progressbar" aria-label="Loading" aria-busy="true">
     <div class="wave-pb__sky"></div>
     <div class="wave-pb__sea">
       <svg class="wave-pb__art" viewBox="0 0 556 31" preserveAspectRatio="none" aria-hidden="true">
         <g class="wave-pb__front">
           <path class="wave-pb__foam" d="M-620 32V0H0C-9.43 0-12.16 20.67-17.02 31L-17.5 32H-620Z"/>
         </g>
       </svg>
       <span class="wave-pb__label" aria-hidden="true"></span>
       <span class="wave-pb__label wave-pb__label--foam" aria-hidden="true"></span>
     </div>
     <div class="wave-pb__ground"></div>
   </div>
   ```

The bar fills the width of its container and keeps its proportions. You can have as many on a page as you like.

## Customize

Override any of these on `.wave-pb` (or on a single bar with a class or inline style):

| Variable | Default | What it sets |
|---|---|---|
| `--wave-sky-top` / `--wave-sky-bottom` | `#CAA165` / `#B38545` | Top band gradient |
| `--wave-sea-top` / `--wave-sea-bottom` | `#003DFF` / `#009DAF` | Water gradient |
| `--wave-sea-deep` | `#002BB5` | Darker strip at the bottom of the water |
| `--wave-ground` | `#82A0B0` | Bottom band |
| `--wave-foam` | `#FFFFFF` | The wave |
| `--wave-text-on-sea` / `--wave-text-on-foam` | `#FFFFFF` / `#3D4350` | Percentage color before and after the wave reaches it |
| `--wave-radius` | `12px` | Corner rounding |
| `--wave-shadow` | soft blue | Shadow under the bar |
| `--wave-loop` | `13s` | Length of one cycle |

```css
.wave-pb { --wave-loop: 10s; --wave-foam: #F2FBFF; }
```

## Show real progress instead of looping

Remove `wave-pb--loop` and set the value yourself (0–100):

```js
bar.style.setProperty('--wp', 43);
bar.style.setProperty('--wpi', 43);
```

## Accessibility

- Marked up as a `progressbar` with `aria-busy` while looping.
- With "reduce motion" turned on, the bar stays still instead of animating.

## Browser support

Current Chrome, Edge, Safari (16.4+) and Firefox (128+), which support the CSS `@property` rule the animation uses.

## License

MIT. Use it, change it, ship it. MIT © 2026 graykuglen.com

## Author

Made by Gray Kuglen · [LinkedIn](https://www.linkedin.com/in/graykuglen/) · [Portfolio](https://graykuglen.com)

## Inspiration

I have a painting by ~Molli hanging in my living room, and a painting I saw online by Weronika Sumak

## How I made this

I used FIGMA to create the SVG objects, playing with the spacing and then provided 3 versions @20% version, @50% version, and @70% version. For speed I used Claude Design to prepare and edit the animation and objects. Its not to actual size (as progress bar would be), but have at it, make it better and share. 
