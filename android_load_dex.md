安卓应用使用情境包有直接导入和动态加载dex两种方式。直接导入库的使用方式十分普遍，在此不再赘述。动态加载dex包的做法是在应用运行时通过网络下载情境包编译得到的dex文件，并利用反射来实例化情境包中的类，完成对情境包的调用。

在[DataCollection.contextaction.ContextActionLoader](https://github.com/euxcet/AutoAction/blob/main/android/DataCollection/app/src/main/java/com/example/datacollection/contextaction/ContextActionLoader.java)中实现了对情境包的实例化，主要功能为控制情境识别的开始与关闭、向情境包输入数据、处理情境包的请求。
