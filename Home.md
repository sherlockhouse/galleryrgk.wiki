Welcome to the galleryrgk wiki!

我们需要知道的是，gallery的编解码是自带的设计，并没有采用一些流行的图片编解码开源框架。
虽然mk里面有用到了Glide，但是只是作为原生没有gif编解码的补充。

一些开源的优秀编解码框架包括Glide ，Picasso， UniversalImageLoader，Fresco，这些东西，是框架，框架，框架，framework。
是一套用来方便管理和调用编解码库的代码，真正做编解码工作的是 libjpeg,libpng，gifdecoder等，其中前两者是C实现，gif是java实现的

http://www.cnblogs.com/hrlnw/p/4403334.html
