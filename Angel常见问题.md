# 1. 如何查看Master，Worker和PS的日志

在任务提交后，客户端日志会打印出Angel 任务的URL：

![客户端日志](https://github.com/Tencent/angel/blob/master/docs/img/client_log.png)

复制该URL，在浏览器中打开就可以看到任务的运行信息。
点击页面的log链接就可以打开Master日志页面了:

![Master日志链接](https://github.com/Tencent/angel/blob/master/docs/img/master_log.png)

如果任务还在运行中，查看Worker和PS日志比较简单，直接点击页面的Worker和PS的连接就可以了：

![Worker和PS运行状态](https://github.com/Tencent/angel/blob/master/docs/img/Worker_PS_state.png)

如果任务已经运行完成，查看Worker和PS日志会稍微麻烦一些。
首先需要找到运行Worker和PS的节点地址和container id，查找方式是打开Master日志，以Worker和PS id为关键字搜索：

![查找PS 地址和container id](https://github.com/Tencent/angel/blob/master/docs/img/worker_ps_log_link.png)

然后，组装日志链接，就可以在页面上看到具体的Worker和PS日志了：

![PS日志](https://github.com/Tencent/angel/blob/master/docs/img/ps_log.png)

