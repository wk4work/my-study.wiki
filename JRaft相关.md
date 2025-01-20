# 参考资料
[源码解析：启动流程](https://www.zhenchao.io/2020/06/01/sofa/sofa-jraft-node-startup/)

[官方使用手册](https://www.sofastack.tech/projects/sofa-jraft/jraft-user-guide/)

# 关键知识点
## 状态机提交
```
Node#apply(Task task): 提交一个新任务到 raft group，此方法是线程安全并且非阻塞，无论任务是否成功提交到 raft group，都会通过 task 关联的 closure done 通知到

StateMachine#onApply(Iterator iter): 最核心的方法，应用任务列表到状态机，任务将按照提交顺序应用。请注意，当这个方法返回的时候，我们就认为这一批任务都已经成功应用到状态机上
```

1. 提交时非阻塞的，通过回调获取结果；
2. 主从节点都通过状态机应用任务，返回即成功。
```
往 Leader 节点发送了一条指令。Leader 节点会将该指令封装成一条日志条目 LogEntry 记录到本地，并复制给集群中的其它 Follower 节点。当集群中过半数节点都完成了对该 LogEntry 的复制之后，Leader 节点认为可以提交该条目（即将该 LogEntry 的状态修改为 committed），并在未来的某个时刻将该 LogEntry 中的指令应用到本地存储介质中。

```
1. 先写log到leader本地
2. 过半确认指follower复制log，而不是回放log
3. 回调后提交log，更改log状态
## 打快照
``` java
// 通常情况下，每次 `onSnapshotSave` 被调用都应该阻塞状态机（同步调用）以保证用户可以捕获当前状态机的状态，如果想通过异步 snapshot 来提升性能，
// 那么需要用户状态机支持快照读，并先同步读快照，再异步保存快照数据。
void onSnapshotSave(SnapshotWriter writer, Closure done);
```
打快照是阻塞的，但是可以通过一些条件来实现异步
## 线性一致性读
```
定义：在 t1 的时间我们写入了一个值，那么在 t1 之后，我们的读一定能读到这个值，不可能读到 t1 之前的值。

实现：将任何的读请求走一次 raft log，等这个 log 提交之后，在 apply 的时候从状态机里面读取值，我们就一定能够保证这个读取到的值是满足线性要求的。

请注意线性一致读可以在集群内的任何节点发起，并不需要强制要求放到 Leader 节点上，也可以在 Follower 执行，因此可以大大降低 Leader 的读取压力。

```
1. 一致性读与提交一样走log
2. 一致性读可以主从发起