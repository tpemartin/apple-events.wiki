Welcome to the apple-events wiki!

CSS:

  - [Position](https://developer.mozilla.org/en-US/docs/Web/CSS/position)

## Hide scroll bar

You can hide the overflow scroll bar in CSS by using the following snippet:

```css
/* Hide scrollbar for Chrome, Safari and Opera */
.element::-webkit-scrollbar {
    display: none;
}

/* Hide scrollbar for Firefox */
.element {
    scrollbar-width: none;
    -ms-overflow-style: none;  /* IE and Edge */
}
```

Just replace `.element` with your actual element's class or id. This will hide the scrollbar, but scrolling will still be possible.