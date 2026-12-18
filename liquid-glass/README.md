# Lovable Liquid Glass Engine

Standalone extraction of the Liquid Glass implementation already used by the Lovable messenger. The original messenger UI remains untouched; this package lives independently in `/liquid-glass`.

## Included
- `engine.js`: dependency-free interaction and spring-physics engine.
- `engine.css`: glass optics, lens, rim, specular highlights, blur/saturation and fallbacks.
- `demo/index.html`: interactive lower navigation panel using the same engine, plus live tuning controls.

## Run
Open `demo/index.html` from a static server or deploy the repository. No build step, framework, npm install or external runtime dependency is required.

## Use
```html
<link rel="stylesheet" href="./engine.css">
<div id="navigation"></div>
<script src="./engine.js"></script>
<script>
const dock = new LiquidGlass.LiquidGlassDock(
  document.querySelector('#navigation'),
  { active: 2, items: [
    { label: 'Home', svg: '<svg viewBox="0 0 30 30">...</svg>' },
    { label: 'Search', svg: '<svg viewBox="0 0 30 30">...</svg>' },
    { label: 'Chats', svg: '<svg viewBox="0 0 30 30">...</svg>' },
    { label: 'Profile', svg: '<svg viewBox="0 0 30 30">...</svg>' }
  ], onChange(index, item) { console.log(index, item); } }
);
</script>
```

Optional settings: `mag`, `jelly`, `blur`, `gloss`, `reduceMotion`. Update them with `dock.setOptions({...})`; call `dock.destroy()` to clean up.

The code is an extraction and modularization of the repository owner's existing implementation, not a copy of a third-party library. No claim is made that this reproduces Apple's private implementation or native GPU shader pipeline. Browser support for backdrop filters varies; a solid translucent fallback is included.
