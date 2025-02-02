## 配置存储
可以在初始化XpHelper时 设置一些参数
```kotlin
        val dataDir = PathTool.getModuleDataPath() + "/data"
        XpHelper.setConfigPath(dataDir)//设置存储路径
        XpHelper.setConfigPassword("TimToolConfigEncryptKey")//设置加密密码
```

接着使用 `new ConfigUtils()` 即可
`ConfigUtils` 有三个构造方法  
`ConfigUtils(id,password)` 参数一为数据库名 参数二为密码 优先级比全局的密码高   
`ConfigUtils(id)  `  
`ConfigUtils()  `  