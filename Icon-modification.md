As you may have noticed, there are four `.svg` file in the `src/assets` directory. But as hard as you can try, you won't find them being used in the JavaScript code as image file. Indeed, Notification.js only need the `.svg` path, for better efficiency.

If you want to change those, download the `.svg` icon you want first. Open it with a text editor, and search for the `<path></path>` tag. It may contains several attributes, but only one is useful: the `d` one. Select all the `d` value and copy it. Now, open the `src/js/Notification.js` file, and search for the `_buildUI()` private method. Inside the method, search for the `notification.type` switch, and replace the `svgPath` `d` attribute of the icon you wish to change with the one in your buffer. And voilà!

This seems to be a heavy process, but using `.svg` path instead of images reduces the assets number and the global weight of this class in your project. 

## Summary

- Download you `.svg` icon ;
- open it with a text editor ;
- extract the `d` attribute in the `<path>` tag ;
- paste it in Notification.js, in the `_buildUI()` method.