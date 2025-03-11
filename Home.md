 ## 开始使用 可在右侧查看文档目录
 - [Field Method Constructor工具](https://github.com/suzhelan/XPHelper/wiki/Reflect-Utils) 
 - [Activity代理与注入Res](https://github.com/suzhelan/XPHelper/wiki/ActivityProxy-And-Res-Inject)
 - [Dexkit查找混淆方法](https://github.com/suzhelan/XPHelper/wiki/Dexkit)
 - [配置存储](https://github.com/suzhelan/XPHelper/wiki/Config)
 - [Kotlin拓展](https://github.com/suzhelan/XPHelper/wiki/Kotlin%E2%80%90Ext(%E6%8B%93%E5%B1%95))
### 引入依赖
项目的根目录 `setting.gralde` 添加
```gradle
   maven { url = uri("https://jitpack.io") }
```
完整setting.gradle
```gradle
pluginManagement {
    repositories {
        google()
        mavenCentral()
        gradlePluginPortal()
    }
}
dependencyResolutionManagement {
    repositoriesMode.set(RepositoriesMode.FAIL_ON_PROJECT_REPOS)
    repositories {
        google()
        mavenCentral()
        mavenLocal()
        maven { url = uri("https://maven.aliyun.com/repository/public/") }
        maven { url = uri("https://maven.aliyun.com/repository/google/") }
        maven { url = uri("https://maven.aliyun.com/repository/gradle-plugin/") }
        maven { url = uri("https://jitpack.io") }
        maven { url = uri("https://api.xposed.info/") }
    }
}
rootProject.name = "XPosedModule"
include ':app'
```

app模块
```gradle
    implementation 'com.github.suzhelan:XpHelper:v1.4'
```
---
### 开始进行初始化 
调用 `XpHelper.initZygote(startupParam)` 和 `XpHelper.initContext(context)`
```java
public class InjectHook implements IXposedHookLoadPackage, IXposedHookZygoteInit {

    public static final String TAG = "XpHelper";
    public static XC_LoadPackage.LoadPackageParam loadPackageParam;
    private final HookSteps hookSteps = new HookSteps();

    @Override
    public void handleLoadPackage(XC_LoadPackage.LoadPackageParam loadParam) throws Throwable {
        if (loadParam.isFirstApplication) {
            loadPackageParam = loadParam;
            Method applicationCreateMethod = hookSteps.getApplicationCreateMethod(loadParam);

            XposedBridge.hookMethod(applicationCreateMethod, new XC_MethodHook() {
                @Override
                protected void afterHookedMethod(MethodHookParam param) throws Throwable {
                    ContextWrapper context = (ContextWrapper) param.thisObject;
                    entryHook(context.getBaseContext());
                }
            });
        }
    }

    @Override
    public void initZygote(StartupParam startupParam) throws Throwable {
        //初始化xphelper
        XpHelper.initZygote(startupParam);
    }

    private void entryHook(Context context) {
        //初始化context
        XpHelper.initContext(context);
        //进入自己的Hook逻辑
        hookSteps.initHook(context);
    }
}
```

获取 ApplicationCreate方法来作为初始化Hook的方法并获取Context 通常能对抗大部分APP加固
```java
public Method getApplicationCreateMethod(XC_LoadPackage.LoadPackageParam loadPackageParam) {
        try {
            String applicationName = loadPackageParam.appInfo.name;
            Class<?> clz = loadPackageParam.classLoader.loadClass(applicationName);
            try {
                return clz.getDeclaredMethod("attachBaseContext", Context.class);
            } catch (Throwable i) {
                try {
                    return clz.getDeclaredMethod("onCreate");
                } catch (Throwable e) {
                    try {
                        return clz.getSuperclass().getDeclaredMethod("attachBaseContext", Context.class);
                    } catch (Throwable m) {
                        return clz.getSuperclass().getDeclaredMethod("onCreate");
                    }
                }
            }
        } catch (Exception e) {
            try {
                return ContextWrapper.class.getDeclaredMethod("attachBaseContext", Context.class);
            } catch (NoSuchMethodException ex) {
                return null;
            }
        }
    }
```