For progressive enhancement i didn't have to do very much. Since i used an API i had to make a fallback for it. the rest of my app doesnt have much clientside javascript so it doesn't need any progressive enhancement

## Fixes

I hardcoded an error into html so whenever the javascript file would fail it would instantly fallback onto the default html and display the error message.