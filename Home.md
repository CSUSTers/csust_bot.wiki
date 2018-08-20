# Welcome to the csust_bot wiki!

## bot介绍  
CSUST一群无聊的人开发出来的bot，在Telegram上使用。 在Telegram搜索 [@csust_bot](https://telegram.me/csust_bot) 即可找到该bot。 欢迎加入 [CSUST Telegram 技（xian）术（liao）群](https://t.me/csuster) 。  

## bot功能
* say_hello - 我是一只只会嗦hello的咸鱼。
* hello_to_all - Say hello to all group members  
* record - \<text> 人类的本质就是复读机，Bot也是一样的。bot将复读text  
* real_record - 复读机...复读机...复读机的开关。使用命令可以开启复读模式，当用户发送(文本或stickers)消息后bot将复读它们，再次使用此命令可以关闭复读模式，**group中需要admin权限使bot可以读取用户消息**。  
* all_links - 这里有一些链接，如果本校同学想要添加友链也可以联系哦  
* all_questions - 显示所有的问题  
* all_answers - 显示所有的问题和答案  
* answer - \<Num>  回答指定的问题  
* question - 随机问题  
* google - \<Key Words> Search Google...  
* ddg - \<Key Words> Search DuckDuckGo...  
* bing - \<Key Words> Search Bing...  
* search_baidu - \<Key Words> 在百毒搜索...  
* weather - \<CityName> 查询"CityName"的天气  
* banmyself - [time] 无参数时把自己ban掉[36,66]秒，可以指定参数来ban指定的时间，**在group中有admin的ban权限才可以ban掉用户**  
* fake_banmyself - 虚假的ban自己  


## 开发&&使用
只在Python3环境开发测试，不保证Python2能够运行。
需要安装的库有：
1. ` python-telegram-bot` 使用pip安装即可
2. `requests` 用于同图灵机器人发起交流。

## 快速部署
使用root用户执行以下命令（目前只支持Linux发行版）：

```bash
bash <(curl -sL https://raw.githubusercontent.com/CSUSTers/csust_bot/master/letsgo.sh)
```
