Autoscroll works with the code

```javascript
var autoscroll = setInterval(function(){ window.scrollBy(0,1);}, 50);

```

This can be copied into js console to autoscroll any website

`setInterval` is a continuous loop that runs whatever is inside. In our case we are moving the screen down by one pixel, then checking if we are at the bottom of the page. using 
`if window.innerHeight + window.scrollY +10 > document.body.offsetHeight`

When we reach the bottom, we scroll back to the top, and open the next pathname in the array `pathnames`