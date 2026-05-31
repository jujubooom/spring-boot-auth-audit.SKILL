# 第 4 层审计：Controller 方法体鉴权

## 原理

Controller 方法体内部的鉴权是最直接的鉴权方式——在执行业务逻辑之前，手写 if/else 判断当前用户是否有权操作目标数据。

**与前几层的关键区别**：前几层管"能不能进这个页面/调这个方法"，本层管"能不能操作这条数据"。即使用户通过了 Interceptor 进入了 `/useredit` 页面，方法体内的代码仍然可以阻止他修改别人的数据。

## 寻找方法

```bash
# 搜从 session 获取当前用户的代码
grep -rn "session.getAttribute\(\"userId\"\)\|session.getAttribute\(\"user\"\)\|SecurityContextHolder.getContext" --include="*.java"

# 搜角色判断代码
grep -rn "getRole\(\)\|getRoleId\(\)\|\.equals\(\"admin\"\)\|hasRole\|ADMIN" --include="*.java"

# 搜所有 Controller 方法
grep -rn "@RequestMapping\|@GetMapping\|@PostMapping\|@PutMapping\|@DeleteMapping" --include="*.java"
```

如果项目有 `/actuator/mappings` 可访问，优先使用 Actuator 数据获取完整路由清单。

## 审计方法

### 1. 构建 Controller 清单
对每条路由，记录：
| 路由 | HTTP方法 | Controller类 | 方法名 | 参数列表 |

### 2. 逐个方法检查

**核心四问**：

| # | 问题 | 查法 |
|---|------|------|
| 1 | 是否从 session/SecurityContext 取了当前用户？ | 看方法体第一段有没有 `session.getAttribute` 或 `SecurityContextHolder` |
| 2 | 取了之后有没有用？ | 取了但只用于日志 = 没做鉴权 |
| 3 | 操作的目标 ID 从哪来？ | 如果是 `@RequestParam("userid")` 来自前端 → 可操作他人数据 |
| 4 | GET 和 POST 是否都做了校验？ | 同一个 URL 的 GET（展示表单）和 POST（提交数据）要分别检查 |

### 3. 标记无鉴权的方法

满足以下**任一**条件的标记为漏洞：

- 方法体内没有从 session 获取当前用户
- 获取了但没做权限判断
- 操作的资源 ID 来自前端参数，且没有验证该资源是否属于当前用户
- 只有 GET 做了校验，POST 没做

### 4. 区分"系统管理接口"和"用户个人接口"

- 系统管理接口（如 `/usermanage`、`/deptmanage`）：必须有角色判断（只有管理员能访问）。如果前面各层都无鉴权，本层必须有。
- 用户个人接口（如 `/userpanel`、`/myplan`）：必须有数据归属判断（只能操作自己的数据）。本层必须校验 `当前userId == 资源ownerId`。

## 输出格式

```
## 第 4 层：Controller 方法体鉴权
- 总路由数：N 条
- 有方法体鉴权的路由：X 条（占比 Y%）
- 无方法体鉴权的路由：Z 条
- 危险方法清单（系统管理接口 + 无鉴权）：[列表]
- 发现的漏洞：[列表]
- 结论：[一句话]
```
