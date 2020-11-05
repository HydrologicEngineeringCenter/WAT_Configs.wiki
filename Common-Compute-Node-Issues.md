We experienced the following exception on a compute node when the personal config had not loaded the gridgaincompute.jar


2020-06-15 10:58:37.631 -0700 SEVERE: (IgniteUtils.java:4115) Failed to execute job due to unexpected runtime exception [jobId=170ce19b271-d064ef3f-7c35-4fd0-aeef-219ec2bbd5b3, ses=GridJobSessionImpl [ses=GridTaskSessionImpl [taskName=hec2.wat.plugin.gridgaincompute.FrmComputeTask, dep=LocalDeployment [super=GridDeployment [ts=1592243603953, depMode=SHARED, clsLdr=sun.misc.Launcher$AppClassLoader@764c12b6, clsLdrId=1f94d19b271-d064ef3f-7c35-4fd0-aeef-219ec2bbd5b3, userVer=0, loc=true, sampleClsName=java.lang.String, pendingUndeploy=false, undeployed=false, usage=0]], taskClsName=hec2.wat.plugin.gridgaincompute.FrmComputeTask, sesId=45fbe19b271-7ff4f9ed-84fe-4b05-8f92-6a230e9dc6dc, startTime=1592243797734, endTime=9223372036854775807, taskNodeId=7ff4f9ed-84fe-4b05-8f92-6a230e9dc6dc, clsLdr=sun.misc.Launcher$AppClassLoader@764c12b6, closed=false, cpSpi=null, failSpi=null, loadSpi=null, usage=1, fullSup=false, subjId=7ff4f9ed-84fe-4b05-8f92-6a230e9dc6dc, mapFut=IgniteFuture [orig=GridFutureAdapter [resFlag=0, res=null, startTime=1592243794671, endTime=0, ignoreInterrupts=false, lsnr=null, state=INIT]]], jobId=170ce19b271-d064ef3f-7c35-4fd0-aeef-219ec2bbd5b3]]
javax.cache.CacheException: class org.apache.ignite.IgniteInterruptedException: Failed to wait for asynchronous operation permit (thread got interrupted).
at org.apache.ignite.internal.processors.cache.GridCacheUtils.convertToCacheException(GridCacheUtils.java:1618)
at org.apache.ignite.internal.processors.cache.IgniteCacheProxy.cacheException(IgniteCacheProxy.java:1841)
at org.apache.ignite.internal.processors.cache.IgniteCacheProxy.get(IgniteCacheProxy.java:871)
at hec2.wat.plugin.gridgaincompute.synch.blocks.BlocksFileSystem.fileExists(BlocksFileSystem.java:435)
at hec2.wat.plugin.gridgaincompute.synch.blocks.BlocksFileSystem.copyFiles(BlocksFileSystem.java:191)
at hec2.wat.plugin.gridgaincompute.synch.blocks.BlocksNodeSynchronization.pullStudy(BlocksNodeSynchronization.java:156)
at hec2.wat.plugin.gridgaincompute.FrmComputeJob.execute(FrmComputeJob.java:138)
at org.apache.ignite.internal.processors.job.GridJobWorker$2.call(GridJobWorker.java:509)
at org.apache.ignite.internal.util.IgniteUtils.wrapThreadLoader(IgniteUtils.java:6397)
at org.apache.ignite.internal.processors.job.GridJobWorker.execute0(GridJobWorker.java:503)
at org.apache.ignite.internal.processors.job.GridJobWorker.body(GridJobWorker.java:456)
at org.apache.ignite.internal.util.worker.GridWorker.run(GridWorker.java:110)
at java.util.concurrent.ThreadPoolExecutor.runWorker(ThreadPoolExecutor.java:1142)
at java.util.concurrent.ThreadPoolExecutor$Worker.run(ThreadPoolExecutor.java:617)
at java.lang.Thread.run(Thread.java:745)
Caused by: class org.apache.ignite.IgniteInterruptedException: Failed to wait for asynchronous operation permit (thread got interrupted).
at org.apache.ignite.internal.util.IgniteUtils$2.apply(IgniteUtils.java:724)
at org.apache.ignite.internal.util.IgniteUtils$2.apply(IgniteUtils.java:722)
... 15 more
Caused by: java.lang.InterruptedException
at java.util.concurrent.locks.AbstractQueuedSynchronizer.acquireSharedInterruptibly(AbstractQueuedSynchronizer.java:1302)
at java.util.concurrent.Semaphore.acquire(Semaphore.java:312)
at org.apache.ignite.internal.processors.cache.GridCacheAdapter.asyncOpAcquire(GridCacheAdapter.java:4324)
at org.apache.ignite.internal.processors.cache.distributed.dht.atomic.GridDhtAtomicCache.asyncOp(GridDhtAtomicCache.java:671)
at org.apache.ignite.internal.processors.cache.distributed.dht.atomic.GridDhtAtomicCache.getAsync(GridDhtAtomicCache.java:343)
at org.apache.ignite.internal.processors.cache.GridCacheAdapter.getAsync(GridCacheAdapter.java:4563)
at org.apache.ignite.internal.processors.cache.GridCacheAdapter.get(GridCacheAdapter.java:4545)
at org.apache.ignite.internal.processors.cache.GridCacheAdapter.get(GridCacheAdapter.java:1378)
at org.apache.ignite.internal.processors.cache.IgniteCacheProxy.get(IgniteCacheProxy.java:864)
... 12 more

-------------------------------------------------------------------------------------------------------------------------------------
Compute node cannot find WAT

Make sure your WAT_HOME is set to the right directory.  When downloading WAT, the version number may get written out in the folder and conflict with this path name.  
