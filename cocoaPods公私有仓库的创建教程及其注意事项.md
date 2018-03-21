## 公有仓库的创建：

执行以下命令：
cd ~/.cocoapods/repos/master
git remote -v
![](https://note.youdao.com/yws/public/resource/4b2286948a22ca818aa85eef732e4b8f/xmlnote/3652E39BC0524C7EAD01475E9F090043/3532)
访问https://github.com/CocoaPods/Specs.git可以发现，这是cocoaPods的公有仓库地址

预期目标：把我们自己的一个组件发布到这个公有仓库中去，然后其它开发者便可通过pod search 进行搜索到，并通过pod install安装使用我们的组件。

注册 CocoaPods 账号
想创建开源的Pod库，就要注册一个CocoaPods账号，我们使用终端注册, email 用你的 GitHub邮箱
$ pod trunk register GitHub_email 'user_name' --verbose
等终端出现下面文字，CocoaPods 会发一个确认邮件到你的邮箱上，登录你的邮箱进行确认。
[!] Please verify the session by clicking the link in the verification email that has been sent to you_email@163.com






注册成功！确认后再终端输入
pod trunk me



在 GitHub 上创建一个公开项目：eg：https://github.com/fsp1990/cyyKits

在本地终端执行：
pod lib create cyyKits									//创建一个本地对应的开发仓库
git remote add origin https://github.com/fsp1990/cyyKits.git 	//将本地仓库和远端仓库地址进行关联
vi .gitignore 											//编辑忽略文件，忽略pods相关文件和.xcworkspace文件
rm -f  cyyKits/Classes/ReplaceMe.m						//删除无用文件
cp '你的组件文件'  cyyKits/Classes/                   				//将你要发布的组件文件拷贝到这个文件夹
pod install 											//此时可以在你的开发工程中进行调试你的组件
打开工程，编辑.podspec文件，主要检查箭头的几项，确保正确

pod lib lint					       						//关键的步骤，验证 .podspec 文件的格式是否正确
git pull origin master --allow-unrelated-histories				//拉去远端代码，如有冲突，需解决冲突
git add .
git commit -m "initial project";
git push origin master

以下是可选的命令：
$ pod lib lint --allow-warnings							//提示我们需要加--allow-warnings这么一句话，命令改为

$ echo "2.3" > .swift-version 								//提示什么'echo "2.3" > .swift-version'的,执行该命令，然后在进行验证，这是应该就可以了。若还是不行，回到配置文件中检查有没有写错配置信息


给仓库打标签
创建标签
$ git tag -m "1st release of cyykits " "0.1.0";
$ git push --tag

发布.podspec
pod trunk push cyyKits.podspec --allow-warnings



使用仓库
$pod setup
$pod search cyyKits
如果search不到cyyKits，可能是由于缓存导致的：执行下面命令删除缓存，然后在执行 pod search cyyKits
rm ~/Library/Caches/CocoaPods/search_index.json


更新维护
当你的代码更新维护后，就需要重写发布，流程是：
更新 cyyKits.podspec 中的版本号
打上标签推送远程
pod trunk push cyyKits.podspec 推送到pods仓库

参考网址：
https://cocoapods.org/
http://www.jianshu.com/p/cbbcd2ef352c
http://qiubaiying.top/2017/03/08/CocoaPods%E5%85%AC%E6%9C%89%E4%BB%93%E5%BA%93%E7%9A%84%E5%88%9B%E5%BB%BA/



私有库的创建使用

一、私有库使用背景：
个人或公司在开发过程中，会积累很多可复用的代码包（功能组件），出于一些不可描述的原因，有些组件我们不想也不能开源，但是又想像开源库一样在CocoaPods中管理它们，则可以通过私有仓库来管理这些组件。下图是相关模块的关系图：


注意：.podspec版本号一定要和tag号相对应。

正文
首先需要明确一个特别重要的观点，公有库的master 目录中只存放代码库的描述文件，而不是存放代码！！！
类似，对于建立Cocoapods私有库也同样需要简历一个类master的仓库。

首先，创建一个像master的存放spec的仓库，我创建的是：http://git.test.com/luozhichao/privateRepo.git
回到终端，将这个远程的私有版本仓库添加到本地。
pod repo add privateRepo http://git.test.com/luozhichao/privateRepo.git

ls ~/.cocoapods/repos    	//执行命令，可以看到本地多了一个仓库privateRepo

接下来，创建属于你自己的私有的组件库，以恒易贷内部的用户数据中心组件为例。
pod lib create HYDLSUserManager						//创建一个本地对应的开发仓库-HYDLSUserManager组件库
git remote add origin http://git.test.com/hydKit/HYDLSUserManager.git //将本地仓库和远端仓库地址进行关联
vi .gitignore 											//编辑忽略文件，忽略pods相关文件和.xcworkspace文件
rm -f  cyyKits/Classes/ReplaceMe.m						//删除无用文件
cp '你的组件文件'  cyyKits/Classes/                   				//将你要发布的组件文件拷贝到这个文件夹
修改HYDLSUserManager.podspec文件，增加依赖私有组件库及其源码地址和描述等必要信息（参考上文公有库的截图介绍）
s.dependency 'HYDCache'
编辑podfile文件增加公有库和私有库的源地址
source 'http://git.test.com/luozhichao/privateRepo.git'
source 'https://github.com/CocoaPods/Specs.git'
pod install 											//此时可以在你的开发工程中进行调试你的组件
git add .
git commit -s -m  "init commit of userModerManager bundle"
git push origin master
git tag -m "first release" "0.1.0" 			//修改podspec文件，description，source路径要是公开的代码路径，tag值要对应好
git push --tags

进行HYDLSUserManager.podspec文件校验
pod lib lint
因为HYDLSUserManager依赖了HYDCache这个私有库，所以会报：Unable to find a specification for `HYDCache` depended upon by `HYDLSUserManager`这个错误。


此时指定私有库源地址进行校验即可： 
pod lib lint --verbose --allow-warnings --sources='http://git.test.com/luozhichao/privateRepo.git,https://github.com/CocoaPods/Specs.git'

向Spec Repo提交podspec
pod repo push privateRepo HYDLSUserManager.podspec
由于上一步同样的原因，会报以下错误：

此时添加私有库源地址执行以下命令：(附上成功截图)
pod repo push privateRepo HYDLSUserManager.podspec --verbose --allow-warnings --sources='http://git.test.com/luozhichao/privateRepo.git,https://github.com/CocoaPods/Specs.git'


将私有库打包成类库（.a或者framework）对外发布
需要使用一个cocoapods的插件cocoapods-packager来完成类库的打包。当然也可以手动编译打包，但是过程会相当繁琐。
安装： sudo gem install cocoapods-packager
打包： pod package WZLog.podspec  --library  --force
--library指定打包成.a文件，如果不带上将会打包成.framework文件
ps:在将framework打包好之后，可以选择新建一个git工程对其进行专门的发布库版本(百融SDK)，也可以通过修改当前工程的podspec文件，增加podspec文件的版本号和发布内容，使用当前工程进行库的发布(WZLog)

工程中使用HYDLSUserManager组件
修改工程的podfile文件，添加pod 'HYDLSUserManager'
执行 pod update命令即可引入
在工程中引入#import <HYDLSUserManager/HYDLSUserManager.h> //用尖扣号引用的好处是可以在源码和framework上面通用


一些有用的命令
pod repo update privateRepo		//更新指定的私有仓库
pod repo			        //列出本地的所有仓库


遇到的一些坑
1、当引入依赖的其它库时，#import "AFNetworking.h" 会报 ：error: include of non-modular header inside framework module 'HYDNetWork.ApiHttpRequestUtil':xxx
改为：#import <AFNetworking/AFNetworking.h>
本次则是需要改为：#import <HYDCache/HYDCache.h>
2、执行pod repo push推送本地spec到私有仓库时报：[!] The repo `privateRepo` at `../../../../../.cocoapods/repos/privateRepo` is not clean
cd ~/.cocoapods/repos/privateRepo 目录执行git status --porcelain查看，删除本不该存在的文件
3、私有库中pod引入了第三方的私有库静态库报错：

1)注释掉podfile中的 use_frameworks! 后则可以pod install 成功 (https://segmentfault.com/a/1190000007076865)
2)pod lib lint 时通过添加 --use-libraries 参数即可验证通过，pod repo push 时同理
ps：原理和另一种解决方法：http://www.cocoachina.com/ios/20170427/19136.html

4、打包静态库时报错：[!] podspec has binary-only depedencies, mangling not possible.
     1) pod package WZStatisticHelper.podspec --no-mangle --exclude-deps --spec-sources='http://git.test.com/luozhichao/privateRepo.git,https://github.com/CocoaPods/Specs.git' 
         --no-mangle:是否混淆符号，由于依赖其它二进制的framework所以提示混淆失败。加上此标志不混淆生成framework，但是进行pod lib lint校验时会提示符号重复,所以添加--exclude-deps
 --exclude-deps:剔除依赖的三方库文件的符号,然后在进行pod lib lint校验即可

私有库引用第三方SDK
准备好支持全架构的.a和.framework库文件, 主要是修改*.podspec文件的两个参数
.a: s.vendored_libraries  = 'Classes/ThirdParty/*.{a}'
.framework: s.vendored_frameworks = 'RKBluetoothLEKit/*.{framework}'
注意：发布.a或者.framework时要把其依赖的系统库写到spec中(参看百容SDK)

私有库引用了系统的SDK
.a:  s.libraries  = 'z.1.2.5'          //删除前缀lib和后缀.tbd或者dylib
.framework:  s.frameworks = 'UIKit','Foundation', 'WebKit' 

问题：可不可以针对不同的cpu架构，发布不同的私有库？
cocoaPods不鼓励这样做，暂时不可以。https://stackoverflow.com/questions/36618252/cocoapods-podspec-push-without-build-simulator-architecture

参考文章
http://www.jianshu.com/p/80eeb5bc8834
http://blog.csdn.net/andanlan/article/details/50515434
http://www.jianshu.com/p/d6a592d6fced
http://www.jianshu.com/p/a181069fc308
http://www.jianshu.com/p/9eea3e7cb3a1
