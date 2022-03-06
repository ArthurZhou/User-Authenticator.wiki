# What's this?    了解一些代码的作用

## English
You may have some questions while reading the source codes, this page might solve your questions.

### `time.sleep(0.1) #refresh socket channel`
When you are sending messages one by one with no breaks in one socket channel, sometimes the program receives the same message as the last one. I don't want this to happen, so I add some delay to it to make sure that the socket channel has refreshed.


## 中文
在阅读源码时，您可能对一些内容产生疑惑。您也许可以在这里解决疑惑。

### `time.sleep(0.1) #refresh socket channel`
连续不间断地在一条网络通道内发送和接收数据时，有时可能会收到上一次接收的数据，我并不希望这样的事情发生，所以给它加了一些延迟，以确保socket通道已经刷新。

