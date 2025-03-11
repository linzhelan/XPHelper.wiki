## 反射工具 

### 类查找工具 `ClassUtils` 
支持复杂Java对象和long,boolean...这些Java基础类型以及V,Z,B,I...这种Smali基础类型和Smali语法的复杂类型 也支持`[`开头的数组类型查询
```
//查找一个类 
ClassUtils.findClass("kotlin.jvm.functions.Function0"))
//是否是常用类 可以在大性能消耗场景排除一些无关紧要的安卓自带类
ClassUtils.isCommonlyUsedClass(String className)
``` 
---
### 方法工具 `MethodUtils`
```java
查找方法
```java
        Method activityCreateMethod = MethodUtils.create(Activity.class)//指定从什么类查找 可以入参String Class Object
                .returnType(void.class)//返回类型
                .params(Bundle.class)//参数列表
                .methodName("onCreate")//方法名
                .first();
        //展示注入成功的提示
        XposedBridge.hookMethod(activityCreateMethod, new XC_MethodHook() {
            @Override
            protected void afterHookedMethod(MethodHookParam param) throws Throwable {
                PopTip.show("注入成功 ->" + InjectHook.loadPackageParam.appInfo.name);
            }
        });
```
调用首个查找到的方法(静态调用)
```
        Object application = MethodUtils.create(ClassUtils.findClass("com.tencent.common.app.BaseApplicationImpl"))
                .methodName("getApplication")
                .returnType(ClassUtils.findClass("com.tencent.common.app.BaseApplicationImpl"))
                .callFirstStatic();//调用静态无参数方法
       //调用普通对象方法
        return MethodUtils.create(application)
                .methodName("getRuntime")
                .returnType(ClassUtils.findClass("mqq.app.AppRuntime"))
                .callFirst(application);//调用实例方法 如果有参数跟在对象后面就行
```
---  
### 字段工具 `FieldUtils`
获取字段值 kotlin编写
```kotlin
            val targetObj = param.thisObject
            val icon = FieldUtils.create(targetObj)//在这个类查找字段
                .fieldName("g")//字段昵称
                .fieldType(ImageButton::class.java)//字段类型
                .firstValue<ImageButton>(targetObj)//运行时对象
```
设置字段值 如果懒的话其实是不写这么多查找条件的 会自动匹配 只要条件在类中是唯一的就行
```kotlin
                    FieldUtils.create(newlayoutParams)
                        .fieldName("topToTop")
                        .setFirst(newlayoutParams, contentViewId)
```
### 构造方法工具 `ConstructorUtils`

查找构造方法 kotlin
```kotlin
        val aioContextImpl: Class<*> =
            ClassUtils.findClass("com.tencent.aio.runtime.AIOContextImpl")
        val method = ConstructorUtils.create(aioContextImpl)
            .paramTypes(
                ClassUtils.findClass("com.tencent.aio.main.fragment.ChatFragment"),
                    ClassUtils.findClass("com.tencent.aio.data.AIOParam"),
                    ClassUtils.findClass("androidx.lifecycle.LifecycleOwner"),
                    ClassUtils.findClass("kotlin.jvm.functions.Function0")

            ).first()
```
---   
### 反射工具附带的静态方法
| 工具类          | 方法名                     | 参数列表                                                                 | 返回类型 | 说明                                       |
|-----------------|---------------------------|--------------------------------------------------------------------------|----------|--------------------------------------------|
| **ConstructorUtils** | newInstance             | Class<?> fromClass, Class<?>[] paramTypes, Object... args               | Object   | 根据参数类型创建新实例                    |
| **ConstructorUtils** | newInstance             | Class<?> fromClass, Object... args                                     | Object   | 根据传入参数自动匹配类型创建新实例        |

---

| 工具类          | 方法名                     | 参数列表                                                                 | 返回类型 | 说明                                       |
|-----------------|---------------------------|--------------------------------------------------------------------------|----------|--------------------------------------------|
| **FieldUtils**  | getFieldByDescriptor      | String desc                                                             | Field    | 通过Smali字段签名获取字段                 |
| **FieldUtils**  | getFieldByDescriptor      | String desc, ClassLoader classLoader                                     | Field    | 带ClassLoader的字段签名获取               |
| **FieldUtils**  | getDescriptor             | Field field                                                              | String   | 获取字段的Smali签名                       |
| **FieldUtils**  | getField                  | Object targetObj, String fieldName, Class<?> fieldType                  | T        | 获取指定对象的字段值（需指定类型）        |
| **FieldUtils**  | setField                  | Object target, String fieldName, Object value                            | void     | 设置字段值（最后一个参数为新值）          |
| **FieldUtils**  | getFirstType              | Object runtimeObj, Class<?> fieldType                                    | T        | 获取对象中首个匹配类型的字段值            |
| **FieldUtils**  | setFirstType              | Object target, Object value                                              | void     | 设置首个匹配类型的字段值                  |

---

| 工具类          | 方法名                     | 参数列表                                                                 | 返回类型 | 说明                                       |
|-----------------|---------------------------|--------------------------------------------------------------------------|----------|--------------------------------------------|
| **MethodUtils** | getMethodByDescriptor     | String desc                                                             | Method   | 通过Smali方法签名获取方法                 |
| **MethodUtils** | getMethodByDescriptor     | String desc, ClassLoader classLoader                                     | Method   | 带ClassLoader的方法签名获取               |
| **MethodUtils** | getDescriptor             | Method method                                                           | String   | 获取方法的Smali签名                       |

