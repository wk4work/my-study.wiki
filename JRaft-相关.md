<html>
<body>
<!--StartFragment--><p><img class="editor-inline-macro" src="https://wiki.weex.tech/plugins/servlet/confluence/placeholder/macro?definition=e3RvYzpvdXRsaW5lPXRydWV9&amp;locale=zh_CN&amp;version=2" data-macro-name="toc" data-macro-id="071a0d67-29d4-45a0-978e-753b3198f89c" data-macro-parameters="outline=true" data-macro-schema-version="1" /></p><h1>子页面</h1><p><img class="editor-inline-macro" src="https://wiki.weex.tech/plugins/servlet/confluence/placeholder/macro?definition=e2NoaWxkcmVufQ&amp;locale=zh_CN&amp;version=2" data-macro-name="children" data-macro-id="98987e65-ee72-4ad2-b870-210c7e01d5bb" data-macro-schema-version="2" /></p><h1>参考资料</h1><p><a href="https://www.zhenchao.io/2020/06/01/sofa/sofa-jraft-node-startup/">源码解析：启动流程</a></p><p><a href="https://www.sofastack.tech/projects/sofa-jraft/jraft-user-guide/">官方使用手册</a></p><h1>关键知识点</h1><h2>状态机提交</h2>
Node#apply(Task task): 提交一个新任务到 raft group，此方法是线程安全并且非阻塞，无论任务是否成功提交到 raft group，都会通过 task 关联的 closure done 通知到StateMachine#onApply(Iterator iter): 最核心的方法，应用任务列表到状态机，任务将按照提交顺序应用。请注意，当这个方法返回的时候，我们就认为这一批任务都已经成功应用到状态机上
--


<ol><li>一致性读与提交一样走log</li><li>一致性读可以主从发起</li></ol><!--EndFragment-->
</body>
</html>子页面

参考资料

[源码解析：启动流程](https://www.zhenchao.io/2020/06/01/sofa/sofa-jraft-node-startup/)

[官方使用手册](https://www.sofastack.tech/projects/sofa-jraft/jraft-user-guide/)

关键知识点
状态机提交

Node#apply(Task task): 提交一个新任务到 raft group，此方法是线程安全并且非阻塞，无论任务是否成功提交到 raft group，都会通过 task 关联的 closure done 通知到

StateMachine#onApply(Iterator iter): 最核心的方法，应用任务列表到状态机，任务将按照提交顺序应用。请注意，当这个方法返回的时候，我们就认为这一批任务都已经成功应用到状态机上

提交时非阻塞的，通过回调获取结果；
主从节点都通过状态机应用任务，返回即成功。

往 Leader 节点发送了一条指令。Leader 节点会将该指令封装成一条日志条目 LogEntry 记录到本地，并复制给集群中的其它 Follower 节点。当集群中过半数节点都完成了对该 LogEntry 的复制之后，Leader 节点认为可以提交该条目（即将该 LogEntry 的状态修改为 committed），并在未来的某个时刻将该 LogEntry 中的指令应用到本地存储介质中。

先写log到leader本地
过半确认指follower复制log，而不是回放log
回调后提交log，更改log状态
打快照
// 通常情况下，每次 `onSnapshotSave` 被调用都应该阻塞状态机（同步调用）以保证用户可以捕获当前状态机的状态，如果想通过异步 snapshot 来提升性能，
// 那么需要用户状态机支持快照读，并先同步读快照，再异步保存快照数据。
void onSnapshotSave(SnapshotWriter writer, Closure done);
打快照是阻塞的，但是可以通过一些条件来实现异步
线性一致性读

定义：在 t1 的时间我们写入了一个值，那么在 t1 之后，我们的读一定能读到这个值，不可能读到 t1 之前的值。

实现：将任何的读请求走一次 raft log，等这个 log 提交之后，在 apply 的时候从状态机里面读取值，我们就一定能够保证这个读取到的值是满足线性要求的。

请注意线性一致读可以在集群内的任何节点发起，并不需要强制要求放到 Leader 节点上，也可以在 Follower 执行，因此可以大大降低 Leader 的读取压力。

一致性读与提交一样走log
一致性读可以主从发起