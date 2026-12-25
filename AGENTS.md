# `ruoyi-vue-pro` 后端仓库协作规则

## 真实范围

本仓库是 Java 17、Spring Boot 3.x 的多模块后端。商城相关代码位于：

- `yudao-module-mall/yudao-module-product`
- `yudao-module-mall/yudao-module-promotion`
- `yudao-module-mall/yudao-module-trade`
- `yudao-module-mall/yudao-module-trade-api`
- `yudao-module-mall/yudao-module-statistics`

服务入口是 `yudao-server`。根 `pom.xml` 当前注释了商城模块，`yudao-server/pom.xml` 也有商城、会员和支付依赖的注释项。

## 模块启用门禁

不要因为任务涉及商城代码就自动取消 POM 注释。先确认：

1. 需要启用哪些模块
2. `yudao-server` 是否需要新增依赖
3. 数据库初始化和升级 SQL 是否需要变化
4. 现有系统、基础设施和权限模块是否受影响
5. 启用后使用哪个启动配置和验证环境

模块启用属于人工审查项。

## 允许修改范围

只修改当前任务指定的模块、`yudao-server` 依赖、SQL、测试和文档。不要因为编译失败而顺手启用全部商城、会员、支付或其他模块。

## 业务规则

- 金额使用整数分或 `BigDecimal`。
- 订单、支付、退款和库存必须明确事务、幂等、并发和重试行为。
- 权限和租户隔离必须在服务端执行。
- 操作日志要包含操作者、目标、前后状态、请求标识和时间。
- 数据库迁移必须有兼容性、回滚或恢复说明。
- 不打印或提交子仓库 `.env` 中的值。

## 最小验证命令

根据任务范围优先使用：

```powershell
.\mvnw.cmd -pl yudao-server -am -DskipTests package
.\mvnw.cmd -pl yudao-server -am test
```

如果任务只涉及商城模块，应补充对应模块的最小 Maven 验证，并说明是否因根 POM 未启用而无法执行完整服务验证。不要把未启用模块的静态编译描述为可运行。

## 完成报告

报告模块启用状态、依赖变化、API、权限、SQL、事务、并发、测试命令、实际结果、未验证项和 commit。

