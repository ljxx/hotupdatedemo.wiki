Welcome to the hotupdatedemo wiki!
一、Tinker热修复基本配置流程，已验证通过；


（1）、在build.gradle中引入类库；
    //可选，用于生成application类
    provided('com.tencent.tinker:tinker-android-anno:1.7.7')
    //tinker的核心库
    compile('com.tencent.tinker:tinker-android-lib:1.7.7')


（2）、创建SimpleTinkerInApplicationLike类并继承ApplicationLike；
   @DefaultLifeCycle(
        application = ".SimpleTinkerInApplication",
        flags = ShareConstants.TINKER_ENABLE_ALL,
        loadVerifyFlag = false
   )


（3）、配置Androidmaifest.xml文件


  <application
        android:name=".SimpleTinkerInApplication">
    <meta-data
            android:name="TINKER_ID"
            android:value="tinker_id_6235657" />
  </application>
（4）、MainActivity中，执行
  TinkerInstaller.onReceiveUpgradePatch(getApplicationContext(),
                Environment.getExternalStorageDirectory().getAbsolutePath() + "/patch_signed_update.apk");

二、生成补丁文件：
 备注待完善


三、测试：
 备注待完善

参考：
   1、http://mp.weixin.qq.com/s/WHYA4aTWIHcd8CQ95StwDg
   2、http://blog.csdn.net/chenrenxiang/article/details/54962624
   3、http://blog.csdn.net/u011200604/article/details/60588543


  
有待验证的问题： 
  1、签名之后，生成补丁文件，然后打360加固包，是否可以；
     验证了一下，360加固后，打的补丁文件，布局文件中button的值改变了，但是MainActivity中的TextView的值没有改变；
  2、详细的思路和原理分析；