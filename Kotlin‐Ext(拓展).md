# MemberExt.kt 反射扩展函数文档 
p:这个文档是让阿里的通义灵码qwq-plus大模型生成的 感觉很不错

---

## **Method扩展**
| 函数名               | 参数/返回类型          | 说明                     | 示例/用法                     |
|----------------------|-----------------------|--------------------------|------------------------------|
| `toMethodFinder()`   | `MethodFinder`        | 将Method转为MethodFinder实例可用来在FieldFinder查找调用了此字段的方法 | `method.toMethodFinder()`    |
| `val descriptor`     | `String`              | 获取方法的Smali描述符     | `val desc = method.descriptor` |

---

## **Field扩展**
| 函数名               | 参数/返回类型          | 说明                     | 示例/用法                     |
|----------------------|-----------------------|--------------------------|------------------------------|
| `toFieldFinder()`    | `FieldFinder`         | 将Field转为FieldFinder实例,可用来在MethodFinder查找方法调用的字段 | `field.toFieldFinder()`      |
| `val descriptor`     | `String`              | 获取字段的Smali描述符     | `val desc = field.descriptor` |

---

## **Constructor扩展**
| 函数名               | 参数/返回类型          | 说明                     | 示例/用法                     |
|----------------------|-----------------------|--------------------------|------------------------------|
| `val descriptor`     | `String`              | 获取构造函数的Smali描述符 | `val desc = constructor.descriptor` |

---

## **字符串扩展**
### 类/方法/字段获取
| 函数名               | 参数/返回类型          | 说明                     | 示例/用法                     |
|----------------------|-----------------------|--------------------------|------------------------------|
| `toClass()`          | `Class<*>`            | 通过描述符获取类         | `val cls = "Lcom/example/MyClass;".toClass()` |
| `toMethod()`         | `Method`              | 通过方法描述符获取方法   | `val method = "Lcom/example/MyClass;.myMethod:()V".toMethod()` |
| `toMethod(clsLoader)`| `Method`              | 带ClassLoader的方法获取  | `val method = "...".toMethod(loader)` |
| `toConstructor()`    | `Constructor<*>`       | 通过描述符获取构造函数   | `val ctor = "...".toConstructor()` |
| `toField()`          | `Field`               | 通过字段描述符获取字段   | `val field = "...".toField()` |

---

## **对象操作扩展**
### 方法调用
| 函数名               | 参数/返回类型          | 说明                     | 示例/用法                     |
|----------------------|-----------------------|--------------------------|------------------------------|
| `callMethod`         | `<T> T`               | 调用对象实例方法         | `obj.callMethod("myMethod", arg1, arg2)` |

### 字段操作
| 函数名               | 参数/返回类型          | 说明                     | 示例/用法                     |
|----------------------|-----------------------|--------------------------|------------------------------|
| `getFieldValue`      | `<T> T`               | 获取字段值（支持名称/类型匹配） | `val value = obj.getFieldValue(name = "myField")` |
| `setFieldValue`      | `Unit`                | 设置字段值（支持名称/类型匹配） | `obj.setFieldValue(name = "myField", value = 123)` |

---

## **类操作扩展**
### 静态方法调用
| 函数名               | 参数/返回类型          | 说明                     | 示例/用法                     |
|----------------------|-----------------------|--------------------------|------------------------------|
| `callStaticMethod`   | `<T> T`               | 调用类的静态方法         | `MyClass::class.callStaticMethod("myStaticMethod", arg)` |

### 静态字段操作
| 函数名               | 参数/返回类型          | 说明                     | 示例/用法                     |
|----------------------|-----------------------|--------------------------|------------------------------|
| `getStaticFieldValue`| `<T> T`               | 获取静态字段值           | `val value = MyClass::class.getStaticFieldValue(type = Int::class.java)` |
| `setStaticFieldValue`| `Unit`                | 设置静态字段值           | `MyClass::class.setStaticFieldValue(name = "myStaticField", value = "test")` |

---

## **关键特性说明**
1. **描述符支持**  
   - 所有`toXxx`方法均支持Smali语法格式的描述符（如`Lcom/example/MyClass;.myMethod:(I)V`）

2. **类型推导**  
   - `callMethod`等方法自动根据参数类型推导参数类型数组

3. **访问控制**  
   - 构造函数和方法调用会自动设置`accessible = true`

4. **多条件匹配**  
   - 字段/方法获取支持通过名称、类型、描述符等组合条件匹配

---

