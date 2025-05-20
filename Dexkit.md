# Dexkit
## 通过XpHelper使用Dexkit来查找被混淆的方法
以下任何使用到dexkit都会自动回收 回收策略是 10秒内未使用则自动释放 想要更改可以查看文档底部  

- 所有查找器都是过滤模式 也就是参数可空的 例如ClassFinder,字段和方法只需要包含其中就行,并不需要全写
- 所有查找器都包含searchPackages和修饰符等通用查询条件 使用boolean existCache()可以确认本次查找是否会命中缓存
查找被混淆的方法
### 推荐直接使用 `MethodFinder` 因为自带缓存和自动管理Dexkit的内存
```kotlin
        Method targetMethod = MethodFinder.build()
                .invokeMethods(getClass().getDeclaredMethods())//这个方法调用的方法
                .declaredClass(ClassUtils.findClass("a.b.c.a"))//这个方法在哪个类
                .callMethods(getClass().getDeclaredMethods())//这个方法被哪些方法调用
                .usedFeilds(field,field)
                .usingNumbers(1,2,3)//这个方法调用的数字
                .usedString("use String")//这个方法调用的字符串
                .searchPackages("a.b.c","c.c.a")//在指定包查找
                .methodName("getOrder")//这个方法名
                .excludePackages("c.g.t")//排除的包
                .firstOrNull();
```
### 查找混淆字段
```kotlin
       val f = FieldFinder.build()
            .readMethods(method)//读取了这个字段的方法
            .writeMethods(method)//写入了这个字段的方法
            .declaredClass("com.sowp.def".toClass())
            .firstOrNull()
```
### 查找混淆的类
```kotlin
//懒 还没写 会用上面就会用ClassFinder
```


### 如果你是kotlin开发 你可以使用更便捷的姿势调用查找
```kotlin
    private fun startFindMethod() {
        val startTime = System.currentTimeMillis()
        val method = DexFinder.findMethod {
            usedString = arrayOf("com/tencent/mm/ui/PlusSubMenuHelper\$MenuItemView", "compatCallBack")
            paramCount = 3
            isParamCount = true
        }
        val field = DexFinder.findField {
            declaredClass = method.firstOrNull().declaringClass
            readMethods = arrayOf(method)
        }
        val clazz = DexFinder.findClass {
            fields = arrayOf(field)
            methods = arrayOf(method)
        }
        val endTime = System.currentTimeMillis()
        """
            ${endTime - startTime}ms ->
            ClassHasCache:${clazz.existCache()}-${clazz.firstOrNull().name}
            MethodHasCache:${method.existCache()}-${method.firstOrNull()}
            FieldHasCache:${field.existCache()}-${field.firstOrNull()}
        """.trimMargin().showToast()
    }
```
---
### 其他姿势使用  

所有方法都可以允许被重复调用    
调用 `DexFinder.create(String apkPath)` 方法来进行初始化 注意 这种主动初始化不会自动回收Dexkit的内存(暂时) 适合apk大 提前准备DexKit反混淆的场景   
也可以调用 `DexFinder.getDexKitBridge()` 来获取会自动回收的 `DexKitBridge` 实例对象 然后按自己的方式使用DexKit  
主动释放内存调用 `DexFinder.close()` 即可  

---
如果不希望自动回收内存 而是总是自己主动回收 可以把回收时间设置长一点
调用 `DexFinder.setAutoCloseTime(long time)` 即可 单位是毫秒 超过此时间未使用会进行回收  

如果宿主版本变更 需要调用 `DexFinder.clearCache()` 来清空Dexkit查找过的方法缓存
* 在最新的xphelper无需自己调用,检测到版本变更会自动清缓存触发重新查找


