# 开发类软件

- zsh+iTerm2 命令行（[zsh](https://ohmyz.sh/) 和 [iTerm2](https://www.iterm2.com/)）

  提供Git目录高亮；提供历史命令匹配，输入几个字母，再通过上下键即可快速输入以往命令；提供url直跳，按住command，然后直接在不选择url的情况下，点击url完成直跳；设置登录远端机等等。

  以下是我的环境变量设置，主要是Mac环境变量和alias快捷输入命令，我这人能少输几个字符就是几个，别人看我输入gs，gup的时候，通常处于懵逼态，哈哈~

  ```shell
  alias zshconfig="mate ~/.zshrc"
  alias ohmyzsh="mate ~/.oh-my-zsh"
  
  export SDK_ROOT=/Users/wuzengxiong/Documents/android_env/android-sdk-macosx/platform-tools:/Users/wuzengxiong/Documents/android_env/android-sdk-macosx/tools
  export ANDROID_HOME=/Users/wuzengxiong/Documents/android_env/android-sdk-macosx
  export ANDROID_SDK_HOME=/Users/wuzengxiong/Documents/android_env/android-sdk-macosx
  export GRADLE_HOME=/Users/wuzengxiong/Documents/android_env/gradle-4.4
  export NDK_ROOT=/Users/wuzengxiong/Documents/android_env/android-ndk-r10e
  export NDK_HOME=/Users/wuzengxiong/Documents/android_env/android-ndk-r10e
  export ANT_HOME=/Users/wuzengxiong/Documents/android_env/apache-ant-1.9.4
  export MYBINS=/Users/wuzengxiong/Documents/mybin
  export PHA=/Users/wuzengxiong/Documents/mybin/phantomjs-2.1.1-macosx/bin
  export IPA=/Users/wuzengxiong/Documents/mybin/smallapple-master/bin
  export NDKTOOL=/Users/wuzengxiong/Documents/android_env/android-ndk-r10e/toolchains/arm-linux-androideabi-4.8/prebuilt/darwin-x86_64/bin/
  export REDIS=/Users/wuzengxiong/Desktop/some-mmorpg-master/3rd/redis/src/
  export PATH=$PATH:$ANT_HOME/bin
  export PATH=$PATH:$GRADLE_HOME/bin
  export PATH=$PATH:$NDK_ROOT
  export PATH=$PATH:$NDK_HOME
  export PATH=$PATH:$SDK_ROOT
  export PATH=$PATH:$ANDROID_HOME
  export PATH=$PATH:$ANDROID_SDK_HOME
  export PATH=$PATH:$MYBINS
  export PATH=$PATH:$IPA
  export PATH=$PATH:$NDKTOOL
  export PATH=$PATH:$REDIS
  export HOMEBREW_NO_AUTO_UPDATE=true
  
  alias gup='gup(){ git stash; git pull --rebase; git stash pop};gup'
  alias gd='git diff'
  alias gs='git status'
  alias gc='git checkout --'
  alias gr='git reset'
  alias gp='git pull'
  alias cf='c++filt -n'
  alias hde='hde(){ hexo clean; hexo generate; hexo deploy -g};hde'
  ```

- [Hyper](https://github.com/zeit/hyper)  命令行，开采中...

- [Xcode](https://developer.apple.com/xcode/) 

  主题选择： Preferences->Fonts&Colors->Add->Midnight，所有字号13。[主题替换](https://github.com/tursunovic/xcode-themes)。

  可以通过Preferences->Key Bindings定制自己的快捷键。我的快捷键通常设为：

  调试执行下一句 Step Over 设为 F1；

  调试执切入函数 Step Into  设为 F2；

  调试暂停/继续 Pause/Continue 设为 F3 （主要是F1，F2，F3，方便操作）；

  command+B 编译；

  command+R 运行；

- [PyCharm ](https://www.jetbrains.com/pycharm/) PythonIDE（经常需要使用pyhton写脚本做数据拉取、字符串解析、网络请求压测等）

- [Sublime Text](https://www.sublimetext.com/) 最爱的文本编辑器

- [HomeBrew](https://brew.sh/index_zh-cn) 快速安装工作过程中需要各种命令，具体使用方式如下:

  ```shell
  安装软件，如：brew install oclint
  卸载软件，如：brew uninstall oclint
  搜索软件，如：brew search oclint
  更新软件，如：brew upgrade oclint
  查看安装列表， 如：brew list
  更新Homebrew，如：brew update
  ```

  安装wget： brew install wget

- [SecureCRT For Mac](http://www.sdifen.com/securecrt804.html) 跳板机远程登录 

- [Beyond Compare](https://www.scootersoftware.com/download.php) 图形化代码diff工具

- [GoLand](https://www.jetbrains.com/go/) GoIDE 

- [Dash](https://kapeli.com/dash) 涉及所有编程技术的接口合集，只要你硬盘够大，还是很有用的~ 

- [iosutil](https://github.com/xionghengheng/iosutil) 使用命令行快速从IOS手机导出/导入文件、安装IPA包以及查看crash等，和pp助手、itools说拜拜。

- [HandShaker](http://bbs.smartisan.com/forum-135-1.html) Mac平台下的Android文件传输工具，不过我个人都是用的Adb

- [FeHelper](https://github.com/zxlie/FeHelper) 一款优秀的chorme插件，集合了各种编解码工具，json可视化工具。

- [Charles](https://www.charlesproxy.com/) Mac下最好用的应用层抓包工具，具体使用参见我的blog~

- [WireShark](https://www.wireshark.org/) 彻底看清底层协议握手、传包流程

- [PostMan](https://www.getpostman.com/) web开发必备工具，可以模拟各种http请求，随意拼接参数，并能看到服务返回数据

- [掘金](https://juejin.im/) Chorme插件 github热榜还是有点用的~ 

# 流程设计软件

- [MindNode](https://mindnode.com/) 思维脑图软件，程序员必备，主要使用这款软件，比Xmind要流畅很多
- [Xmind](https://www.xmind.cn/) 最早使用的脑图软件，支持平台较多
- [幕布](https://mubu.com/) 根据提纲一键生成脑图
- [starUML](http://staruml.io/) 程序时序图绘制利器
- [Typora](https://www.typora.io/) Mac下最好MarkDown编辑器
- [Gliffy](https://go.gliffy.com/go/html5/launch)  简单流程图绘制，Chorme插件
- [OmniGraffle](https://www.omnigroup.com/omnigraffle/) 复杂流程图绘制工具

# Mac工具

- [Alfred](https://www.alfredapp.com/) 快速查找Mac所有App、文件
- [印象笔记](https://www.yinxiang.com/) 笔记工具
- [Manico](https://manico.im/) App快速切换工具
- [Paste](https://pasteapp.me/) 高级剪切板
- [IINA](https://lhc70000.github.io/iina/) 视频播放软件

# 其他

- [Latex在线简历制作](https://www.overleaf.com/) 简约风简历制作~(ShareLaTeX和overleaf已合并)
- [Max&IOS最新系统体验](https://ibeta.me/) 最新苹果系统体验

