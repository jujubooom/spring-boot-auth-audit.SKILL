# 第 3 层审计：HandlerInterceptor

## 原理

Interceptor 运行在 DispatcherServlet 内部，在 Controller 方法执行前后插入三个钩子：
- `preHandle()` → Controller 执行前（鉴权在这里）
- `postHandle()` → Controller 执行后，视图渲染前
- `afterCompletion()` → 视图渲染后（日志在这里）

**Interceptor 不是 Filter，也不是 Controller。** 它由 Spring MVC 管理，通过 `WebMvcConfigurer.addInterceptors()` 注册。一个 Interceptor 可以拦截多条路由，一条路由也可以被多个 Interceptor 串行拦截。

## 寻找方法

```bash
# 找注册配置
grep -rn "addInterceptors\|InterceptorRegistry" --include="*.java"

# 找实现类
grep -rn "implements HandlerInterceptor\|extends HandlerInterceptorAdapter" --include="*.java"
```

如果以上全空 → 本层无 Interceptor。

## 审计方法

### 1. 列出所有 Interceptor

| Interceptor 名称 | 路径模式 (addPathPatterns) | 排除路径 (excludePathPatterns) |

### 2. 审计每个 Interceptor 的 preHandle

**核心判据**：画决策树，标记每个 `return true`（放行）和 `return false`（拒绝）的条件分支。

默认行为判定：
```
遍历所有代码分支 →
  收集所有 return true 的条件
  收集所有 return false / sendError 的条件
  检查是否有分支无 return 语句（隐式放行）→ 如果是，标记为漏洞
```

**三种典型漏洞**：

```java
// 漏洞 1：逻辑反了（默认放行）
for (Menu menu : userMenus) {
    if (!menu.getUrl().equals(currentUrl)) {
        return true;   // ← 第一个不匹配就放行
    }
}

// 漏洞 2：空列表直接放行
if (userMenus.isEmpty()) {
    // 没有 return false → 走到最后的 super.preHandle() → return true
}

// 漏洞 3：异常吞掉后放行
try {
    checkPermission(user);
} catch (Exception e) {
    // 吞掉异常 → 继续执行 → return true
}
```

### 3. 审计 excludePathPatterns
排除路径是否包含了不该排除的管理接口？路径通配符是否过于宽松？

### 4. 审计 postHandle / afterCompletion
- postHandle：是否有修改 ModelAndView 导致敏感数据泄露？
- afterCompletion：日志记录是否正确使用了当前用户？有没有写死 userId 的情况？

## 输出格式

```
## 第 3 层：HandlerInterceptor
- Interceptor 总数：N 个
- 各 Interceptor 的路径覆盖：[表格]
- preHandle 决策树：[关键分支的文字描述]
- 发现的漏洞：[列表]
- 结论：[一句话]
```
