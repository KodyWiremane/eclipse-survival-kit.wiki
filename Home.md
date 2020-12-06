# Welcome to the Eclipse Survival Kit wiki!

As been told, ESK is a Chrome extension to fix Deviantart 9 (codename "Eclipse") bugs and alter its UX towards better (or so I believe). Alterations are configurable, but for those who doesn't trust my code (well, it's a good practice to not trust code that you don't understand and that hasn't been checked by someone who does), some basic bugs you can fix by applying user styles with any instrument you trust that lets you to apply CSS rules on site pages. For now, I'll simply put here fixes for some UI bugs.

## CSS fixes

### Prevent the user menu show-up when hovering over its invisible round buttons:

```css
#site-header-user-menu
{
    pointer-events: auto !important;
}
```

### Fix invisible link area under comments' userpic:
```css
[data-hook="comments_thread_item"] [data-hook="user_link"]
{
    align-self: flex-start;
}
```

### Enable mouse interaction for zoomed-in images (saving deviations via right-click):
```css
.ReactModal__Content.ReactModal__Content--after-open[role="dialog"] > div > img
{
    pointer-events: auto;
}
```

### If the black tooltips (mostly often encountered when editing comments) steal your clicks, make them mouse-neutral with this:

``` css
body[data-esk-flags~="fix-tooltips"] > div[id^="popper-root-"] > div:hover
{
    opacity: .85 !important; /* this string adds some transparency, and is optional */
    pointer-events: none !important;
}
```

### If you hardly see the blue dot of watch update indicator, replace it with a bouncing orange ball:

```css
a[href="https://www.deviantart.com/notifications/watch"]::after
{
    animation: watch-bounce .9s ease-in infinite alternate;
    margin-left: 5px !important;
    margin-right: -15px !important;
    width: 10px !important;
    height: 10px !important;
    border-radius: 5px !important;
    background-color: orange !important;
}

@keyframes watch-bounce
{
    0% { top: -10px; }
    100% { top: 10px; }
}
```

### If you prefer watch thumbnails in their natural proportions instead of zoomed-in to fill a square frame (likely not specific to the Watch section, message me if it affects displaying images somewhere else):

```css
div[role="link"] img[alt][style]
{
    object-position: center !important;
    object-fit: contain !important;
}
```

### Same for the thumbnails at the side of art deviation pages (some thumbnails seem cropped anyway, though that can't be fixed with just CSS):

```css
div[role="complementary"] a[data-hook="deviation_link"] img[alt][style]
{
    object-position: center !important;
    object-fit: contain !important;
}
```

### <s>If you want to know how far into a gallery the endless scrolling has taken you, these rules will add ordinal numbers above thumbnail labels</s> (Outdated):

```css
div[data-hook="gallection_folder"]
{
    counter-reset: collection;
}

div[data-hook="gallection_folder"] section [data-hook^="gallection_folder_"] div.adwss
{
    counter-increment: collection;
}

div[data-hook="gallection_folder"] section [data-hook^="gallection_folder_"] div.adwss div:first-child div:first-child div:first-child::after
{
    font-size: 75%;
    margin-left: .5em;
    content: "#" counter(collection);
}

#sub-folder-gallery > div[id]
{
    counter-reset: thumbnail;
}

section[data-hook="deviation_std_thumb"] a[data-hook="deviation_link"]:not([aria-hidden="true"])::before
{
    font-size: 75%;
    counter-increment: thumbnail;
    content: "#" counter(thumbnail);
}
```