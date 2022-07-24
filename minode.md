![image](https://[raw.githubusercontent.com](https://raw.githubusercontent.com/czysoft/czyminode/master/img/ED00397-500.jpg)/czysoft/czyminode/master/img/ED00397-500.jpg)
本来这是套不错的模块，但是扩展不更新好多年了，已经不支持v2以上的核心板。
所以我自己写了一套

发现的问题：
1.开关模块(switch)有点问题，上拉电阻太大，核心板读到的pin状态不对，拉不上来。把10k的电阻改成220欧，就好了。
![image](img/switchfix.jpg)
![image](img/20220723_142103.jpg)

2.人体红外检测模块(PIR)有点问题，10k的限流电阻太大，核心板读到的pin状态不对，拉不上来。a脚不重复设置，显得更不灵了。建议买个更好用模块代替。
![image](img/pirfix.jpg)

3.喇叭模块不能用，给它信号芯片发烫，原始代码里也没有这个功能模块的代码。我自己拿手头的模块做了一个，测试过好用。
![image](img/speaker.jpg)
![image](img/speaker.mp4)
这个模块是要5v电源，支持双声道，我只使用了一个声道。
