Hi @appzy


Thank you for this awesome library. till yesterday it was working fine. But now facing this issue. I unable to find the "issue" tab here. So I'm writing this to you. you could delete it after you read it.

Kindly please help me to resolve this issue.

It seems it is using permission library internally.please review this below screenshots. Is there any way to resolve this issue.

FAILURE: Build failed with an exception.

* What went wrong:
Could not determine the dependencies of task ':app:compileDebugJavaWithJavac'.
> Could not resolve all task dependencies for configuration ':app:debugCompileClasspath'.
   > Could not resolve com.yanzhenjie:permission:1.0.8+.
     Required by:
         project :app > com.github.appzy:DeviceInfo:v1.0.3
      > Failed to list versions for com.yanzhenjie:permission.
         > Unable to load Maven meta-data from https://dl.bintray.com/romancha/romancha-repo/com/yanzhenjie/permission/maven-metadata.xml.
            > Could not get resource 'https://dl.bintray.com/romancha/romancha-repo/com/yanzhenjie/permission/maven-metadata.xml'.
               > Could not GET 'https://dl.bintray.com/romancha/romancha-repo/com/yanzhenjie/permission/maven-metadata.xml'. Received status code 502 from server: Bad Gateway

* Try:
Run with --stacktrace option to get the stack trace. Run with --info or --debug option to get more log output. Run with --scan to get full insights.

* Get more help at https://help.gradle.org

BUILD FAILED in 1s
