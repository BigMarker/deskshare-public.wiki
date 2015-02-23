```javascript
function startJnlp() {
  var launchuri = "https://[your server]/app/desktopsharing.jnlp";
  $('<iframe id="iframe"><iframe/>').attr('src', launchuri).hide().appendTo('body');
}
```