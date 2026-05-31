# 第 2 层审计：Spring Security Filter 链

## 原理

Spring Security 通过一个 `DelegatingFilterProxy` 注册到 Servlet Filter 链中，它内部维护了一条完全独立的虚拟 Filter 链（由 `SecurityFilterChain` Bean 定义）。Tomcat 只感知到 `DelegatingFilterProxy` 一个 Filter，但内部有 10+ 个 Security Filter。

**执行顺序**：如果定义了多个 `SecurityFilterChain` Bean，按 `@Order` 从小到大匹配。第一个 `requestMatchers` 匹配到的链处理请求，后续链不再参与。没有链匹配的请求默认不放行（取决于 `SecurityProperties` 配置）。

## 寻找方法

```bash
# 找 Security 配置类
grep -rn "SecurityFilterChain\|@EnableWebSecurity\|WebSecurityConfigurerAdapter" --include="*.java"

# 找方法级注解开关
grep -rn "@EnableGlobalMethodSecurity\|@EnableMethodSecurity" --include="*.java"

# 确认运行时链
mvn spring-boot:run --debug 2>&1 | grep "Security filter chain"
```

如果以上全空 → 项目未引入 Spring Security，本层跳过。

## 审计方法

### 1. 统计 SecurityFilterChain 数量
有几个 `@Bean SecurityFilterChain`？各自的 `@Order` 值是多少？按 order 排序。

### 2. 审计每条链的 authorizeRequests

核心原则：**规则按声明顺序匹配，匹配到第一条就停。** 逐条读 `.antMatchers()` 规则：

```java
http.authorizeRequests()
    .antMatchers("/admin/**").hasRole("ADMIN")       // 第1条
    .antMatchers("/admin/monitor").permitAll()        // 第2条 ← 永不生效！
    .antMatchers("/user/**").authenticated()           // 第3条
    .anyRequest().permitAll();                         // 第4条
```

**检查**：
- 前面的规则是否"吃掉"了后面的规则？（如上例 `/admin/monitor` 被 `/admin/**` 先匹配）
- `.anyRequest().permitAll()` 是否在最后？放在前面会让所有规则失效
- `.hasRole("ADMIN")` vs `.hasAuthority("ADMIN")` — `hasRole` 自动加前缀 `ROLE_`
- 有没有 `.denyAll()` 或遗漏的路径

### 3. 审计链内自定义 Filter

搜索 `http.addFilter*`：
```java
http.addFilterBefore(new CustomFilter(), UsernamePasswordAuthenticationFilter.class);
http.addFilterAfter(new LogFilter(), CsrfFilter.class);
```

对每个自定义 Filter：
- 读 doFilter 源码（同第 1 层审计方法）
- 插入位置是否正确？鉴权 Filter 插在 `AnonymousAuthenticationFilter` 后面 = 未登录请求已作为匿名用户执行

### 4. 审计关键 Filter 的配置

```java
http.csrf().disable();                    // CSRF 被关了？有替代防护吗？
http.sessionManagement()
    .sessionCreationPolicy(STATELESS);     // JWT 无状态？确认每个请求都被鉴权
http.exceptionHandling()
    .accessDeniedPage("/403");             // 拒绝后返回什么？泄露信息吗？
```

### 5. 审计方法级注解（过渡到第 5 层）

如果开启了 `@EnableGlobalMethodSecurity(prePostEnabled = true)`：
- 搜 `@PreAuthorize`、`@PostAuthorize`、`@Secured`
- 标记哪些 Controller 方法标了注解，哪些没标（未标的 = 仅靠 URL 级权限）

## 输出格式

```
## 第 2 层：Spring Security Filter 链
- SecurityFilterChain 数量：N 条
- 链顺序：[链1(Order=1) → 链2(Order=2) → ...]
- 每条链的规则覆盖范围
- 链内自定义 Filter 列表
- 发现的漏洞：[列表]
- 结论：[一句话]
```
