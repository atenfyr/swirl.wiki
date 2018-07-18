To run a script, you have four options:
1. Drag and drop a .js file onto the window.
2. Add a script parameter to the URL.
3. Build a swirl file.
4. Copy and paste the contents of the script into the console, which can be opened with the tilde key (`).

While #1 may be the simplest, it might not be the best for sharing it, and #4 is just obtuse. However, #2 and #3 do require some extra steps!
# Script Parameter
In order to add a script parameter to the URL, you're going to have to pump your code through [this converter](https://atenfyr.github.io/swirl/encoder.html). This is because the script parameter swaps a few characters in base64 to allow usage in URLs. After you convert that, just stick it at the end of `https://atenfyr.github.io/swirl/?script=`. That's it.

Note that you don't want to make your script too big when using this method, as the URL really shouldn't be very large. As such, it's probably best to pump your script through a minifier if you choose to use this method.
## Loading Saves
Note that you can also load a save in the same URL by also adding the load parameter with the contents that pressing U gives. For instance, you could do something like this: `https://atenfyr.github.io/swirl/?load=...&script=...`.
# Swirl Files
Swirl files (with the .swirl extension) are how data is saved and loaded in [the desktop app](https://github.com/atenfyr/swirl/releases). However, the web version can also load swirl files if you just drag and drop a swirl file onto the window.

Swirl files work in essentially the exact same way as the url does; however, instead of `https://atenfyr.github.io/swirl/?load=LOADDATA&script=SCRIPTDATA`, it's simply LOADDATA and SCRIPTDATA separated by a carriage return.
```
LOADDATA
SCRIPTDATA
```
Take note that (only in swirl files) SCRIPTDATA does accept the URL-safe substitution of base64 used in URLs, but it will also accept plain base64.

If you'd like to omit save data and only bundle a script, just leave the first line blank:
```

SCRIPTDATA
```
This works because, unlike in URLs, an error will not show if the save data is invalid when loading a swirl file.
# Conclusion
That's about it! It's pretty simple to package your own scripts