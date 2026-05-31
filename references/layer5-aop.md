# 第 5 层审计：AOP / 方法注解鉴权

## 原理

AOP 鉴权通过代理模式在 Controller 方法执行前插入鉴权逻辑。其物理本质是 Spring AOP 代理（JDK 动态代理或 CGLIB），**包裹在 Controller 方法外面**。

两种形式：
1. **Spring Security 内置**：`@PreAuthorize`、`@PostAuthorize`、`@Secured`、`@RolesAllowed`
2. **自定义切面**：`@Aspect` + `@Around("@annotation(...)")`

**关键风险**：AOP 鉴权代码不在 Controller 文件里，审计时容易漏掉。同时，未标注解的方法默认直接放行。

## 寻找方法

```bash
# Spring Security 方法级注解
grep -rn "@PreAuthorize\|@PostAuthorize\|@Secured\|@RolesAllowed" --include="*.java"

# 是否开启了方法级安全
grep -rn "@EnableGlobalMethodSecurity\|@EnableMethodSecurity\|prePostEnabled" --include="*.java"

# 自定义鉴权注解定义
grep -rn "@interface.*Permi\|@interface.*Role\|@interface.*Auth" --include="*.java"

# 自定义鉴权注解使用
grep -rn "@RequireRole\|@RequirePermission\|@CheckAuth\|@RightCheck\|@AuthCheck" --include="*.java"

# 自定义 AOP 切面
grep -rn "@Aspect" --include="*.java"
grep -rn "@Around.*@annotation\|@Before.*@annotation" --include="*.java"

# 确认 AOP 是否启用
grep -rn "@EnableAspectJAutoProxy" --include="*.java"
```

如果以上全空 → 本层无 AOP 鉴权。

## 审计方法

### 1. 统计注解使用情况

列出所有使用了鉴权注解的 Controller 方法：
| Controller | 方法 | 注解 | 表达式/权限值 |

### 2. 审计切点表达式覆盖范围

```java
// 自定义切面的切点表达式
@Around("@annotation(cn.gson.oasys.common.RequireAdmin)")
// 覆盖了标 @RequireAdmin 的方法 → 但哪些方法标了？哪些没标？

@Around("execution(* cn.gson.oasys.controller.admin..*(..))")
// 覆盖了 admin 包下所有方法 → 其他包的方法呢？
```

### 3. 审计切面逻辑

读 `@Around` 方法的完整源码，同第 3 层一样画决策树：
- `joinPoint.proceed()` = 放行（执行原方法）
- `throw exception` / `return error` = 拒绝
- 检查异常被吞后是否有 continue 到 proceed 的情况

### 4. 标注未覆盖的方法

将路由清单（来自 Actuator 或搜索结果）与有注解的方法做差集：
- 哪些管理 URL 对应的 Controller 方法没有任何鉴权注解？
- 这些方法是否依赖前面几层做鉴权？

## 输出格式

```
## 第 5 层：AOP / 方法注解鉴权
- 鉴权注解种类：N 种
- 有注解的方法数：X 条（占比 Y%）
- 鉴权切面数：Z 个
- 未覆盖的管理接口：[列表]
- 发现的漏洞：[列表]
- 结论：[一句话]
```
