<html>
<body>
<!--StartFragment--><p><img class="editor-inline-macro" src="https://wiki.weex.tech/plugins/servlet/confluence/placeholder/macro?definition=e3RvY30&amp;locale=zh_CN&amp;version=2" data-macro-name="toc" data-macro-id="66391cdf-46cd-440f-97b6-4c6d38255c86" data-macro-schema-version="1" /></p><h1>时间线</h1><p><img class="confluence-embedded-image" title="miracle &gt; 2024-03-29 quote-server-c 分片无法启动 &gt; image2024-3-29_2-17-6.png" data-linked-resource-default-alias="image2024-3-29_2-17-6.png" data-linked-resource-container-version="18" height="250" data-location="miracle &gt; 2024-03-29 quote-server-c 分片无法启动 &gt; image2024-3-29_2-17-6.png" data-linked-resource-id="74487244" src="https://wiki.weex.tech/download/attachments/74487242/image2024-3-29_2-17-6.png?version=1&amp;modificationDate=1711649826713&amp;api=v2" data-linked-resource-version="1" data-linked-resource-type="attachment" data-unresolved-comment-count="0" data-linked-resource-content-type="image/png" data-base-url="https://wiki.weex.tech" data-image-width="3793" data-image-src="/download/attachments/74487242/image2024-3-29_2-17-6.png?version=1&amp;modificationDate=1711649826713&amp;api=v2" data-image-height="683" /></p>
时间 | 操作 | 影响
-- | -- | --
00:26 | 节点资源升配 | leader从1=>0，纪元从24=>25
00:28:15 |   | 无主
00:35:45 |   | leader1，纪元27
00:38:15 |   | laeder1，纪元27=>28
00:58:15 |   | leader从1=>0，纪元28=>29
00:58:30 |   | 无主
01:34 |   | leader1，纪元39
01:36:40 |   | leader1，纪元39=>40
02:35 |   | 0节点下线?

<h1 class="auto-cursor-target">升版优化</h1><ol><li>手工处理，先处理从节点1，等从节点日志追上Leader</li><li>处理从节点2</li><li>处理主节点</li></ol><!--EndFragment-->
</body>
</html>时间线

时间	操作	影响
00:26	节点资源升配	leader从1=>0，纪元从24=>25
00:28:15	
	无主
00:35:45	
	leader1，纪元27
00:38:15	
	laeder1，纪元27=>28
00:58:15	
	leader从1=>0，纪元28=>29
00:58:30	
	无主
01:34	
	leader1，纪元39
01:36:40	
	leader1，纪元39=>40
02:35	
	0节点下线?




终态节点1为 Leader

00:26:44 term=24/25 脑裂

[日志](https://grafana-unimargin.weex.tech/explore?orgId=1&left=%7B%22datasource%22:%22ebc12ff2-4bb8-48d2-a0a4-586723915b7f%22,%22queries%22:%5B%7B%22refId%22:%22A%22,%22expr%22:%22%7Bapp%3D%5C%22unimargin-quote-server-c%5C%22,%20pod%3D%5C%22unimargin-quote-server-c-1%5C%22%7D%20%21%3D%20%60GC%60%20%21%3D%20%60LogAndMetricsServerInterceptor%20%60%20%21%3D%20%60ote-Disruptor%60%20%21%3D%20%60QuoteEventProducer%60%20%21%3D%20%60RocketmqClient%60%20%21%3D%20%60Market%60%20%7C%3D%20%60INFO%60%22,%22queryType%22:%22range%22,%22datasource%22:%7B%22type%22:%22loki%22,%22uid%22:%22ebc12ff2-4bb8-48d2-a0a4-586723915b7f%22%7D,%22editorMode%22:%22builder%22%7D%5D,%22range%22:%7B%22from%22:%221711642800000%22,%22to%22:%221711644600000%22%7D%7D)
```
2024-03-29 00:26:40.711	
2024-03-28T16:26:40.488200792Z stdout F 2024-03-28 16:26:40.488  INFO [00000000000000000000000000000000/0000000000000000/00] --- [tor-6-thread-20] com.alipay.sofa.jraft.core.NodeImpl      : Node <unimargin-quote-server-c/unimargin-quote-server-c-1.unimargin-quote-server-c-headless.unimargin.svc.cluster.local:9002> ignore PreVoteRequest from unimargin-quote-server-c-2.unimargin-quote-server-c-headless.unimargin.svc.cluster.local:9002, term=25, currTerm=24, because the leader unimargin-quote-server-c-1.unimargin-quote-server-c-headless.unimargin.svc.cluster.local:9002's lease is still valid.
2024-03-29 00:26:40.939	
2024-03-28T16:26:40.817667979Z stdout F 2024-03-28 16:26:40.817  INFO [00000000000000000000000000000000/0000000000000000/00] --- [utor-5-thread-1] .c.ClientServiceConnectionEventProcessor : Peer unimargin-quote-server-c-2.unimargin-quote-server-c-headless.unimargin.svc.cluster.local:9002 is connected
2024-03-29 00:26:42.941	
2024-03-28T16:26:42.84458367Z stdout F 2024-03-28 16:26:42.844  INFO [e11ccb7cf698e2dd91db6e96f08a7ff4/201a1f88df0cf5f6/01] --- [nio-8080-exec-4] c.w.e.u.quote.controller.HookController  : [preStop] checkPeerStateIsActive success. peerId=unimargin-quote-server-c-2.unimargin-quote-server-c-headless.unimargin.svc.cluster.local:9002, state=STATE_FOLLOWER
2024-03-29 00:26:42.941	
2024-03-28T16:26:42.844641801Z stdout F 2024-03-28 16:26:42.844  INFO [e11ccb7cf698e2dd91db6e96f08a7ff4/201a1f88df0cf5f6/01] --- [nio-8080-exec-4] c.w.e.u.quote.controller.HookController  : [preStop] waitAllPeerActive finish. isAllActive=true
2024-03-29 00:26:43.192	
2024-03-28T16:26:43.109387076Z stdout F 2024-03-28 16:26:43.109  INFO [e11ccb7cf698e2dd91db6e96f08a7ff4/201a1f88df0cf5f6/01] --- [nio-8080-exec-4] c.w.e.u.quote.controller.HookController  : [preStop] transferLeadership before. nextLeaderPeerId=unimargin-quote-server-c-2.unimargin-quote-server-c-headless.unimargin.svc.cluster.local:9002
2024-03-29 00:26:43.442	
2024-03-28T16:26:43.378136535Z stdout F 2024-03-28 16:26:43.377  INFO [e11ccb7cf698e2dd91db6e96f08a7ff4/201a1f88df0cf5f6/01] --- [nio-8080-exec-4] com.alipay.sofa.jraft.core.NodeImpl      : Node <unimargin-quote-server-c/unimargin-quote-server-c-1.unimargin-quote-server-c-headless.unimargin.svc.cluster.local:9002> starts to transfer leadership to peer unimargin-quote-server-c-2.unimargin-quote-server-c-headless.unimargin.svc.cluster.local:9002.
2024-03-29 00:26:43.442	
2024-03-28T16:26:43.378315429Z stdout F 2024-03-28 16:26:43.378  INFO [00000000000000000000000000000000/0000000000000000/00] --- [ler-Disruptor-0] c.w.e.u.quote.service.QuoteWorker        : shutdown QuoteWorker.
2024-03-29 00:26:43.442	
2024-03-28T16:26:43.385313401Z stdout F 2024-03-28 16:26:43.385  INFO [e11ccb7cf698e2dd91db6e96f08a7ff4/201a1f88df0cf5f6/01] --- [nio-8080-exec-4] c.w.e.u.quote.controller.HookController  : [preStop] transferLeadership finish. nextLeaderPeerId=unimargin-quote-server-c-2.unimargin-quote-server-c-headless.unimargin.svc.cluster.local:9002, status=Status[OK]
2024-03-29 00:26:43.693	
2024-03-28T16:26:43.474967102Z stdout F 2024-03-28 16:26:43.474  INFO [00000000000000000000000000000000/0000000000000000/00] --- [ler-Disruptor-0] c.w.e.u.quote.jraft.JraftStateMachine    : [onLeaderStop] jraftLeaderTerm=24, status=Status[ETRANSFERLEADERSHIP<10013>: Raft leader is transferring leadership to unimargin-quote-server-c-2.unimargin-quote-server-c-headless.unimargin.svc.cluster.local:9002]
2024-03-29 00:26:44.444	
2024-03-28T16:26:44.385472158Z stdout F 2024-03-28 16:26:44.385  INFO [e11ccb7cf698e2dd91db6e96f08a7ff4/201a1f88df0cf5f6/01] --- [duleThreadPool1] com.alipay.sofa.jraft.core.NodeImpl      : Node <unimargin-quote-server-c/unimargin-quote-server-c-1.unimargin-quote-server-c-headless.unimargin.svc.cluster.local:9002> failed to transfer leadership to peer unimargin-quote-server-c-2.unimargin-quote-server-c-headless.unimargin.svc.cluster.local:9002, reached timeout.
2024-03-29 00:26:44.695	
2024-03-28T16:26:44.451576412Z stdout F 2024-03-28 16:26:44.451  INFO [00000000000000000000000000000000/0000000000000000/00] --- [ler-Disruptor-0] c.w.e.u.quote.jraft.JraftStateMachine    : [onLeaderStart] jraftLeaderTerm=24 
2024-03-29 00:26:46.459	
2024-03-28T16:26:46.38540344Z stdout F 2024-03-28 16:26:46.385  INFO [e11ccb7cf698e2dd91db6e96f08a7ff4/201a1f88df0cf5f6/01] --- [nio-8080-exec-4] c.w.e.u.quote.controller.HookController  : [preStop] all finish
2024-03-29 00:26:46.459	
2024-03-28T16:26:46.425195747Z stdout F 2024-03-28 16:26:46.425  INFO [00000000000000000000000000000000/0000000000000000/00] --- [ionShutdownHook] n.d.b.g.s.s.GrpcServerLifecycle          : Completed gRPC server shutdown
2024-03-29 00:26:46.697	
2024-03-28T16:26:46.468021714Z stdout F 2024-03-28 16:26:46.467  INFO [00000000000000000000000000000000/0000000000000000/00] --- [ionShutdownHook] c.w.e.u.c.g.l.LoadBalancerRegistration   : JraftLoadBalancerProvider{policy=jraft, priority=3, available=true} was removed from the LoadBalancerRegistry
2024-03-29 00:26:46.697	
2024-03-28T16:26:46.470183244Z stdout F 2024-03-28 16:26:46.470  INFO [00000000000000000000000000000000/0000000000000000/00] --- [ionShutdownHook] com.alipay.sofa.jraft.core.NodeImpl      : Node <unimargin-quote-server-c/unimargin-quote-server-c-1.unimargin-quote-server-c-headless.unimargin.svc.cluster.local:9002> shutdown, currTerm=24 state=STATE_LEADER.
2024-03-29 00:26:46.697	
2024-03-28T16:26:46.47086537Z stdout F 2024-03-28 16:26:46.470  INFO [00000000000000000000000000000000/0000000000000000/00] --- [ionShutdownHook] com.alipay.sofa.jraft.core.Replicator    : Replicator Replicator [state=Replicate, statInfo=<running=IDLE, firstLogIndex=87633429432, lastLogIncluded=0, lastLogIndex=87633429440, lastTermIncluded=0>, peerId=unimargin-quote-server-c-2.unimargin-quote-server-c-headless.unimargin.svc.cluster.local:9002, waitId=9690480704, type=Follower] is going to quit
2024-03-29 00:26:46.697	
2024-03-28T16:26:46.476266506Z stdout F 2024-03-28 16:26:46.476  INFO [00000000000000000000000000000000/0000000000000000/00] --- [tor-10-thread-1] c.a.sofa.jraft.rpc.RpcRequestProcessor   : Connection disconnected: 10.1.51.214:47146
2024-03-29 00:26:46.697	
2024-03-28T16:26:46.476410529Z stdout F 2024-03-28 16:26:46.476  INFO [00000000000000000000000000000000/0000000000000000/00] --- [tor-10-thread-1] c.a.sofa.jraft.rpc.RpcRequestProcessor   : Connection disconnected: 10.1.49.5:60838
2024-03-29 00:26:46.705	
2024-03-28T16:26:46.486707099Z stdout F 2024-03-28 16:26:46.485  INFO [00000000000000000000000000000000/0000000000000000/00] --- [RPC-Processor-7] com.alipay.sofa.jraft.core.Replicator    : Replicator Replicator [state=Replicate, statInfo=<running=IDLE, firstLogIndex=87633429432, lastLogIncluded=0, lastLogIndex=87633429440, lastTermIncluded=0>, peerId=unimargin-quote-server-c-0.unimargin-quote-server-c-headless.unimargin.svc.cluster.local:9002, waitId=9690480703, type=Follower] is going to quit
2024-03-29 00:26:46.711	
2024-03-28T16:26:46.506415217Z stdout F 2024-03-28 16:26:46.506  INFO [00000000000000000000000000000000/0000000000000000/00] --- [ionShutdownHook] c.a.s.j.s.impl.LocalRaftMetaStorage      : Save raft meta, path=/data/jraft//raft_meta, term=24, votedFor=unimargin-quote-server-c-1.unimargin-quote-server-c-headless.unimargin.svc.cluster.local:9002, cost time=2 ms
2024-03-29 00:26:46.711	
2024-03-28T16:26:46.50654132Z stdout F 2024-03-28 16:26:46.506  INFO [00000000000000000000000000000000/0000000000000000/00] --- [ionShutdownHook] c.alipay.sofa.jraft.core.FSMCallerImpl   : Shutting down FSMCaller...
2024-03-29 00:26:46.711	
2024-03-28T16:26:46.508160118Z stdout F 2024-03-28 16:26:46.508  INFO [00000000000000000000000000000000/0000000000000000/00] --- [ionShutdownHook] c.w.e.u.quote.jraft.JraftStateMachine    : [onShutdown]
2024-03-29 00:26:46.711	
2024-03-28T16:26:46.511427204Z stdout F 2024-03-28 16:26:46.511  INFO [00000000000000000000000000000000/0000000000000000/00] --- [mpl-Disruptor-0] com.alipay.sofa.jraft.core.NodeImpl      : The number of active nodes decrement to 0.
2024-03-29 00:26:46.711	
2024-03-28T16:26:46.506449188Z stdout F 2024-03-28 16:26:46.506  WARN [00000000000000000000000000000000/0000000000000000/00] --- [ionShutdownHook] com.alipay.sofa.jraft.util.ThreadId      : ThreadId: Replicator [state=Destroyed, statInfo=<running=IDLE, firstLogIndex=87633429432, lastLogIncluded=0, lastLogIndex=87633429440, lastTermIncluded=0>, peerId=unimargin-quote-server-c-0.unimargin-quote-server-c-headless.unimargin.svc.cluster.local:9002, waitId=9690480703, type=Follower] already destroyed, ignore error code: 1001
2024-03-29 00:26:46.711	
2024-03-28T16:26:46.50654132Z stdout F 2024-03-28 16:26:46.506  INFO [00000000000000000000000000000000/0000000000000000/00] --- [ionShutdownHook] c.alipay.sofa.jraft.core.FSMCallerImpl   : Shutting down FSMCaller...
2024-03-29 00:26:46.711	
2024-03-28T16:26:46.508160118Z stdout F 2024-03-28 16:26:46.508  INFO [00000000000000000000000000000000/0000000000000000/00] --- [ionShutdownHook] c.w.e.u.quote.jraft.JraftStateMachine    : [onShutdown]
2024-03-29 00:26:46.711	
2024-03-28T16:26:46.511498345Z stdout F 2024-03-28 16:26:46.511  INFO [00000000000000000000000000000000/0000000000000000/00] --- [duleThreadPool2] c.a.s.j.u.LogScheduledThreadPoolExecutor : ThreadPool is terminated: JRaft-Node-ScheduleThreadPool, com.alipay.sofa.jraft.util.MetricScheduledThreadPoolExecutor@3c068fa1[Shutting down, pool size = 7, active threads = 0, queued tasks = 0, completed tasks = 54418951].
2024-03-29 00:26:46.711	
2024-03-28T16:26:46.512284694Z stdout F 2024-03-28 16:26:46.512  INFO [00000000000000000000000000000000/0000000000000000/00] --- [ionShutdownHook] c.alipay.sofa.jraft.util.RepeatedTimer   : Destroy timer: RepeatedTimer{timeout=null, stopped=true, running=false, destroyed=true, invoking=false, timeoutMs=1000, name='JRaft-ElectionTimer-<unimargin-quote-server-c/unimargin-quote-server-c-1.unimargin-quote-server-c-headless.unimargin.svc.cluster.local:9002>'}.
2024-03-29 00:26:46.711	
2024-03-28T16:26:46.512712254Z stdout F 2024-03-28 16:26:46.512  INFO [00000000000000000000000000000000/0000000000000000/00] --- [ionShutdownHook] c.alipay.sofa.jraft.util.RepeatedTimer   : Destroy timer: RepeatedTimer{timeout=null, stopped=true, running=false, destroyed=true, invoking=false, timeoutMs=1000, name='JRaft-VoteTimer-<unimargin-quote-server-c/unimargin-quote-server-c-1.unimargin-quote-server-c-headless.unimargin.svc.cluster.local:9002>'}.
2024-03-29 00:26:46.711	
2024-03-28T16:26:46.513168444Z stdout F 2024-03-28 16:26:46.513  INFO [00000000000000000000000000000000/0000000000000000/00] --- [ionShutdownHook] c.alipay.sofa.jraft.util.RepeatedTimer   : Destroy timer: RepeatedTimer{timeout=null, stopped=true, running=false, destroyed=true, invoking=false, timeoutMs=500, name='JRaft-StepDownTimer-<unimargin-quote-server-c/unimargin-quote-server-c-1.unimargin-quote-server-c-headless.unimargin.svc.cluster.local:9002>'}.
2024-03-29 00:26:46.711	
2024-03-28T16:26:46.513548113Z stdout F 2024-03-28 16:26:46.513  INFO [00000000000000000000000000000000/0000000000000000/00] --- [ionShutdownHook] c.alipay.sofa.jraft.util.RepeatedTimer   : Destroy timer: RepeatedTimer{timeout=null, stopped=true, running=false, destroyed=true, invoking=false, timeoutMs=3600000, name='JRaft-SnapshotTimer-<unimargin-quote-server-c/unimargin-quote-server-c-1.unimargin-quote-server-c-headless.unimargin.svc.cluster.local:9002>'}.
2024-03-29 00:26:46.711	
2024-03-28T16:26:46.514787321Z stdout F 2024-03-28 16:26:46.514  INFO [00000000000000000000000000000000/0000000000000000/00] --- [ionShutdownHook] com.alipay.sofa.jraft.RaftGroupService   : Stop the RaftGroupService successfully.
2024-03-29 00:26:46.711	
2024-03-28T16:26:46.544005641Z stdout F 2024-03-28 16:26:46.543  INFO [00000000000000000000000000000000/0000000000000000/00] --- [ionShutdownHook] .c.NacosValueAnnotationBeanPostProcessor : class com.alibaba.nacos.spring.context.annotation.config.NacosValueAnnotationBeanPostProcessor was destroying!
2024-03-29 00:26:46.711	
2024-03-28T16:26:46.544105414Z stdout F 2024-03-28 16:26:46.544  INFO [00000000000000000000000000000000/0000000000000000/00] --- [ionShutdownHook] AnnotationNacosInjectedBeanPostProcessor : com.alibaba.nacos.spring.factory.DelegatingNamingService@7c0b2ddc was destroying!
2024-03-29 00:26:46.711	
2024-03-28T16:26:46.54435471Z stdout F 2024-03-28 16:26:46.544  INFO [00000000000000000000000000000000/0000000000000000/00] --- [RPC-Processor-7] c.a.s.jraft.util.LogThreadPoolExecutor   : ThreadPool is terminated: JRaft-RPC-Processor, com.alipay.sofa.jraft.util.MetricThreadPoolExecutor@7733bd6b[Shutting down, pool size = 0, active threads = 0, queued tasks = 0, completed tasks = 449].
2024-03-29 00:26:46.711	
2024-03-28T16:26:46.551160718Z stdout F 2024-03-28 16:26:46.551  INFO [00000000000000000000000000000000/0000000000000000/00] --- [ler-Disruptor-0] c.w.e.u.quote.jraft.JraftStateMachine    : [onLeaderStop] jraftLeaderTerm=24, status=Status[ESHUTDOWN<1007>: Raft node is going to quit.]
2024-03-29 00:26:46.711	
2024-03-28T16:26:46.659359246Z stdout F 2024-03-28 16:26:46.659  INFO [00000000000000000000000000000000/0000000000000000/00] --- [t-Executor-2344] c.a.s.j.storage.impl.RocksDBLogStorage   : DB destroyed, the db path is: /data/jraft//log.

[日志](https://grafana-unimargin.weex.tech/explore?orgId=1&left=%7B%22datasource%22:%22ebc12ff2-4bb8-48d2-a0a4-586723915b7f%22,%22queries%22:%5B%7B%22refId%22:%22A%22,%22expr%22:%22%7Bapp%3D%5C%22unimargin-quote-server-c%5C%22,%20pod%3D%5C%22unimargin-quote-server-c-0%5C%22%7D%20%21%3D%20%60GC%60%20%21%3D%20%60LogAndMetricsServerInterceptor%20%60%20%21%3D%20%60engine%60%20%21%3D%20%60QuoteEventProducer%60%20%21%3D%20%60RocketmqClient%60%20%21%3D%20%60Market%60%20%7C%3D%20%60INFO%60%22,%22queryType%22:%22range%22,%22datasource%22:%7B%22type%22:%22loki%22,%22uid%22:%22ebc12ff2-4bb8-48d2-a0a4-586723915b7f%22%7D,%22editorMode%22:%22builder%22%7D%5D,%22range%22:%7B%22from%22:%221711642800000%22,%22to%22:%221711644600000%22%7D%7D)

2024-03-29 00:26:40.622	
2024-03-28T16:26:40.488416518Z stdout F 2024-03-28 16:26:40.488  INFO [00000000000000000000000000000000/0000000000000000/00] --- [utor-6-thread-5] com.alipay.sofa.jraft.core.NodeImpl      : Node <unimargin-quote-server-c/unimargin-quote-server-c-0.unimargin-quote-server-c-headless.unimargin.svc.cluster.local:9002> ignore PreVoteRequest from unimargin-quote-server-c-2.unimargin-quote-server-c-headless.unimargin.svc.cluster.local:9002, term=25, currTerm=24, because the leader unimargin-quote-server-c-1.unimargin-quote-server-c-headless.unimargin.svc.cluster.local:9002's lease is still valid.
2024-03-29 00:26:40.872	
2024-03-28T16:26:40.870057648Z stdout F 2024-03-28 16:26:40.869  INFO [00000000000000000000000000000000/0000000000000000/00] --- [utor-5-thread-1] .c.ClientServiceConnectionEventProcessor : Peer unimargin-quote-server-c-2.unimargin-quote-server-c-headless.unimargin.svc.cluster.local:9002 is connected
2024-03-29 00:26:46.633	
2024-03-28T16:26:46.481496432Z stdout F 2024-03-28 16:26:46.481  INFO [00000000000000000000000000000000/0000000000000000/00] --- [utor-6-thread-2] com.alipay.sofa.jraft.core.NodeImpl      : Node <unimargin-quote-server-c/unimargin-quote-server-c-0.unimargin-quote-server-c-headless.unimargin.svc.cluster.local:9002> start vote and grant vote self, term=24.
2024-03-29 00:26:46.633	
2024-03-28T16:26:46.481574754Z stdout F 2024-03-28 16:26:46.481  INFO [00000000000000000000000000000000/0000000000000000/00] --- [ler-Disruptor-0] c.w.e.u.quote.jraft.JraftStateMachine    : [onStopFollowing] ctx=LeaderChangeContext [leaderId=unimargin-quote-server-c-1.unimargin-quote-server-c-headless.unimargin.svc.cluster.local:9002, term=24, status=Status[ERAFTTIMEDOUT<10001>: A follower's leader_id is reset to NULL as it begins to request_vote.]]
2024-03-29 00:26:46.633	
2024-03-28T16:26:46.49808801Z stdout F 2024-03-28 16:26:46.497  INFO [00000000000000000000000000000000/0000000000000000/00] --- [utor-6-thread-2] c.a.s.j.s.impl.LocalRaftMetaStorage      : Save raft meta, path=/data/jraft//raft_meta, term=25, votedFor=unimargin-quote-server-c-0.unimargin-quote-server-c-headless.unimargin.svc.cluster.local:9002, cost time=1 ms
2024-03-29 00:26:46.633	
2024-03-28T16:26:46.498110171Z stdout F 2024-03-28 16:26:46.498  INFO [00000000000000000000000000000000/0000000000000000/00] --- [utor-6-thread-2] com.alipay.sofa.jraft.core.NodeImpl      : Node <unimargin-quote-server-c/unimargin-quote-server-c-0.unimargin-quote-server-c-headless.unimargin.svc.cluster.local:9002> received TimeoutNowRequest from unimargin-quote-server-c-1.unimargin-quote-server-c-headless.unimargin.svc.cluster.local:9002, term=24.
2024-03-29 00:26:46.633	
2024-03-28T16:26:46.498474911Z stdout F 2024-03-28 16:26:46.498  INFO [00000000000000000000000000000000/0000000000000000/00] --- [RPC-Processor-2] com.alipay.sofa.jraft.core.NodeImpl      : Node <unimargin-quote-server-c/unimargin-quote-server-c-0.unimargin-quote-server-c-headless.unimargin.svc.cluster.local:9002> become leader of group, term=25, conf=unimargin-quote-server-c-0.unimargin-quote-server-c-headless.unimargin.svc.cluster.local:9002,unimargin-quote-server-c-1.unimargin-quote-server-c-headless.unimargin.svc.cluster.local:9002,unimargin-quote-server-c-2.unimargin-quote-server-c-headless.unimargin.svc.cluster.local:9002, oldConf=.
2024-03-29 00:26:46.639	
2024-03-28T16:26:46.508339092Z stdout F 2024-03-28 16:26:46.508  INFO [00000000000000000000000000000000/0000000000000000/00] --- [RPC-Processor-2] com.alipay.sofa.jraft.core.Replicator    : Replicator=Replicator [state=Created, statInfo=<running=null, firstLogIndex=0, lastLogIncluded=0, lastLogIndex=0, lastTermIncluded=0>, peerId=unimargin-quote-server-c-2.unimargin-quote-server-c-headless.unimargin.svc.cluster.local:9002, waitId=-1, type=Follower]@unimargin-quote-server-c-2.unimargin-quote-server-c-headless.unimargin.svc.cluster.local:9002 is started
2024-03-29 00:26:46.639	
2024-03-28T16:26:46.50982066Z stdout F 2024-03-28 16:26:46.509  INFO [00000000000000000000000000000000/0000000000000000/00] --- [tor-10-thread-1] c.a.sofa.jraft.rpc.RpcRequestProcessor   : Destroyed peer request context for unimargin-quote-server-c/PeerPair[unimargin-quote-server-c-0.unimargin-quote-server-c-headless.unimargin.svc.cluster.local:9002 -> unimargin-quote-server-c-1.unimargin-quote-server-c-headless.unimargin.svc.cluster.local:9002]
2024-03-29 00:26:46.640	
2024-03-28T16:26:46.537807848Z stdout F 2024-03-28 16:26:46.537  INFO [00000000000000000000000000000000/0000000000000000/00] --- [ler-Disruptor-0] c.w.e.u.quote.jraft.JraftStateMachine    : [onLeaderStart] jraftLeaderTerm=25
00:27 term 25=>26
# 节点1预投票从 25=>26
2024-03-29 00:27:18.181	
2024-03-28T16:27:18.104194886Z stdout F 2024-03-28 16:27:18.104  INFO [00000000000000000000000000000000/0000000000000000/00] --- [utor-6-thread-1] com.alipay.sofa.jraft.core.NodeImpl      : Node <unimargin-quote-server-c/unimargin-quote-server-c-0.unimargin-quote-server-c-headless.unimargin.svc.cluster.local:9002> ignore PreVoteRequest from unimargin-quote-server-c-1.unimargin-quote-server-c-headless.unimargin.svc.cluster.local:9002, term=25, currTerm=25, because the leader unimargin-quote-server-c-0.unimargin-quote-server-c-headless.unimargin.svc.cluster.local:9002's lease is still valid.
2024-03-29 00:27:19.433	
2024-03-28T16:27:19.32547233Z stdout F 2024-03-28 16:27:19.325  INFO [00000000000000000000000000000000/0000000000000000/00] --- [tor-6-thread-13] com.alipay.sofa.jraft.core.NodeImpl      : Node <unimargin-quote-server-c/unimargin-quote-server-c-0.unimargin-quote-server-c-headless.unimargin.svc.cluster.local:9002> ignore PreVoteRequest from unimargin-quote-server-c-1.unimargin-quote-server-c-headless.unimargin.svc.cluster.local:9002, term=26, currTerm=25, because the leader unimargin-quote-server-c-0.unimargin-quote-server-c-headless.unimargin.svc.cluster.local:9002's lease is still valid.
# 节点0重启/重新部署后检查失败
2024-03-29 00:27:59.996	
2024-03-28T16:27:59.847470646Z stdout F 2024-03-28 16:27:59.847  INFO [0cf3c110a32b7b1bfb5db1026a7b09df/ea8042a493beb9d9/01] --- [nio-8080-exec-3] c.w.e.u.quote.controller.HookController  : [preStop] checkPeerStateIsActive success. peerId=unimargin-quote-server-c-2.unimargin-quote-server-c-headless.unimargin.svc.cluster.local:9002, state=STATE_FOLLOWER
2024-03-29 00:27:59.996	
2024-03-28T16:27:59.849200712Z stdout F 2024-03-28 16:27:59.849  WARN [0cf3c110a32b7b1bfb5db1026a7b09df/ea8042a493beb9d9/01] --- [nio-8080-exec-3] c.w.e.u.quote.controller.HookController  : [preStop] checkPeerStateIsActive failure. peerId=unimargin-quote-server-c-1.unimargin-quote-server-c-headless.unimargin.svc.cluster.local:9002, class=java.net.UnknownHostException, message=unimargin-quote-server-c-1.unimargin-quote-server-c-headless.unimargin.svc.cluster.local
2024-03-29 00:27:59.996	
2024-03-28T16:27:59.849214662Z stdout F 2024-03-28 16:27:59.849  WARN [0cf3c110a32b7b1bfb5db1026a7b09df/ea8042a493beb9d9/01] --- [nio-8080-exec-3] c.w.e.u.quote.controller.HookController  : [preStop] waitAllPeerActive failure, so wait 3 seconds. retry=0
2024-03-29 00:27:59.996	
2024-03-28T16:27:59.893855943Z stdout F 2024-03-28 16:27:59.893  WARN [00000000000000000000000000000000/0000000000000000/00] --- [es-Thread-Send0] com.alipay.sofa.jraft.core.Replicator    : Fail to issue RPC to unimargin-quote-server-c-2.unimargin-quote-server-c-headless.unimargin.svc.cluster.local:9002, consecutiveErrorTimes=1, error=Status[EINTERNAL<1004>: RPC exception:Invoke timeout when invoke with callback.The address is 10.1.49.5:9002]
2024-03-29 00:27:59.996	
2024-03-28T16:27:59.915562546Z stdout F 2024-03-28 16:27:59.915 ERROR [00000000000000000000000000000000/0000000000000000/00] --- [er.local:9002>0] c.a.sofa.jraft.core.ReplicatorGroupImpl  : Fail to check replicator connection to peer=unimargin-quote-server-c-1.unimargin-quote-server-c-headless.unimargin.svc.cluster.local:9002, replicatorType=Follower.
# ...
2024-03-29 00:28:03.001	
2024-03-28T16:28:02.853443803Z stdout F 2024-03-28 16:28:02.853  WARN [0cf3c110a32b7b1bfb5db1026a7b09df/ea8042a493beb9d9/01] --- [nio-8080-exec-3] c.w.e.u.quote.controller.HookController  : [preStop] waitAllPeerActive failure, so wait 3 seconds. retry=1
2024-03-29 00:28:06.008	
2024-03-28T16:28:05.857104357Z stdout F 2024-03-28 16:28:05.857  WARN [0cf3c110a32b7b1bfb5db1026a7b09df/ea8042a493beb9d9/01] --- [nio-8080-exec-3] c.w.e.u.quote.controller.HookController  : [preStop] waitAllPeerActive failure, so wait 3 seconds. retry=2
2024-03-29 00:28:09.155	
2024-03-28T16:28:08.860347062Z stdout F 2024-03-28 16:28:08.860  INFO [0cf3c110a32b7b1bfb5db1026a7b09df/ea8042a493beb9d9/01] --- [nio-8080-exec-3] c.w.e.u.quote.controller.HookController  : [preStop] checkPeerStateIsActive success. peerId=unimargin-quote-server-c-2.unimargin-quote-server-c-headless.unimargin.svc.cluster.local:9002, state=STATE_FOLLOWER
2024-03-29 00:28:09.157	
2024-03-28T16:28:08.951313177Z stdout F 2024-03-28 16:28:08.948  INFO [0cf3c110a32b7b1bfb5db1026a7b09df/ea8042a493beb9d9/01] --- [nio-8080-exec-3] c.w.e.u.quote.controller.HookController  : [preStop] checkPeerStateIsActive success. peerId=unimargin-quote-server-c-1.unimargin-quote-server-c-headless.unimargin.svc.cluster.local:9002, state=STATE_FOLLOWER
2024-03-29 00:28:09.157	
2024-03-28T16:28:08.951650916Z stdout F 2024-03-28 16:28:08.948  INFO [0cf3c110a32b7b1bfb5db1026a7b09df/ea8042a493beb9d9/01] --- [nio-8080-exec-3] c.w.e.u.quote.controller.HookController  : [preStop] waitAllPeerActive finish. isAllActive=true
2024-03-29 00:28:09.157	
2024-03-28T16:28:08.951778659Z stdout F 2024-03-28 16:28:08.949  INFO [0cf3c110a32b7b1bfb5db1026a7b09df/ea8042a493beb9d9/01] --- [nio-8080-exec-3] c.w.e.u.quote.controller.HookController  : [preStop] transferLeadership before. nextLeaderPeerId=unimargin-quote-server-c-2.unimargin-quote-server-c-headless.unimargin.svc.cluster.local:9002
2024-03-29 00:28:09.168	
2024-03-28T16:28:08.952196791Z stdout F 2024-03-28 16:28:08.949  INFO [0cf3c110a32b7b1bfb5db1026a7b09df/ea8042a493beb9d9/01] --- [nio-8080-exec-3] com.alipay.sofa.jraft.core.NodeImpl      : Node <unimargin-quote-server-c/unimargin-quote-server-c-0.unimargin-quote-server-c-headless.unimargin.svc.cluster.local:9002> starts to transfer leadership to peer unimargin-quote-server-c-2.unimargin-quote-server-c-headless.unimargin.svc.cluster.local:9002.
2024-03-29 00:28:09.172	
2024-03-28T16:28:08.957519481Z stdout F 2024-03-28 16:28:08.955  INFO [0cf3c110a32b7b1bfb5db1026a7b09df/ea8042a493beb9d9/01] --- [nio-8080-exec-3] c.w.e.u.quote.controller.HookController  : [preStop] transferLeadership finish. nextLeaderPeerId=unimargin-quote-server-c-2.unimargin-quote-server-c-headless.unimargin.svc.cluster.local:9002, status=Status[OK]
```
# 尝试将 leader 转交给2但是失败，继续充当leader25
``` 
2024-03-29 00:28:10.035	
2024-03-28T16:28:09.842502892Z stdout F 2024-03-28 16:28:09.842  INFO [00000000000000000000000000000000/0000000000000000/00] --- [ler-Disruptor-0] c.w.e.u.quote.jraft.JraftStateMachine    : [onLeaderStop] jraftLeaderTerm=25, status=Status[ETRANSFERLEADERSHIP<10013>: Raft leader is transferring leadership to unimargin-quote-server-c-2.unimargin-quote-server-c-headless.unimargin.svc.cluster.local:9002]
2024-03-29 00:28:10.036	
2024-03-28T16:28:09.842609025Z stdout F 2024-03-28 16:28:09.842  WARN [00000000000000000000000000000000/0000000000000000/00] --- [tWorkerThread_2] RocketmqRemoting                         : execute callback in executor exception, maybe executor busy
2024-03-29 00:28:10.037	
2024-03-28T16:28:09.955724557Z stdout F 2024-03-28 16:28:09.955  INFO [0cf3c110a32b7b1bfb5db1026a7b09df/ea8042a493beb9d9/01] --- [duleThreadPool8] com.alipay.sofa.jraft.core.NodeImpl      : Node <unimargin-quote-server-c/unimargin-quote-server-c-0.unimargin-quote-server-c-headless.unimargin.svc.cluster.local:9002> failed to transfer leadership to peer unimargin-quote-server-c-2.unimargin-quote-server-c-headless.unimargin.svc.cluster.local:9002, reached timeout.
2024-03-29 00:28:10.037	
2024-03-28T16:28:09.991228745Z stdout F 2024-03-28 16:28:09.991  INFO [00000000000000000000000000000000/0000000000000000/00] --- [ler-Disruptor-0] c.w.e.u.quote.jraft.JraftStateMachine    : [onLeaderStart] jraftLeaderTerm=25
00:29 term=27
2024-03-29 00:29:22.170	
2024-03-28T16:29:22.118709508Z stdout F 2024-03-28 16:29:22.118  INFO [00000000000000000000000000000000/0000000000000000/00] --- [tor-6-thread-13] com.alipay.sofa.jraft.core.NodeImpl      : Node <unimargin-quote-server-c/unimargin-quote-server-c-1.unimargin-quote-server-c-headless.unimargin.svc.cluster.local:9002> ignore PreVoteRequest from unimargin-quote-server-c-0.unimargin-quote-server-c-headless.unimargin.svc.cluster.local:9002, term=28, currTerm=27, because the leader unimargin-quote-server-c-1.unimargin-quote-server-c-headless.unimargin.svc.cluster.local:9002's lease is still valid.
2024-03-29 00:29:22.420	
2024-03-28T16:29:22.390993081Z stdout F 2024-03-28 16:29:22.390  INFO [00000000000000000000000000000000/0000000000000000/00] --- [utor-5-thread-1] .c.ClientServiceConnectionEventProcessor : Peer unimargin-quote-server-c-0.unimargin-quote-server-c-headless.unimargin.svc.cluster.local:9002 is connected
2024-03-29 00:29:22.422	
2024-03-28T16:29:22.392772273Z stdout F 2024-03-28 16:29:22.392  INFO [00000000000000000000000000000000/0000000000000000/00] --- [utor-5-thread-1] com.alipay.sofa.jraft.core.Replicator    : Replicator=Replicator [state=Created, statInfo=<running=null, firstLogIndex=0, lastLogIncluded=0, lastLogIndex=0, lastTermIncluded=0>, peerId=unimargin-quote-server-c-0.unimargin-quote-server-c-headless.unimargin.svc.cluster.local:9002, waitId=-1, type=Follower]@unimargin-quote-server-c-0.unimargin-quote-server-c-headless.unimargin.svc.cluster.local:9002 is started
2024-03-29 00:35:30.666	
2024-03-28T16:35:30.426660017Z stdout F 2024-03-28 16:35:30.425  INFO [00000000000000000000000000000000/0000000000000000/00] --- [ler-Disruptor-0] c.w.e.u.quote.jraft.JraftStateMachine    : [onStopFollowing] ctx=LeaderChangeContext [leaderId=unimargin-quote-server-c-0.unimargin-quote-server-c-headless.unimargin.svc.cluster.local:9002, term=25, status=Status[ERAFTTIMEDOUT<10001>: A follower's leader_id is reset to NULL as it begins to request_vote.]]
2024-03-29 00:35:30.666	
2024-03-28T16:35:30.430379913Z stdout F 2024-03-28 16:35:30.430  INFO [00000000000000000000000000000000/0000000000000000/00] --- [ler-Disruptor-0] c.w.e.u.quote.jraft.JraftStateMachine    : [onLeaderStart] jraftLeaderTerm=27
00:38:06 term=28
2024-03-29 00:38:06.460	
2024-03-28T16:38:06.23948379Z stdout F 2024-03-28 16:38:06.239  INFO [00000000000000000000000000000000/0000000000000000/00] --- [ler-Disruptor-0] c.w.e.u.quote.jraft.JraftStateMachine    : [onStartFollowing] ctx=LeaderChangeContext [leaderId=unimargin-quote-server-c-1.unimargin-quote-server-c-headless.unimargin.svc.cluster.local:9002, term=28, status=Status[ENEWLEADER<10011>: Follower receives message from new leader with the same term.]]
2024-03-29 00:38:06.460	
2024-03-28T16:38:06.233034386Z stdout F 2024-03-28 16:38:06.232  INFO [00000000000000000000000000000000/0000000000000000/00] --- [utor-6-thread-6] c.a.s.j.s.impl.LocalRaftMetaStorage      : Save raft meta, path=/data/jraft//raft_meta, term=28, votedFor=unimargin-quote-server-c-1.unimargin-quote-server-c-headless.unimargin.svc.cluster.local:9002, cost time=0 ms
2024-03-29 00:38:06.460	
2024-03-28T16:38:06.232526152Z stdout F 2024-03-28 16:38:06.232  INFO [00000000000000000000000000000000/0000000000000000/00] --- [utor-6-thread-6] c.a.s.j.s.impl.LocalRaftMetaStorage      : Save raft meta, path=/data/jraft//raft_meta, term=28, votedFor=0.0.0.0:0, cost time=0 ms
2024-03-29 00:38:06.460	
2024-03-28T16:38:06.232187103Z stdout F 2024-03-28 16:38:06.232  INFO [00000000000000000000000000000000/0000000000000000/00] --- [ler-Disruptor-0] c.w.e.u.quote.jraft.JraftStateMachine    : [onStopFollowing] ctx=LeaderChangeContext [leaderId=unimargin-quote-server-c-1.unimargin-quote-server-c-headless.unimargin.svc.cluster.local:9002, term=27, status=Status[EHIGHERTERMRESPONSE<10008>: Raft node receives higher term RequestVoteRequest.]]
2024-03-29 00:38:06.460	
2024-03-28T16:38:06.23208768Z stdout F 2024-03-28 16:38:06.231  INFO [00000000000000000000000000000000/0000000000000000/00] --- [utor-6-thread-6] com.alipay.sofa.jraft.core.NodeImpl      : Node <unimargin-quote-server-c/unimargin-quote-server-c-2.unimargin-quote-server-c-headless.unimargin.svc.cluster.local:9002> received RequestVoteRequest from unimargin-quote-server-c-1.unimargin-quote-server-c-headless.unimargin.svc.cluster.local:9002, term=28, currTerm=27.
2024-03-29 00:38:06.460	
2024-03-28T16:38:06.231241367Z stdout F 2024-03-28 16:38:06.231  INFO [00000000000000000000000000000000/0000000000000000/00] --- [utor-6-thread-1] com.alipay.sofa.jraft.core.NodeImpl      : Node <unimargin-quote-server-c/unimargin-quote-server-c-2.unimargin-quote-server-c-headless.unimargin.svc.cluster.local:9002> received PreVoteRequest from unimargin-quote-server-c-1.unimargin-quote-server-c-headless.unimargin.svc.cluster.local:9002, term=28, currTerm=27, granted=true, requestLastLogId=LogId [index=87639273659, term=27], lastLogId=LogId [index=87639273659, term=27].
2024-03-29 00:38:03.453	
2024-03-28T16:38:03.363869411Z stdout F 2024-03-28 16:38:03.363  INFO [00000000000000000000000000000000/0000000000000000/00] --- [tor-6-thread-18] com.alipay.sofa.jraft.core.NodeImpl      : Node <unimargin-quote-server-c/unimargin-quote-server-c-2.unimargin-quote-server-c-headless.unimargin.svc.cluster.local:9002> ignore PreVoteRequest from unimargin-quote-server-c-0.unimargin-quote-server-c-headless.unimargin.svc.cluster.local:9002, term=28, currTerm=27, because the leader unimargin-quote-server-c-1.unimargin-quote-server-c-headless.unimargin.svc.cluster.local:9002's lease is still valid.  




2024-03-29 00:38:06.476	
2024-03-28T16:38:06.238206101Z stdout F 2024-03-28 16:38:06.238  WARN [00000000000000000000000000000000/0000000000000000/00] --- [dEntriesThread0] com.alipay.sofa.jraft.core.NodeImpl      : Node <unimargin-quote-server-c/unimargin-quote-server-c-0.unimargin-quote-server-c-headless.unimargin.svc.cluster.local:9002> reject term_unmatched AppendEntriesRequest from unimargin-quote-server-c-1.unimargin-quote-server-c-headless.unimargin.svc.cluster.local:9002, term=28, prevLogIndex=87639273659, prevLogTerm=27, localPrevLogTerm=0, lastLogIndex=87635103328, entriesSize=0.
2024-03-29 00:38:06.476	
2024-03-28T16:38:06.238195261Z stdout F 2024-03-28 16:38:06.238  INFO [00000000000000000000000000000000/0000000000000000/00] --- [ler-Disruptor-0] c.w.e.u.quote.jraft.JraftStateMachine    : [onStartFollowing] ctx=LeaderChangeContext [leaderId=unimargin-quote-server-c-1.unimargin-quote-server-c-headless.unimargin.svc.cluster.local:9002, term=28, status=Status[ENEWLEADER<10011>: Follower receives message from new leader with the same term.]]
2024-03-29 00:38:06.476	
2024-03-28T16:38:06.233462594Z stdout F 2024-03-28 16:38:06.233  INFO [00000000000000000000000000000000/0000000000000000/00] --- [tor-6-thread-11] c.a.s.j.s.impl.LocalRaftMetaStorage      : Save raft meta, path=/data/jraft//raft_meta, term=28, votedFor=unimargin-quote-server-c-1.unimargin-quote-server-c-headless.unimargin.svc.cluster.local:9002, cost time=0 ms
2024-03-29 00:38:06.476	
2024-03-28T16:38:06.232664882Z stdout F 2024-03-28 16:38:06.232  INFO [00000000000000000000000000000000/0000000000000000/00] --- [tor-6-thread-11] c.a.s.j.s.impl.LocalRaftMetaStorage      : Save raft meta, path=/data/jraft//raft_meta, term=28, votedFor=0.0.0.0:0, cost time=1 ms
2024-03-29 00:38:06.476	
2024-03-28T16:38:06.232352994Z stdout F 2024-03-28 16:38:06.232  INFO [00000000000000000000000000000000/0000000000000000/00] --- [ler-Disruptor-0] c.w.e.u.quote.jraft.JraftStateMachine    : [onStopFollowing] ctx=LeaderChangeContext [leaderId=unimargin-quote-server-c-1.unimargin-quote-server-c-headless.unimargin.svc.cluster.local:9002, term=27, status=Status[EHIGHERTERMRESPONSE<10008>: Raft node receives higher term RequestVoteRequest.]]
2024-03-29 00:38:06.476	
2024-03-28T16:38:06.23222591Z stdout F 2024-03-28 16:38:06.232  INFO [00000000000000000000000000000000/0000000000000000/00] --- [tor-6-thread-11] com.alipay.sofa.jraft.core.NodeImpl      : Node <unimargin-quote-server-c/unimargin-quote-server-c-0.unimargin-quote-server-c-headless.unimargin.svc.cluster.local:9002> received RequestVoteRequest from unimargin-quote-server-c-1.unimargin-quote-server-c-headless.unimargin.svc.cluster.local:9002, term=28, currTerm=27.
2024-03-29 00:38:06.476	
2024-03-28T16:38:06.231543693Z stdout F 2024-03-28 16:38:06.231  INFO [00000000000000000000000000000000/0000000000000000/00] --- [tor-6-thread-12] com.alipay.sofa.jraft.core.NodeImpl      : Node <unimargin-quote-server-c/unimargin-quote-server-c-0.unimargin-quote-server-c-headless.unimargin.svc.cluster.local:9002> received PreVoteRequest from unimargin-quote-server-c-1.unimargin-quote-server-c-headless.unimargin.svc.cluster.local:9002, term=28, currTerm=27, granted=true, requestLastLogId=LogId [index=87639273659, term=27], lastLogId=LogId [index=87635103328, term=27]
01:36:40 term=40
2024-03-29 01:36:39.768	
2024-03-28T17:36:39.526663498Z stdout F 2024-03-28 17:36:39.526  INFO [00000000000000000000000000000000/0000000000000000/00] --- [tor-6-thread-13] c.a.s.j.s.impl.LocalRaftMetaStorage      : Save raft meta, path=/data/jraft//raft_meta, term=40, votedFor=unimargin-quote-server-c-1.unimargin-quote-server-c-headless.unimargin.svc.cluster.local:9002, cost time=0 ms
2024-03-29 01:36:39.768	
2024-03-28T17:36:39.526588635Z stdout F 2024-03-28 17:36:39.526  INFO [00000000000000000000000000000000/0000000000000000/00] --- [ler-Disruptor-0] c.w.e.u.quote.jraft.JraftStateMachine    : [onStopFollowing] ctx=LeaderChangeContext [leaderId=unimargin-quote-server-c-1.unimargin-quote-server-c-headless.unimargin.svc.cluster.local:9002, term=39, status=Status[EHIGHERTERMRESPONSE<10008>: Raft node receives higher term RequestVoteRequest.]]
2024-03-29 01:36:39.768	
2024-03-28T17:36:39.526169514Z stdout F 2024-03-28 17:36:39.526  INFO [00000000000000000000000000000000/0000000000000000/00] --- [tor-6-thread-13] c.a.s.j.s.impl.LocalRaftMetaStorage      : Save raft meta, path=/data/jraft//raft_meta, term=40, votedFor=0.0.0.0:0, cost time=1 ms
2024-03-29 01:36:39.768	
2024-03-28T17:36:39.525636729Z stdout F 2024-03-28 17:36:39.525  INFO [00000000000000000000000000000000/0000000000000000/00] --- [tor-6-thread-13] com.alipay.sofa.jraft.core.NodeImpl      : Node <unimargin-quote-server-c/unimargin-quote-server-c-2.unimargin-quote-server-c-headless.unimargin.svc.cluster.local:9002> received RequestVoteRequest from unimargin-quote-server-c-1.unimargin-quote-server-c-headless.unimargin.svc.cluster.local:9002, term=40, currTerm=39.
2024-03-29 01:36:39.768	
2024-03-28T17:36:39.524867058Z stdout F 2024-03-28 17:36:39.524  INFO [00000000000000000000000000000000/0000000000000000/00] --- [tor-6-thread-11] com.alipay.sofa.jraft.core.NodeImpl      : Node <unimargin-quote-server-c/unimargin-quote-server-c-2.unimargin-quote-server-c-headless.unimargin.svc.cluster.local:9002> received PreVoteRequest from unimargin-quote-server-c-1.unimargin-quote-server-c-headless.unimargin.svc.cluster.local:9002, term=40, currTerm=39, granted=true, requestLastLogId=LogId [index=87669360613, term=39], lastLogId=LogId [index=87669360613, term=39].
2024-03-29 01:36:39.768	
2024-03-28T17:36:39.533239478Z stdout F 2024-03-28 17:36:39.533  INFO [00000000000000000000000000000000/0000000000000000/00] --- [ler-Disruptor-0] c.w.e.u.quote.jraft.JraftStateMachine    : [onStartFollowing] ctx=LeaderChangeContext [leaderId=unimargin-quote-server-c-1.unimargin-quote-server-c-headless.unimargin.svc.cluster.local:9002, term=40, status=Status[ENEWLEADER<10011>: Follower receives message from new leader with the same term.]]






2024-03-29 01:36:39.556	
2024-03-28T17:36:39.532036403Z stdout F 2024-03-28 17:36:39.531  INFO [00000000000000000000000000000000/0000000000000000/00] --- [ler-Disruptor-0] c.w.e.u.quote.jraft.JraftStateMachine    : [onStartFollowing] ctx=LeaderChangeContext [leaderId=unimargin-quote-server-c-1.unimargin-quote-server-c-headless.unimargin.svc.cluster.local:9002, term=40, status=Status[ENEWLEADER<10011>: Follower receives message from new leader with the same term.]]
2024-03-29 01:36:39.556	
2024-03-28T17:36:39.526743769Z stdout F 2024-03-28 17:36:39.526  INFO [00000000000000000000000000000000/0000000000000000/00] --- [tor-6-thread-17] c.a.s.j.s.impl.LocalRaftMetaStorage      : Save raft meta, path=/data/jraft//raft_meta, term=40, votedFor=unimargin-quote-server-c-1.unimargin-quote-server-c-headless.unimargin.svc.cluster.local:9002, cost time=1 ms
2024-03-29 01:36:39.556	
2024-03-28T17:36:39.526207429Z stdout F 2024-03-28 17:36:39.526  INFO [00000000000000000000000000000000/0000000000000000/00] --- [tor-6-thread-17] c.a.s.j.s.impl.LocalRaftMetaStorage      : Save raft meta, path=/data/jraft//raft_meta, term=40, votedFor=0.0.0.0:0, cost time=0 ms
2024-03-29 01:36:39.556	
2024-03-28T17:36:39.525848062Z stdout F 2024-03-28 17:36:39.525  INFO [00000000000000000000000000000000/0000000000000000/00] --- [ler-Disruptor-0] c.w.e.u.quote.jraft.JraftStateMachine    : [onStopFollowing] ctx=LeaderChangeContext [leaderId=unimargin-quote-server-c-1.unimargin-quote-server-c-headless.unimargin.svc.cluster.local:9002, term=39, status=Status[EHIGHERTERMRESPONSE<10008>: Raft node receives higher term RequestVoteRequest.]]
2024-03-29 01:36:39.556	
2024-03-28T17:36:39.525746719Z stdout F 2024-03-28 17:36:39.525  INFO [00000000000000000000000000000000/0000000000000000/00] --- [tor-6-thread-17] com.alipay.sofa.jraft.core.NodeImpl      : Node <unimargin-quote-server-c/unimargin-quote-server-c-0.unimargin-quote-server-c-headless.unimargin.svc.cluster.local:9002> received RequestVoteRequest from unimargin-quote-server-c-1.unimargin-quote-server-c-headless.unimargin.svc.cluster.local:9002, term=40, currTerm=39.
2024-03-29 01:36:39.556	
2024-03-28T17:36:39.525143897Z stdout F 2024-03-28 17:36:39.525  INFO [00000000000000000000000000000000/0000000000000000/00] --- [tor-6-thread-14] com.alipay.sofa.jraft.core.NodeImpl      : Node <unimargin-quote-server-c/unimargin-quote-server-c-0.unimargin-quote-server-c-headless.unimargin.svc.cluster.local:9002> received PreVoteRequest from unimargin-quote-server-c-1.unimargin-quote-server-c-headless.unimargin.svc.cluster.local:9002, term=40, currTerm=39, granted=true, requestLastLogId=LogId [index=87669360613, term=39], lastLogId=LogId [index=87658718735, term=39].  
```
03:11

每隔1h，定时删除[日志](https://dev-awsthird-grafana.weex.tech/explore?orgId=1&left=%7B%22datasource%22:%22bc9b080f-0dd5-4811-979b-c2b92e8f64d7%22,%22queries%22:%5B%7B%22refId%22:%22A%22,%22expr%22:%22%7Bapp%3D%5C%22unimargin-quote-server-d%5C%22%7D%20%21%3D%20%60GC%60%20%21%3D%20%60QuoteEventProducer%60%20%21%3D%20%60engine%60%22,%22queryType%22:%22range%22,%22datasource%22:%7B%22type%22:%22loki%22,%22uid%22:%22bc9b080f-0dd5-4811-979b-c2b92e8f64d7%22%7D,%22editorMode%22:%22builder%22%7D%5D,%22range%22:%7B%22from%22:%22now-1h%22,%22to%22:%22now%22%7D%7D)
```
2024-03-29 03:11:29.572 
2024-03-28T19:11:29.407153895Z stdout F 2024-03-28 19:11:29.407 INFO [00000000000000000000000000000000/0000000000000000/00] --- [ault-Executor-2] c.a.s.j.storage.impl.RocksDBLogStorage : Truncated prefix logs in data path: /data/jraft//log from log index 87591419293 to 87658718736, cost 90 ms.
```
stg验证
调整副本数删除节点2对应卷

日志

# leader 本地重新保存快照
```
2024-03-29 15:09:37.355	
2024-03-29 07:09:37.124  INFO [00000000000000000000000000000000/0000000000000000/00] --- [JRaft-Group-Default-Executor-3] c.a.s.j.storage.impl.RocksDBLogStorage   : Truncated prefix logs in data path: /data/jraft//log from log index 7202423532 to 7206260462, cost 22 ms.
2024-03-29 15:09:37.105	
2024-03-29 07:09:37.098  INFO [00000000000000000000000000000000/0000000000000000/00] --- [JRaft-Group-Default-Executor-3] c.a.s.j.s.s.local.LocalSnapshotStorage   : Deleting snapshot /data/jraft//snapshot/snapshot_7206260461.
2024-03-29 15:09:37.105	
2024-03-29 07:09:37.097  INFO [00000000000000000000000000000000/0000000000000000/00] --- [JRaft-Group-Default-Executor-3] c.a.s.j.s.s.local.LocalSnapshotStorage   : Renaming /data/jraft/snapshot/temp to /data/jraft//snapshot/snapshot_7209989797.
2024-03-29 15:09:37.105	
2024-03-29 07:09:37.097  INFO [00000000000000000000000000000000/0000000000000000/00] --- [JRaft-Group-Default-Executor-3] c.a.s.j.s.s.local.LocalSnapshotStorage   : Deleting snapshot /data/jraft//snapshot/snapshot_7209989797.
2024-03-29 15:09:37.105	
2024-03-29 07:09:37.096  INFO [00000000000000000000000000000000/0000000000000000/00] --- [jraft-state-machine-0] c.w.e.u.quote.jraft.JraftStateMachine    : [onSnapshotSave] save success. duration: 468ms
2024-03-29 15:09:37.105	
2024-03-29 07:09:36.628  INFO [00000000000000000000000000000000/0000000000000000/00] --- [JRaft-FSMCaller-Disruptor-0] c.w.e.u.quote.jraft.JraftStateMachine    : [onSnapshotSave] start. currentMeta={"last_included_index":"7209989797","last_included_term":"47","peers":["unimargin-quote-server-d-0.unimargin-quote-server-d-headless.weex-third:9002","unimargin-quote-server-d-1.unimargin-quote-server-d-headless.weex-third:9002","unimargin-quote-server-d-2.unimargin-quote-server-d-headless.weex-third:9002"],"old_peers":[],"learners":[],"old_learners":[]}
```
# 告知 leader 安装快照成功
```
2024-03-29 15:06:59.384	
2024-03-29 07:06:59.133  INFO [00000000000000000000000000000000/0000000000000000/00] --- [JRaft-RPC-Processor-2] com.alipay.sofa.jraft.core.Replicator    : Node unimargin-quote-server-d:unimargin-quote-server-d-1.unimargin-quote-server-d-headless.weex-third:9002 received InstallSnapshotResponse from unimargin-quote-server-d-2.unimargin-quote-server-d-headless.weex-third:9002 lastIncludedIndex=7207011821 lastIncludedTerm=47 success=true
```
# 删除本地 7207011821 日志
```
2024-03-29 15:06:59.364	
2024-03-29 07:06:59.130  INFO [00000000000000000000000000000000/0000000000000000/00] --- [JRaft-Group-Default-Executor-1] c.a.s.j.storage.impl.RocksDBLogStorage   : Truncated prefix logs in data path: /data/jraft//log from log index 1 to 7207011822, cost 0 ms.
2024-03-29 15:06:59.364	
2024-03-29 07:06:59.125  INFO [00000000000000000000000000000000/0000000000000000/00] --- [JRaft-FSMCaller-Disruptor-0] c.w.e.u.quote.jraft.JraftStateMachine    : [onConfigurationCommitted] conf=unimargin-quote-server-d-0.unimargin-quote-server-d-headless.weex-third:9002,unimargin-quote-server-d-1.unimargin-quote-server-d-headless.weex-third:9002,unimargin-quote-server-d-2.unimargin-quote-server-d-headless.weex-third:9002
```
# 7207011821 快照安装完成
```
2024-03-29 15:06:59.364	
2024-03-29 07:06:59.124  INFO [00000000000000000000000000000000/0000000000000000/00] --- [JRaft-FSMCaller-Disruptor-0] c.w.e.u.quote.jraft.JraftStateMachine    : [onSnapshotLoad] load success. duration: 234ms
2024-03-29 15:06:59.113	
2024-03-29 07:06:58.890  INFO [00000000000000000000000000000000/0000000000000000/00] --- [JRaft-FSMCaller-Disruptor-0] c.w.e.u.quote.jraft.JraftStateMachine    : [onSnapshotLoad] start. snapshotMeta={"last_included_index":"7207011821","last_included_term":"47","peers":["unimargin-quote-server-d-0.unimargin-quote-server-d-headless.weex-third:9002","unimargin-quote-server-d-1.unimargin-quote-server-d-headless.weex-third:9002","unimargin-quote-server-d-2.unimargin-quote-server-d-headless.weex-third:9002"],"old_peers":[],"learners":[],"old_learners":[]}
2024-03-29 15:06:59.113	
2024-03-29 07:06:58.881  INFO [00000000000000000000000000000000/0000000000000000/00] --- [JRaft-Group-Default-Executor-0] c.a.s.j.s.s.local.LocalSnapshotStorage   : Renaming /data/jraft/snapshot/temp to /data/jraft//snapshot/snapshot_7207011821.
2024-03-29 15:06:59.113	
2024-03-29 07:06:58.881  INFO [00000000000000000000000000000000/0000000000000000/00] --- [JRaft-Group-Default-Executor-0] c.a.s.j.s.s.local.LocalSnapshotStorage   : Deleting snapshot /data/jraft//snapshot/snapshot_7207011821.
2024-03-29 15:06:58.131	
2024-03-29 07:06:58.067  INFO [00000000000000000000000000000000/0000000000000000/00] --- [Append-Entries-Thread-Send0] c.alipay.sofa.jraft.storage.FileService  : Initial file reader id in FileService is 46326449571145
2024-03-29 15:06:58.131	
2024-03-29 07:06:58.060  WARN [00000000000000000000000000000000/0000000000000000/00] --- [Append-Entries-Thread-Send0] com.alipay.sofa.jraft.core.Replicator    : Heartbeat to peer unimargin-quote-server-d-2.unimargin-quote-server-d-headless.weex-third:9002 failure, try to send a probe request.
2024-03-29 15:06:58.131	
2024-03-29 07:06:57.925  INFO [00000000000000000000000000000000/0000000000000000/00] --- [Bolt-conn-event-executor-5-thread-1] .c.ClientServiceConnectionEventProcessor : Peer unimargin-quote-server-d-2.unimargin-quote-server-d-headless.weex-third:9002 is connected
2024-03-29 15:06:58.111	
2024-03-29 07:06:58.100  INFO [00000000000000000000000000000000/0000000000000000/00] --- [JRaft-Group-Default-Executor-0] com.alipay.sofa.jraft.util.Recyclers     : -Djraft.recyclers.maxCapacityPerThread: 4096.
2024-03-29 15:06:58.111	
2024-03-29 07:06:58.091  INFO [00000000000000000000000000000000/0000000000000000/00] --- [Bolt-conn-event-executor-5-thread-1] .c.ClientServiceConnectionEventProcessor : Peer unimargin-quote-server-d-1.unimargin-quote-server-d-headless.weex-third:9002 is connected
```
# 节点2请求从 leader 安装快照，从0到7207011821
```
2024-03-29 15:06:58.111	
2024-03-29 07:06:58.071  INFO [00000000000000000000000000000000/0000000000000000/00] --- [Bolt-default-executor-6-thread-2] com.alipay.sofa.jraft.core.NodeImpl      : Node <unimargin-quote-server-d/unimargin-quote-server-d-2.unimargin-quote-server-d-headless.weex-third:9002> received InstallSnapshotRequest from unimargin-quote-server-d-1.unimargin-quote-server-d-headless.weex-third:9002, lastIncludedLogIndex=7207011821, lastIncludedLogTerm=47, lastLogId=LogId [index=0, term=0]. 2024-03-29 15:06:58.111	
```
# 加入 flowwer
```
2024-03-29 15:06:58.111	
2024-03-29 07:06:58.057  INFO [00000000000000000000000000000000/0000000000000000/00] --- [JRaft-FSMCaller-Disruptor-0] c.w.e.u.quote.jraft.JraftStateMachine    : [onStartFollowing] ctx=LeaderChangeContext [leaderId=unimargin-quote-server-d-1.unimargin-quote-server-d-headless.weex-third:9002, term=47, status=Status[ENEWLEADER<10011>: Raft node receives message from new leader with higher term.]]
```
# 节点2上线后本地没用快照可以加载
```
2024-03-29 07:06:57.865  INFO [00000000000000000000000000000000/0000000000000000/00] --- [main] com.alipay.sofa.jraft.core.NodeImpl      : Node <unimargin-quote-server-d/unimargin-quote-server-d-2.unimargin-quote-server-d-headless.weex-third:9002> init, term=0, lastLogId=LogId [index=0, term=0], conf=unimargin-quote-server-d-0.unimargin-quote-server-d-headless.weex-third:9002,unimargin-quote-server-d-1.unimargin-quote-server-d-headless.weex-third:9002,unimargin-quote-server-d-2.unimargin-quote-server-d-headless.weex-third:9002, oldConf=.
2024-03-29 15:06:57.860	
2024-03-29 07:06:57.828  WARN [00000000000000000000000000000000/0000000000000000/00] --- [main] c.a.s.j.s.s.local.LocalSnapshotStorage   : No data for snapshot reader /data/jraft//snapshot.
```
# 节点2下掉后
```
2024-03-29 15:06:57.630	
2024-03-29 07:06:57.623  WARN [00000000000000000000000000000000/0000000000000000/00] --- [Append-Entries-Thread-Send0] com.alipay.sofa.jraft.core.Replicator    : Fail to issue RPC to unimargin-quote-server-d-2.unimargin-quote-server-d-headless.weex-third:9002, consecutiveErrorTimes=6321, error=Status[EINTERNAL<1004>: Check connection[unimargin-quote-server-d-2.unimargin-quote-server-d-headless.weex-third:9002] fail and try to create new one]
```
指定删除节点0的容器组和卷
```
2024-03-29 15:58:49.634	
2024-03-29 07:58:49.427  INFO [00000000000000000000000000000000/0000000000000000/00] --- [JRaft-FSMCaller-Disruptor-0] c.a.s.j.s.snapshot.SnapshotExecutorImpl  : Node <unimargin-quote-server-d/unimargin-quote-server-d-0.unimargin-quote-server-d-headless.weex-third:9002> onSnapshotLoadDone, last_included_index: 7210733511
last_included_term: 47
peers: "unimargin-quote-server-d-0.unimargin-quote-server-d-headless.weex-third:9002"
peers: "unimargin-quote-server-d-1.unimargin-quote-server-d-headless.weex-third:9002"
peers: "unimargin-quote-server-d-2.unimargin-quote-server-d-headless.weex-third:9002"
2024-03-29 15:58:49.634	
2024-03-29 07:58:49.426  INFO [00000000000000000000000000000000/0000000000000000/00] --- [JRaft-Group-Default-Executor-1] c.a.s.j.storage.impl.RocksDBLogStorage   : Truncated prefix logs in data path: /data/jraft//log from log index 1 to 7210733512, cost 0 ms.
2024-03-29 15:58:49.633	
2024-03-29 07:58:49.420  INFO [00000000000000000000000000000000/0000000000000000/00] --- [JRaft-FSMCaller-Disruptor-0] c.w.e.u.quote.jraft.JraftStateMachine    : [onConfigurationCommitted] conf=unimargin-quote-server-d-0.unimargin-quote-server-d-headless.weex-third:9002,unimargin-quote-server-d-1.unimargin-quote-server-d-headless.weex-third:9002,unimargin-quote-server-d-2.unimargin-quote-server-d-headless.weex-third:9002
2024-03-29 15:58:49.633	
2024-03-29 07:58:49.420  INFO [00000000000000000000000000000000/0000000000000000/00] --- [JRaft-FSMCaller-Disruptor-0] c.w.e.u.quote.jraft.JraftStateMachine    : [onSnapshotLoad] load success. duration: 240ms
2024-03-29 15:58:49.577	
2024-03-29 07:58:49.427  INFO [00000000000000000000000000000000/0000000000000000/00] --- [JRaft-RPC-Processor-3] com.alipay.sofa.jraft.core.Replicator    : Node unimargin-quote-server-d:unimargin-quote-server-d-1.unimargin-quote-server-d-headless.weex-third:9002 received InstallSnapshotResponse from unimargin-quote-server-d-0.unimargin-quote-server-d-headless.weex-third:9002 lastIncludedIndex=7210733511 lastIncludedTerm=47 success=true
2024-03-29 15:58:49.383	
2024-03-29 07:58:49.179  INFO [00000000000000000000000000000000/0000000000000000/00] --- [JRaft-FSMCaller-Disruptor-0] c.w.e.u.quote.jraft.JraftStateMachine    : [onSnapshotLoad] start. snapshotMeta={"last_included_index":"7210733511","last_included_term":"47","peers":["unimargin-quote-server-d-0.unimargin-quote-server-d-headless.weex-third:9002","unimargin-quote-server-d-1.unimargin-quote-server-d-headless.weex-third:9002","unimargin-quote-server-d-2.unimargin-quote-server-d-headless.weex-third:9002"],"old_peers":[],"learners":[],"old_learners":[]}
2024-03-29 15:58:49.383	
2024-03-29 07:58:49.170  INFO [00000000000000000000000000000000/0000000000000000/00] --- [JRaft-Group-Default-Executor-0] c.a.s.j.s.s.local.LocalSnapshotStorage   : Renaming /data/jraft/snapshot/temp to /data/jraft//snapshot/snapshot_7210733511.
2024-03-29 15:58:49.383	
2024-03-29 07:58:49.170  INFO [00000000000000000000000000000000/0000000000000000/00] --- [JRaft-Group-Default-Executor-0] c.a.s.j.s.s.local.LocalSnapshotStorage   : Deleting snapshot /data/jraft//snapshot/snapshot_7210733511.
2024-03-29 15:58:48.632	
2024-03-29 07:58:48.405  INFO [00000000000000000000000000000000/0000000000000000/00] --- [JRaft-Group-Default-Executor-0] com.alipay.sofa.jraft.util.Recyclers     : -Djraft.recyclers.maxCapacityPerThread: 4096.
2024-03-29 15:58:48.632	
2024-03-29 07:58:48.395  INFO [00000000000000000000000000000000/0000000000000000/00] --- [Bolt-conn-event-executor-5-thread-1] .c.ClientServiceConnectionEventProcessor : Peer unimargin-quote-server-d-1.unimargin-quote-server-d-headless.weex-third:9002 is connected
2024-03-29 15:58:48.574	
2024-03-29 07:58:48.370  WARN [00000000000000000000000000000000/0000000000000000/00] --- [Append-Entries-Thread-Send1] com.alipay.sofa.jraft.core.Replicator    : Heartbeat to peer unimargin-quote-server-d-0.unimargin-quote-server-d-headless.weex-third:9002 failure, try to send a probe request.
2024-03-29 15:58:48.381	
2024-03-29 07:58:48.377  INFO [00000000000000000000000000000000/0000000000000000/00] --- [Bolt-default-executor-6-thread-2] com.alipay.sofa.jraft.core.NodeImpl      : Node <unimargin-quote-server-d/unimargin-quote-server-d-0.unimargin-quote-server-d-headless.weex-third:9002> received InstallSnapshotRequest from unimargin-quote-server-d-1.unimargin-quote-server-d-headless.weex-third:9002, lastIncludedLogIndex=7210733511, lastIncludedLogTerm=47, lastLogId=LogId [index=0, term=0].
2024-03-29 15:58:48.381	
2024-03-29 07:58:48.367  INFO [00000000000000000000000000000000/0000000000000000/00] --- [JRaft-FSMCaller-Disruptor-0] c.w.e.u.quote.jraft.JraftStateMachine    : [onStartFollowing] ctx=LeaderChangeContext [leaderId=unimargin-quote-server-d-1.unimargin-quote-server-d-headless.weex-third:9002, term=47, status=Status[ENEWLEADER<10011>: Raft node receives message from new leader with higher term.]]
2024-03-29 15:58:48.381	
2024-03-29 07:58:48.366  INFO [00000000000000000000000000000000/0000000000000000/00] --- [unimargin-quote-server-d/PeerPair[unimargin-quote-server-d-0.unimargin-quote-server-d-headless.weex-third:9002 -> unimargin-quote-server-d-1.unimargin-quote-server-d-headless.weex-third:9002]-AppendEntriesThread0] c.a.s.j.s.impl.LocalRaftMetaStorage      : Save raft meta, path=/data/jraft//raft_meta, term=47, votedFor=0.0.0.0:0, cost time=8 ms
2024-03-29 15:58:48.381	
2024-03-29 07:58:48.345  WARN [00000000000000000000000000000000/0000000000000000/00] --- [Bolt-default-executor-6-thread-1] c.a.s.jraft.rpc.impl.BoltRaftRpcFactory  : JRaft SET bolt.rpc.dispatch-msg-list-in-default-executor to be false for replicator pipeline optimistic.
2024-03-29 15:58:48.381	
2024-03-29 07:58:48.205  INFO [00000000000000000000000000000000/0000000000000000/00] --- [main] com.alipay.sofa.jraft.RaftGroupService   : Start the RaftGroupService successfully.
2024-03-29 15:58:48.381	
2024-03-29 07:58:48.185  INFO [00000000000000000000000000000000/0000000000000000/00] --- [main] com.alipay.sofa.jraft.core.NodeImpl      : Node <unimargin-quote-server-d/unimargin-quote-server-d-0.unimargin-quote-server-d-headless.weex-third:9002> init, term=0, lastLogId=LogId [index=0, term=0], conf=unimargin-quote-server-d-0.unimargin-quote-server-d-headless.weex-third:9002,unimargin-quote-server-d-1.unimargin-quote-server-d-headless.weex-third:9002,unimargin-quote-server-d-2.unimargin-quote-server-d-headless.weex-third:9002, oldConf=.
2024-03-29 15:58:48.381	
2024-03-29 07:58:48.145  WARN [00000000000000000000000000000000/0000000000000000/00] --- [main] c.a.s.j.s.s.local.LocalSnapshotStorage   : No data for snapshot reader /data/jraft//snapshot.
2024-03-29 15:58:48.381	
2024-03-29 07:58:48.139  INFO [00000000000000000000000000000000/0000000000000000/00] --- [main] c.alipay.sofa.jraft.core.FSMCallerImpl   : Starts FSMCaller successfully.
2024-03-29 15:58:48.073	
2024-03-29 07:58:47.933  WARN [00000000000000000000000000000000/0000000000000000/00] --- [Append-Entries-Thread-Send1] com.alipay.sofa.jraft.core.Replicator    : Fail to issue RPC to unimargin-quote-server-d-0.unimargin-quote-server-d-headless.weex-third:9002, consecutiveErrorTimes=891, error=Status[EINTERNAL<1004>: Check connection[unimargin-quote-server-d-0.unimargin-quote-server-d-headless.weex-third:9002] fail and try to create new one]
```
升版优化
手工处理，先处理从节点1，等从节点日志追上Leader
处理从节点2
处理主节点