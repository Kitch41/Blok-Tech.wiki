## Progressive enhancement

For progressive enhancement i didn't have to do very much. the only thing i had was an API so i had to make a fallback for it. the rest of my app doesnt have much clientside javascript so it doesn't need any progressive enhancement.

Still i looked into what proper progressive enhancement looked like but there was too much information online to draw a good conclusion since every person said something a little different when it comes to Progressive Enhancement


### My Fix

I hardcoded an error into html so whenever the javascript file would fail it would instantly fallback onto the default html and display the error message.
This shouldn't happen very often but i had to use progressive enhancement so its a nice addition to my app.

I also used a webapi called intersection observer to dynamically load more data if you scroll. this way the page doesnt need to load a lot of images and text all at once. This reduces the load on the users devices.