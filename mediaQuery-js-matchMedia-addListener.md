Current nav area shrink/expand buttons code:

``` javascript
const cbody = getComputedStyle(document.querySelector('body'));
const nav_h = cbody.getPropertyValue("--nav-h");
const nav_h_2 = cbody.getPropertyValue("--nav-h-2");
const nav_w = cbody.getPropertyValue("--nav-w");
const nav_w_2 = cbody.getPropertyValue("--nav-w-2");
const nav_expand_button = document.querySelector("button#nav-expand");
const nav_shrink_button = document.querySelector("button#nav-shrink");
const pc_media = "(min-width: 540px)";
const dbody = document.querySelector('body').style;
let isShrink = false;
nav_expand_button.onclick = () => {
  if (isShrink) {
    const isPC = window.matchMedia(pc_media).matches;
    const dst = "--nav-" + (isPC ? 'w' : 'h');
    const src_val = isPC ? nav_w : nav_h;
    dbody.setProperty(dst, src_val);
    isShrink = false;
  }
}
nav_shrink_button.onclick = () => {
  if (!isShrink) {
    const isPC = window.matchMedia(pc_media).matches;
    const dst = "--nav-" + (isPC ? 'w' : 'h');
    const src_val = isPC ? nav_w_2 : nav_h_2;
    dbody.setProperty(dst, src_val);
    isShrink = true;
  }
}
```
Need to introduce event listener to respond for window size change:

1. get the media query list object
```js
isWide = window.matchMedia(wide_media);
```

2. register the function for a media query:
``` js
const whenWide = (isWide) => {
  expand.onclick = isWide.matches ? expand_wide : expand_narrow;
  shrink.onclick = isWide.matches ? shrink_wide : shrink_narrow;
};
```

3. add event listener
``` js
isWide.addListener(whenWide);
```

4. execute once the handler for the 1st time check:
``` js
whenWide(isWide);
```
  
