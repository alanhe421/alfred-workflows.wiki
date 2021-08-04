部分workflow采用的nodejs编写，因此这类workflow除了本身安装到Alfred中之外，电脑需要安装下node及，安装workflow所需要的包

1. Mac下启动终端应用terminal或者iterm2,执行`brew install node`
2. 如果workflow对应安装指南有其它包依赖，也需要安装下，比如ocr中需要`brew install pngpaste `
3. 进入Alfred workflow下，选中安装的workflow，单击右键，选择`Open in Terminal`,执行`npm install`安装所需包即可




安装完毕即可使用


