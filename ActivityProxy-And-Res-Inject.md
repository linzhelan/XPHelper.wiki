## 启动未注册在manifest清单的Activity
在初始化之后 你可以将自己的的 `Activity` 继承 `top.sacz.xphelper.activity.BaseActivity`,如果是Compose请继承 `BaseComposeActivity`
这样便可以在宿主正常启动Activity
```java
import android.os.Bundle;

import androidx.annotation.Nullable;

import top.sacz.hook.R;
import top.sacz.xphelper.activity.BaseActivity;

public class ModuleActivity extends BaseActivity {
    @Override
    protected void onCreate(@Nullable Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_module);
    }
}
```

如果想使用Compose Activity
```
class ModuleActivity : BaseComposeActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContent {
            QStoryTheme {
                Scaffold { contentPadding ->
                    Column(modifier = Modifier.padding(contentPadding)) {
                        Text("Hello World!")
                    }
                }
            }
        }
    }
}
```
启动方式按照正常方式启动即可 如果想假装指定的activity启动 可以在 Intent传入 proxy_target_activity 如果不传则默认使用宿主清单的第一个activity
```java
intent.putExtra("proxy_target_activity","cooperation.qlink.QlinkStandardDialogActivity")
---
```
## 向宿主注入res资源
```java
                Activity activity = (Activity) param.thisObject;
                XpHelper.injectResourcesToContext(activity);
```
---
## 其他方法 获取正在运行的Activity 运行任务在UI线程
```kotlin
ActivityTools.getTopActivity()//获取正在运行的Activity 如果在后台或者app未完全启动则返回null
ActivityTools.runOnUiThread(Runnable task)//将任务运行在UI线程
```
