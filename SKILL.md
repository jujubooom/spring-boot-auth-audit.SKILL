---
name: spring-auth-audit
description: This skill should be used when the user asks to "audit authorization", "audit Spring Security", "check privilege escalation", "find auth bypass", "review access control", "越权审计", "鉴权审计", "权限审计", or discusses Spring Boot security vulnerabilities.
version: 1.0.0
---

# Spring Boot 全链路鉴权审计

## 概述

本 Skill 对 Spring Boot 项目执行系统化的鉴权审计，覆盖请求链路的全部 6 层（Filter → SecurityConfig → Interceptor → Controller → AOP → DAO），加上角色权限矩阵的"设计意图 vs 实际执行"对比分析。

## 触发条件

当用户提及以下任一关键词时自动激活：
- "审计鉴权" / "审计权限" / "越权审计"
- "audit authorization" / "check privilege escalation"
- "找越权漏洞" / "检查权限控制"
- "find auth bypass" / "review access control"
- 讨论 Spring Boot 安全问题且涉及 Controller/Filter/Interceptor 权限

## 审计方法

严格遵循 `/spring-auth-audit` 命令中定义的 5 阶段流程：
1. 环境感知（确认项目类型 + Actuator 可用性）
2. 数据采集（运行时 + 源码 + 角色数据）
3. 角色权限矩阵构建（设计 vs 实际）
4. 六层逐层审计（参考 references/ 中的各层方法论）
5. 输出结构化报告

## 关键原则

- **只读不修**：绝不修改项目代码
- **证据驱动**：每个发现必须附文件路径和行号
- **默认拒绝原则**：鉴权逻辑应该是"默认拒绝，显式匹配才放行"
- **层间关联**：上一层失效会传导到下一层，最终有效层数可能为 0
- **角色矩阵与六层审计同等重要**：只看代码逻辑不看权限设计 = 盲人摸象
