# Retry机制


## 背景:
实际应用中，经常会出现本地或者服务器的断线，为了使用的稳定性，加入Retry机制以保证断线后能快速恢复到连接状态。

## 原理: 
1. **start** : 在socket断线回调时 `socketDidDisconnect`。
2. **reset** : 外部调用`connect`, 连接成功`didReceiveConnAck`, 或者客户是有意断开`disconnectExpectedly`.
> 注意: reset需要谨慎调用，否则会触发一直在重连。



# Fusing:

## 背景:
客户端有时会出现反复重连，一种情况是：连接server成功后又断开。由于是紧接着重连成功，所以Retry的delay机制不会被触发到，这样就造成了高频重连，某种意义上这也是对自家server的攻击。
针对这种情况，设计出了“过热保护”机制--fusing。

## 原理:
每次`doRetry`时，都会把这次操作的时间戳append到一个队列里。这个队列保持着**一定时间间隔**的数据，若append数据时，发现之前有expired的时间戳就会先移除。同时，会检查是否超出了该队列的**最大长度**。若超过，则会拒绝重连。
