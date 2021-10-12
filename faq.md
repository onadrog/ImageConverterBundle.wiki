# F.A.Q

**Why is my image not converted to the WebP format ?**

This buindle use the Gd extension to convert images. Make sure you have installed the php extension. run `onadrog:check:reqs` to verify.
If the gd extension is not available it will automatically fallback to the JS script but make sure to have PHP 8 or gretter and use a modern browser.

**I want to contribute what are the requirements**

To contribute read the [Dev Wiki](https://github.com/onadrog/ImageConverterBundle/wiki/dev)

**vich/uploader-bundle offer the almost the same service why this bundle?**

[vich/uploader-bundle](https://github.com/dustin10/VichUploaderBundle) is a really solid bundle and I use it a lot in my projects! I was just tired of converting every image I want to upload. So as a junior Web dev I challenged myself to write my own bundle. Hope it will be usefull for you.
