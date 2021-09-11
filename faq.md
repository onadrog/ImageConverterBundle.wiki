 # F.A.Q

**Why is my image not converted to the WebP format ?**

 This buindle use the Gd extension to convert images. Make sure you have installed the php extension. run `php -m | grep gd` to verify.
 In the future I've plan to use Js to convert images in case the gd extension does not exists on the server.

**I want to keep the original file for older browsers compatibility**

This will be an option the next release I hope but for now (v1.0) the bundle will just convert the image. Related to [CanIUse](https://caniuse.com/?search=webp) it should be ok for 92% of the cases.

**I want to contribute what are the requirements**

To contribute read the [Dev Wiki](https://github.com/onadrog/ImageConverterBundle/wiki/dev)

**vich/uploader-bundle offer the almost the same service why this bundle?**

[vich/uploader-bundle](https://github.com/dustin10/VichUploaderBundle) is a really solid bundle and I use it a lot in my projects! I was just tired of converting every image I want to upload. So as a junior Web dev I challenged myself to write my own bundle. Hope it will be usefull for you.