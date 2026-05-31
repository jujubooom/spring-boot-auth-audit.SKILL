# 角色层级图构建方法

## 目的

鉴权审计的"第零层"——理解系统的权限设计意图。没有这一步，LLM 只能判断"有没有做鉴权"，无法判断"谁该有权做什么、谁实际越权了"。

## 数据来源（优先级从高到低）

### 来源 1：数据库直查（最准确）

```sql
-- 角色列表
SELECT role_id, role_name FROM aoa_role_;

-- 菜单列表（含 URL）
SELECT menu_id, menu_name, menu_url, parent_id FROM aoa_sys_menu;

-- 角色-菜单权限映射
SELECT rp.pk_id, r.role_name, m.menu_name, m.menu_url, rp.is_show
FROM aoa_role_power_list rp
JOIN aoa_role_ r ON rp.role_id = r.role_id
JOIN aoa_sys_menu m ON rp.menu_id = m.menu_id
ORDER BY r.role_id, m.menu_id;
```

如果数据库可连接（从 `application.properties` 读取连接信息），优先直查。

### 来源 2：SQL dump 文件（次选）

```bash
# 找 SQL 文件
find . -name "*.sql" -type f

# 提取角色
grep "INSERT INTO.*role[^_]" *.sql

# 提取菜单及其 URL
grep "INSERT INTO.*menu" *.sql

# 提取角色-菜单映射
grep "INSERT INTO.*role_power\|INSERT INTO.*role_menu" *.sql
```

### 来源 3：实体类 + 枚举（兜底）

如果没有 SQL dump、数据库也连不上，从 Java 实体类和枚举中提取角色定义。

## 构建步骤

### 步骤 1：提取角色列表

从数据中提取所有角色：
```
角色ID | 角色名称 | 隐含层级
1      | 超级管理员 | 系统级
2      | CEO        | 最高管理层
3      | 总经理     | 高级管理层
...
```

### 步骤 2：提取菜单 → URL 映射

从菜单表提取，**排除以下菜单**：
- URL 为 "#" 或 "##" 的（纯目录/导航节点，不对应实际功能）
- URL 为空的
- `is_show = 0` 的

只保留有实际 URL 的功能菜单：
```
菜单ID | 菜单名称 | URL | 上级菜单ID
17     | 部门管理 | /deptmanage | 2
19     | 用户管理 | /usermanage | 2
21     | 角色列表 | /rolemanage | 3
...
```

### 步骤 3：构建权限矩阵

以角色为行、关键 URL 为列：

```
角色 \ URL   | /deptmanage | /usermanage | /rolemanage | /testsysmenu | ...
-------------|:-----------:|:-----------:|:-----------:|:------------:|
超级管理员    |      ✅     |      ✅     |      ✅     |      ✅      |
CEO          |      ✅     |      ✅     |      ✅     |      ✅      |
总经理       |      ✅     |      ✅     |      ✅     |      ❌      |
部门经理     |      ✅     |      ✅     |      ❌      |      ❌      |
职员         |      ❌     |      ❌     |      ❌      |      ❌      |
```

✅ = 角色有该菜单权限（数据库中 `is_show=1` 且 `check=1`）
❌ = 角色无该菜单权限

### 步骤 4：提取实际执行逻辑

分析 Interceptor/SecurityConfig/Filter 中实际执行的鉴权逻辑：

```
强制代码：[文件名 + 行号]
执行逻辑：[用伪代码描述决策树]
```

### 步骤 5：计算"设计 vs 实际"偏差

对矩阵中每个 ❌ 单元格，根据实际执行逻辑判断该角色**实际能否访问**该 URL：

```
角色 \ URL   | /deptmanage     | /usermanage     | /rolemanage     |
             | 设计 | 实际     | 设计 | 实际     | 设计 | 实际     |
-------------|:----:|:----:    |:----:|:----:    |:----:|:----:    |
总经理       |  ✅  |  ✅      |  ✅  |  ✅      |  ✅  |  ✅(越权) |
部门经理     |  ✅  |  ✅      |  ✅  |  ✅      |  ❌  |  ✅(越权) |
职员         |  ❌  |  ✅(越权) |  ❌  |  ✅(越权) |  ❌  |  ✅(越权) |
```

## 与六层审计的关联

角色矩阵的结论用于：
1. **验证 Interceptor/SecurityConfig 的正确性**：设计是 ❌ 的单元格，执行逻辑必须拒绝
2. **标注越权的精确范围**：不只说"所有用户都能访问所有页面"，而是具体到"职员能访问 /deptmanage、/usermanage、/rolemanage 等 N 个管理页面"
3. **为 Controller 层审计提供基线**：哪些 Controller 方法只该被特定角色调用

## 输出格式

```markdown
## 角色权限矩阵

### 角色列表
[表格]

### 权限矩阵（设计意图）
[矩阵表格]

### 权限矩阵（实际执行结果）
[矩阵表格，用红色标记偏差]

### 偏差分析
- 偏差来源：[Interceptor/SecurityConfig 的哪个逻辑错误]
- 受影响角色：[列表]
- 受影响 URL：[N 个]
- 最严重偏差：[一句话描述]
```
