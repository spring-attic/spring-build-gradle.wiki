Go back to [[release your project]]

----

Due to a bug in Jets3t (the library that we use to upload S3 artifacts), the first time an artifact is deployed to our maven.springframework.org S3 buckets, you will see the following error.

Do not panic.  It is ugly, but benign.  Your artifacts should be in place.  Just proceed and [[verify artifacts after publication]] when the time comes.

The error:

    Uploading: org/springframework/mobile/spring-mobile-device/1.0.0.M1/spring-mobile-device-1.0.0.M1.jar to repository remote at s3://maven.springframework.org/milestone
    Error Response: GET '/milestone%2Forg%2Fspringframework%2Fmobile%2Fspring-mobile-device%2Fmaven-metadata.xml' -- ResponseCode: 404, ResponseStatus: Not Found, Request Headers: [Content-Type: , Date: Thu, 18 Nov 2010 21:49:54 GMT, Authorization: AWS 0SCA5K7NAW330XGHMT02:XbIIw+0o3FbeRsl7H56WgxPpkCw=, User-Agent: JetS3t/0.7.1 (Mac OS X/10.6.5; x86_64; en; JVM 1.6.0_22), Host: maven.springframework.org.s3.amazonaws.com], Response Headers: [x-amz-request-id: 6D57E03E89170217, x-amz-id-2: AUqRbON70RPGuk/BPsnwEUzWNOZGvEEMzglqD1pYFJVcdZR9huq97PN5v34XCt9n, Content-Type: application/xml, Transfer-Encoding: chunked, Date: Thu, 18 Nov 2010 21:49:58 GMT, Server: AmazonS3]
    Request Failed.
    org.jets3t.service.S3ServiceException: S3 Error Message. GET '/milestone%2Forg%2Fspringframework%2Fmobile%2Fspring-mobile-device%2Fmaven-metadata.xml' on Host 'maven.springframework.org.s3.amazonaws.com' @ 'Thu, 18 Nov 2010 21:49:58 GMT' -- ResponseCode: 404, ResponseStatus: Not Found, XML Error Message: <?xml version="1.0" encoding="UTF-8"?><Error><Code>NoSuchKey</Code><Message>The specified key does not exist.</Message><Key>milestone/org/springframework/mobile/spring-mobile-device/maven-metadata.xml</Key><RequestId>6D57E03E89170217</RequestId><HostId>AUqRbON70RPGuk/BPsnwEUzWNOZGvEEMzglqD1pYFJVcdZR9huq97PN5v34XCt9n</HostId></Error>
        at org.jets3t.service.impl.rest.httpclient.RestS3Service.performRequest(RestS3Service.java:441)
        at org.jets3t.service.impl.rest.httpclient.RestS3Service.performRestGet(RestS3Service.java:876)
        at org.jets3t.service.impl.rest.httpclient.RestS3Service.getObjectImpl(RestS3Service.java:1712)
        at org.jets3t.service.impl.rest.httpclient.RestS3Service.getObjectImpl(RestS3Service.java:1655)
        at org.jets3t.service.S3Service.getObject(S3Service.java:2215)
        at org.jets3t.service.S3Service.getObject(S3Service.java:1424)
        at org.springframework.aws.maven.SimpleStorageServiceWagon.getResource(SimpleStorageServiceWagon.java:93)
        at org.springframework.aws.maven.AbstractWagon.get(AbstractWagon.java:184)
        at org.apache.maven.artifact.manager.DefaultWagonManager.getRemoteFile(DefaultWagonManager.java:546)
        at org.apache.maven.artifact.manager.DefaultWagonManager.getArtifactMetadataFromDeploymentRepository(DefaultWagonManager.java:452)
        at org.apache.maven.artifact.repository.metadata.DefaultRepositoryMetadataManager.getArtifactMetadataFromDeploymentRepository(DefaultRepositoryMetadataManager.java:379)
        at org.apache.maven.artifact.repository.metadata.DefaultRepositoryMetadataManager.deploy(DefaultRepositoryMetadataManager.java:418)
        at org.apache.maven.artifact.deployer.DefaultArtifactDeployer.deploy(DefaultArtifactDeployer.java:113)
        at org.apache.maven.artifact.ant.DeployTask.doExecute(DeployTask.java:125)
        at org.gradle.api.internal.artifacts.publish.maven.deploy.CustomDeployTask.doExecute(CustomDeployTask.java:42)
        at org.apache.maven.artifact.ant.AbstractArtifactTask.execute(AbstractArtifactTask.java:718)
        at org.gradle.api.internal.artifacts.publish.maven.deploy.AbstractMavenResolver.execute(AbstractMavenResolver.java:189)
        at org.gradle.api.internal.artifacts.publish.maven.deploy.AbstractMavenResolver.commitPublishTransaction(AbstractMavenResolver.java:180)
        at org.apache.ivy.core.publish.PublishEngine.publish(PublishEngine.java:262)
        at org.gradle.api.internal.artifacts.ivyservice.DefaultIvyDependencyPublisher.publish(DefaultIvyDependencyPublisher.java:54)
        at org.gradle.api.internal.artifacts.ivyservice.DefaultIvyService.publish(DefaultIvyService.java:144)
        at org.gradle.api.internal.artifacts.ivyservice.ShortcircuitEmptyConfigsIvyService.publish(ShortcircuitEmptyConfigsIvyService.java:61)
        at org.gradle.api.internal.artifacts.ivyservice.ErrorHandlingIvyService.publish(ErrorHandlingIvyService.java:42)
        at org.gradle.api.internal.artifacts.configurations.DefaultConfiguration.publish(DefaultConfiguration.java:211)
        at org.gradle.api.tasks.Upload.upload(Upload.java:56)
        at sun.reflect.NativeMethodAccessorImpl.invoke0(Native Method)
        at sun.reflect.NativeMethodAccessorImpl.invoke(NativeMethodAccessorImpl.java:39)
        at sun.reflect.DelegatingMethodAccessorImpl.invoke(DelegatingMethodAccessorImpl.java:25)
        at java.lang.reflect.Method.invoke(Method.java:597)
        at org.codehaus.groovy.reflection.CachedMethod.invoke(CachedMethod.java:88)
        at groovy.lang.MetaMethod.doMethodInvoke(MetaMethod.java:233)
        at groovy.lang.MetaClassImpl.invokeMethod(MetaClassImpl.java:1058)
        at groovy.lang.MetaClassImpl.invokeMethod(MetaClassImpl.java:886)
        at org.gradle.api.internal.BeanDynamicObject.invokeMethod(BeanDynamicObject.java:158)
        at org.gradle.api.internal.CompositeDynamicObject.invokeMethod(CompositeDynamicObject.java:93)
        at org.gradle.api.tasks.Upload_Decorated.invokeMethod(Unknown Source)
        at groovy.lang.GroovyObject$invokeMethod.call(Unknown Source)
        at org.gradle.util.ReflectionUtil.invoke(ReflectionUtil.groovy:23)
        at org.gradle.api.internal.project.taskfactory.AnnotationProcessingTaskFactory$2.execute(AnnotationProcessingTaskFactory.java:131)
        at org.gradle.api.internal.project.taskfactory.AnnotationProcessingTaskFactory$2.execute(AnnotationProcessingTaskFactory.java:129)
        at org.gradle.api.internal.tasks.DefaultTaskExecuter.executeActions(DefaultTaskExecuter.java:58)
        at org.gradle.api.internal.tasks.DefaultTaskExecuter.execute(DefaultTaskExecuter.java:43)
        at org.gradle.api.internal.project.taskfactory.PostExecutiona:57)
        at org.gradle.api.internal.tasks.SkipTaskExecuter.exute(SkipTaskExecuter.java:35)
        at org.gradle.api.internal.tasostOnceTaskExecuter.execute(ExecuteAtMostOnceTaskExecuter.javradle.api.internal.AbstractTask.execute(AbstractTask.java:231)eResolvingBuildExecuter.java:113)
        at org.gradle.execution.DelExecuter.execute(DelegatingBuildExecuter.java:54)
        at org.gradlnitialization.DefaultGradleLauncher.doBuildStages(DefaultGradleultGradleLauncher.doBuild(DefaultGradleLauncher.java:107)
        at ofaultGradleLauncher.run(DefaultGradleLauncher.java:75)
        at org.BuildAction.execute(RunBuildAction.java:41)
        at org.gradle.launoke(Method.java:597)
        at org.gradle.launcher.ProcessBootstrap.r.gradle.launcher.ProcessBootstrap.run(ProcessBootstrap.java:28)main(GradleMain.java:24)
        at sun.reflect.NativeMethodAccessorIminvoke(NativeMethodAccessorImpl.java:39)
        at sun.reflect.Delegampl.invoke(DelegatingMethodAccessorImpl.java:25)
        at java.lang.od.invoke(Method.java:597)
        at org.gradle.wrapper.BootstrapMain

----

Go back to [[release your project]]