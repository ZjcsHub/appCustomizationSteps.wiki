Welcome to the appCustomizationSteps wiki!
### 1.复制项目
选择主项目并进行复制

![复制项目](duplicate.png =100)

复制项目后会得到一个新项目,将新项目进行改名

### 2.编辑信息

###### 2.1 在项目中新建一个新项目的文件夹，用来存储新项目的必要文件

![必要信息](file.png)

`xxxx.storyboard`: app的启动图

`xxxx.xcassets`: app存储的资源文件

`xxxx-Info.plist`: plist文件

`DataKey.plist`: 存放每个项目的键值对

`GoogleService-Info.plist`:Google的配置info文件

###### 2.2删除不必要的cocoaposd依赖库
![](framwork.png =100)

###### 2.3配置info.plist 文件路径
![](info.png =100)

###### 2.4设置请求头的白名单
![](url.png =100)

###### 2.5删除不必要的文件信息
![](plist.png =100)

###### 2.6设置开发者账户及包名
![](identifily.png =100)

###### 2.7设置脚本信息上传的`GoogleServer-Info.plist`的路径
![](upload.png =100)

###### 2.8设置APP的图标及启动图
![](appicon.png =100)

### 3.配置caocapods项目
将APP依赖添加到`Pod`项目的`Podfile`文件中

![](podfile.png =100)

### 4.安装依赖，定制完成
执行`pod install`安装依赖库
