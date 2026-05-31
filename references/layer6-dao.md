# 第 6 层审计：DAO 数据级权限隔离

## 原理

前 5 层管"能不能访问这个功能"，DAO 层管"能看到多少数据"。即使用户通过了所有鉴权进入了功能页面，DAO 查询中如果没有数据隔离条件，用户就能看到/操作全量数据（水平越权）。

**数据隔离的三种模式**：

| 模式 | SQL 特征 | 适用场景 |
|------|---------|---------|
| 无隔离 | `SELECT * FROM table` | 系统管理功能（前提是前面几层拦住了普通用户） |
| 按用户隔离 | `WHERE user_id = ?` | 个人数据（笔记、日程、计划等） |
| 按层级隔离 | `WHERE dept_id = ? OR father_id = ?` | OA/企业场景（下属数据、部门数据） |

## 寻找方法

```bash
# JPA @Query 注解
grep -rn "@Query" --include="*.java" -l

# MyBatis XML mapper
find . -name "*.xml" -path "*/mappers/*"

# JPA 方法名查询（Spring Data 自动生成 SQL 的方法）
grep -rn "findBy\|findAll\|getBy\|queryBy\|readBy" --include="*Dao.java\|*Repository.java"
```

## 审计方法

### 1. 逐个检查 JPA @Query

对每个 `@Query` 注解：

```
检查 WHERE 条件中是否包含：
□ user_id = :currentUser 或 user_id = ?1
□ dept_id = :currentDept
□ tenant_id = :currentTenant
□ 子查询限定可访问的资源 ID 集合
```

标记所有**无任何隔离条件**的 SELECT 查询。

### 2. 逐个检查 JPA 方法名查询

Spring Data JPA 的方法名自动解析为 SQL：
```java
List<User> findByIsLock(Integer isLock);         // → WHERE is_lock = ? — 无隔离
List<User> findByDeptAndIsLock(Dept dept, ...);  // → WHERE dept_id = ? AND ... — 有隔离
List<Note> findByUserId(Long userId);             // → WHERE user_id = ? — 有隔离
```

### 3. 逐个检查 MyBatis XML

对每个 `<select>` 标签：
```xml
<select id="findAll" resultType="User">
    SELECT * FROM user WHERE is_lock = 0  <!-- 无 userId 过滤 → 标记 -->
</select>

<select id="findMine" resultType="Note">
    SELECT * FROM note WHERE user_id = #{userId}  <!-- 有 userId 过滤 → 正确 -->
</select>
```

### 4. 反向追溯（关键步骤）

对于每个无隔离的 DAO 方法，搜**谁在调用它**：

```bash
grep -rn "无隔离方法名" --include="*.java"
```

判断：
```
调用方是管理员专用 Controller
  AND 前面各层鉴权有效 → 无问题（管理员本该看全量数据）

调用方是普通用户 Controller
  OR 前面各层鉴权失效 → 水平越权漏洞
```

### 5. 检查参数来源

DAO 方法接收的 userId/deptId 参数从哪里来？

```java
// 危险：userId 来自前端参数
@RequestMapping("/notes")
public String myNotes(@RequestParam Long userId) {
    noteDao.findByUserss(userId);  // ← 传啥查啥，可越权看别人笔记
}

// 安全：userId 来自 session
@RequestMapping("/notes")
public String myNotes(HttpSession session) {
    Long userId = (Long) session.getAttribute("userId");
    noteDao.findByUserss(userId);  // ← 只能看自己的笔记
}
```

## 输出格式

```
## 第 6 层：DAO 数据隔离
- DAO 文件总数：N 个
- 有 @Query 注解的 DAO：X 个
- MyBatis XML mapper：Y 个
- 无数据隔离的 SELECT 查询：[列表，标注调用方]
- 调用方未做鉴权的危险组合：[列表]
- 发现的漏洞：[列表]
- 结论：[一句话]
```
