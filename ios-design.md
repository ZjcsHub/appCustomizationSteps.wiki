# iOS 定制app的详细制作过程


**当接收到客户要求定制app时，本文档就是介绍基于现在的Oplayer Smart Life app上，进行定制一个新的app，俗称马甲包**

## 1. 在现有项目复制一个新的target

打开project -> Targets 

选择一个基础项目，通常为“OplayerSport” ，点击进行**右键**，选择 **Duplicate**

![复制项目](duplicate.png)


**新生成的项目一般是 OPlayerSport copy ，将它重命名成新定制的项目名字**

**xcode的 Manager Scheme 同时需要改名称**

![修改名称](managerScheme.png)


## 2.整理文件夹

在项目的文件目录中，新增文件夹，以新项目命名，方便区分

一个项目会有以下几个文件
`xxxx.info.plist` : 项目的infoplist文件

`DataKey.plist` ： 自定义的项目配置文件，一些自定义的配置信息可以用这个文件配置

`fbrc_default.plist` : fbrc 的本地默认文件，加载fbrc的默认值

`GoogleService-Info.plist` : google firebase 的基础配置文件

![基础文件目录](basefloder.png)

## 3. 剔除新项目的旧配置文件

转到xcode项目的 ，选中新建的target，选择 Build Phases ，搜索 “plist” ，剔除以下几个文件

`fbrc_default.plist` , `DataKey.Plist` , `GoogleService-Info.plist`  

因为每个项目都有这3个文件，新复制出来的新项目在复制后，同时引用了相同的文件，为了使新项目能加载自己的文件，需要先删除旧的引用

![删除旧的](delete_old.png)


## 4.将新创建的floder添加到xcode项目中

![添加项目](add_file.png)

注意： 因为在添加到项目中时，info.plist文件同时引用，这个文件不用和项目target关联，所以要剔除

## 5. 配置info.plist 文件路径

在xcode 的 Build Settings ，搜索 Info.plist File ,配置info.plist 文件路径

![infoplist路径](info_plist_file.png)

## 6. 配置细节项目

##### 1 . 配置app的白名单请求头

![infoheaderip](info_header_ip.png)

同时需要在 DataKey.plist 的文件中，修改 `RedirectHeader` 的值

用来进行strava授权时，可以重新打开app

##### 2. 更改项目的开发者和更改app包名

xcode -> Signing & Capabilities 

选择发布账户，配置新包名

![](identifily.png)

##### 3. 删除旧的 cocoapods的引用包

![删除旧配置](delete_cocoapod.png)

##### 4. 修改上架时，配置的upload-symbols 脚本中的GoogleService-Info.plist 路径
![](upload.png)

##### 5. 给你的新项目，配置启动图和app 图标

新增 LaunchScreen.storyboard 和 Media.xcassets 文件，并在xcode的启动图中配置启动的LaunchScreen.storyboard  和app图标
![](appicon.png)

##### 6. 在Podfile文件中，添加您的新项目target

![](podfile.png)

##### 7. 在DataKey.plist的文件中，修改 Appid 的值，你可以在Applestore Connect的网站上新建app，获取到appid


## 7.安装依赖
执行`pod install`安装依赖库


## 8.多项目的脚本替换

由于项目中有多个
`fbrc_default.plist` 和
`GoogleService-Info.plist` ，所以特地的制作了app脚本，在 项目的 `Fbrc-Tools` 文件夹中

`fileName.json` : 管理app的目录。Eric有给app准备的文件放在本地服务器上，新定制的app需要存在 服务器上的名称filename和本地文件夹目录对应
在这个文件中，新增键值对应关系


`fbrc_file_operation.py` :  执行替换本地fbrc_default.plist 替换工具

`googleserver_file_operation.py` ： GoogleService-Info.plist 文件替换工具

在新定制app时，如果不想从服务器上拷贝文件，可以先将服务器上的文件目录拷贝下来，执行脚本进行脚本替换

一般是本地服务器上的文件
```
fbrc 默认文件的存储路径：
'/Volumes/syn/产品开发/APP +APK开发/API-Keys+Firebase/FBRC-plist-ios'

GoogleService-Info.plist 的存储路径：
'/Volumes/syn/产品开发/APP +APK开发/API-Keys+Firebase/Firebase-key-ios'

```
将这2个文件拷贝到本地

替换本地fbrc文件脚本命令
```
app005synergy@App005MacBookPro ~ % cd /Users/app005synergy/Desktop/SynergyProject/oplayer-smart-life/OplayerSport/Fbrc-Tools
app005synergy@App005MacBookPro Fbrc-Tools % python3 fbrc_file_operation.py 
请输入存放服务器中fbrc的默认文件所在路径:/Users/app005synergy/Downloads/FBRC-plist-ios 
请输入APP项目对应中所存路径：/Users/app005synergy/Desktop/SynergyProject/oplayer-smart-life/OplayerSport 
```

替换GoogleServer.plist 脚本命令

```
app005synergy@App005MacBookPro Fbrc-Tools % python3 googleserver_file_operation.py
请输入存放服务器中fbrc的默认文件所在路径:/Users/app005synergy/Downloads/Firebase-key-ios 
请输入APP项目对应中所存路径：/Users/app005synergy/Desktop/SynergyProject/oplayer-smart-life/OplayerSport 

```

脚本中让输入的路径，请根据你电脑本地的路径决定

## 至此，新app的创建定制基本完成