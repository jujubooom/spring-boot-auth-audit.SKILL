# 第 1 层审计：Servlet Filter

## 原理

Filter 是 Servlet 容器层（Tomcat）的组件。请求进入 Tomcat 后，在所有 Spring 组件之前执行。Filter 链按 `order` 值从小到大串行执行，每个 Filter 的 `doFilter()` 决定放行（调 `chain.doFilter()`）还是拦截（不调 `chain.doFilter()`，直接写 response）。

**与第 2 层的边界**：如果 Filter 类被 Spring Security 的 `http.addFilterBefore/After()` 引用，则归第 2 层审计。否则归第 1 层。

## 寻找方法

### 四类注册方式，分别搜索：

```bash
# 方式 1: @WebFilter 注解
grep -rn "@WebFilter" --include="*.java"

# 方式 2: FilterRegistrationBean 手动注册
grep -rn "FilterRegistrationBean" --include="*.java"

# 方式 3: @Component + implements Filter（含 OncePerRequestFilter, GenericFilterBean）
grep -rn "implements Filter\|extends.*Filter" --include="*.java"

# 方式 4: web.xml（遗留项目）
find . -name "web.xml"
```

### 排除 Spring Security 链内的 Filter

对每个搜到的 Filter 类，额外执行：
```bash
grep -rn "Filter类名" $(grep -rl "SecurityFilterChain\|HttpSecurity" --include="*.java")
```
如果搜到 → 归第 2 层，不在本层审计。

### 确认启动时的实际 Filter 链

```bash
# 从启动日志看
grep "Mapping filter:" app.log

# 或用 --debug 启动
mvn spring-boot:run --debug 2>&1 | grep "Mapping filter"
```

## 审计方法

### 1. 画出 Filter 链顺序
按 `Mapping filter` 日志中的顺序列出，标注每个 Filter 的类型（内置/自定义）和 order。

### 2. 识别鉴权 Filter
逐个看自定义 Filter 的 `doFilter` 方法。如果没有自定义 Filter，该层结论为"零鉴权"。

### 3. 审计 doFilter 逻辑

**核心判据**：找到所有 `chain.doFilter()` 调用点，往前推——什么条件下走到了这里？其中有没有不该放行的条件？

三种危险模式：
```java
// 危险 1：条件不满足时放行
if (token == null) {
    chain.doFilter(request, response);  // ← 没 token 也放行
    return;
}

// 危险 2：异常被吞后放行
try { validate(token); }
catch (Exception e) {
    chain.doFilter(request, response);  // ← 校验失败也放行
    return;
}

// 危险 3：默认行为是放行
if (isPublicPath(path)) { chain.doFilter(...); return; }  // 公开路径放行
// ... 没有 else，也没有 return false → 后续代码如果没拦住就放行了
```

### 4. 审计 shouldNotFilter（仅 OncePerRequestFilter）
检查排除的路径是否过于宽松：
```java
@Override
protected boolean shouldNotFilter(HttpServletRequest request) {
    return request.getServletPath().startsWith("/api");  // ← /api/admin 也被排除了
}
```

### 5. 审计路径覆盖
- Filter 的 `urlPatterns` / `addUrlPatterns` 是否覆盖了所有需要保护的路径？
- 是否只配了 `REQUEST` dispatcher，漏了 `FORWARD`（转发绕过风险）？
- 路径模式是否有遗漏（如配了 `/admin/*` 但 `/admin` 不带 trailing slash 未被覆盖）？

## 输出格式

```
## 第 1 层：Servlet Filter
- Filter 总数：N 个（自定义 X 个，内置 Y 个）
- 鉴权 Filter：X 个
- 链顺序：[Filter1 → Filter2 → ...]
- 发现的漏洞：[列表]
- 结论：[一句话]
```
