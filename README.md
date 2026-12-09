# Bedrock Cost Guard（已停止维护）

> ⚠ **本项目已停止维护，不再建议新部署。请改用 AWS 官方的 [AI cost governance](https://aws.amazon.com/aws-cost-management/ai-cost-governance/)。**
>
> 需要把告警推送到飞书、钉钉、企业微信，可以配合部署 [sample-ai-budget-notifier](https://github.com/huizi-2003/sample-ai-budget-notifier)。
>
> 本项目为示例代码（Sample），仅供学习和参考，不建议直接用于生产环境。使用本代码所产生的任何费用或安全风险由使用者自行承担，作者不提供任何担保或技术支持。
>
> 原功能说明、部署方式、自动更新机制等完整文档见 [docs/README-legacy.md](docs/README-legacy.md)。

## 为什么停止维护

本项目要解决的问题是：AWS 账单 T+1 才出数据，Bedrock 被滥用时要等第二天才发现。做法是每 5 分钟从 CloudWatch 拉 token 用量，乘以自己维护的价目表估算费用，超阈值推送 Webhook。

2026-12-01，AWS 在 Billing and Cost Management 里发布了 AI cost governance（[What's New](https://aws.amazon.com/about-aws/whats-new/2026/12/ai-cost-governance/)），免费提供：

- **AI Cost Dashboard**：用量产生后几分钟内看到 Amazon Bedrock、Kiro、AWS Quick 的花费，可按账号、Region、模型、IAM principal、Identity Center 用户和用户组拆分。
- **AI cost budget**：按天、周、月设预算，到阈值告警；Bedrock 超额时可以通过 SCP 自动拦截新请求。

官方方案按 AWS 实际单价计费，不需要维护价目表，并且支持整个 Organization、能定位到人、能拦截。这几点本项目都做不到，所以不再继续开发。

## 功能对照

| 本项目功能 | 官方替代方式 |
|---|---|
| Monitor：每 5 分钟估算全账号 Bedrock 费用 | AI Cost Dashboard，几分钟内可见，按实际单价计算 |
| 5min / 15min / daily 三层阈值告警 | 日 / 周 / 月 AI cost budget，可在 100% 之前加多档告警阈值；配 SNS 主题可实时收到告警 |
| Webhook 推送到飞书 / 钉钉 / 企业微信 | 官方不支持。部署 [sample-ai-budget-notifier](https://github.com/huizi-2003/sample-ai-budget-notifier)，把 AI cost budget 的 SNS 告警转发到群机器人 |
| 超阈值后人工处理 | 账号级 AI cost budget 开启 **Block Bedrock requests**，到 100% 自动拦截 |
| 按模型拆分费用 | Dashboard 按模型、Provider、Region、Token 类型拆分 |
| IAM 扫描（谁**有权限**调用 Bedrock） | Dashboard 按 IAM principal 拆分（谁**实际**产生了费用） |
| 无 | 按 Identity Center 用户、用户组、部门、成本中心拆分并设预算（预览） |
| 无 | Kiro、AWS Quick 的花费 |
| Reconciler：每日从 Cost Explorer 拉账单对账 | 账单真值仍以 Cost Explorer 为准；AI 花费也可用 CE API 的 `USAGE_TYPE_GROUP` 过滤查询 |
| 运行成本约 $8–9/月 | Dashboard 和预算免费；带拦截的预算每月前 2 个免费，之后每个 $0.10/天（[AWS Budgets 定价](https://aws.amazon.com/aws-cost-management/aws-budgets/pricing/)） |

## 迁移步骤

1. **打开 AI Cost Dashboard**：Billing and Cost Management 控制台 → AI cost dashboard。在 Organizations 管理账号登录可以看到全部成员账号。数据从 2026-11-25 开始，没有更早的历史。详见 [AI cost dashboard 文档](https://docs.aws.amazon.com/cost-management/latest/userguide/ai-cost-dashboard-what-is.html)。
2. **创建 AI cost budget**：Budgets → Create budget → Customize (advanced) → AI cost budget。要替代本项目的 daily 阈值，选 **Daily** 周期，并加几档低于 100% 的告警阈值。详见 [Creating an AI cost budget](https://docs.aws.amazon.com/cost-management/latest/userguide/create-ai-cost-budget.html)。
3. **配置 SNS 主题**：邮件告警是每天 UTC 09:00 汇总发送一次，只有 SNS 主题会在告警触发时立即收到。主题的访问策略需要允许 AWS Budgets 发布，见 [SNS 主题配置](https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-sns-policy.html)。要推送到飞书、钉钉、企业微信，直接部署 [sample-ai-budget-notifier](https://github.com/huizi-2003/sample-ai-budget-notifier)：它的栈会建好已配置访问策略的主题，把栈 Outputs 里的 `TopicArn` 填进预算的 **Amazon SNS topic ARN** 即可。
4. **（可选）开启 Bedrock 拦截**：在预算的 Alerts and blocking 步骤开启 **Block Bedrock requests**。前提条件见下文"官方方案的限制"，详见 [Blocking Amazon Bedrock usage](https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-action-block-bedrock.html)。
5. **（可选）按人追踪**：需要先配置 IAM Identity Center、开启 user-level attribution 和 trusted identity propagation。开启前的花费不会回填。

## 官方方案的限制

以下场景官方没有现成方案，迁移前请评估：

- **飞书 / 钉钉 / 企业微信推送**：官方告警只发邮件和 SNS。可以部署 [sample-ai-budget-notifier](https://github.com/huizi-2003/sample-ai-budget-notifier)，它订阅 SNS 主题，把告警转发到群机器人：AI cost budget 的阈值告警排版成中文，其他通知（Bedrock 拦截、恢复访问等）原样转发。
- **短窗口突增告警**：本项目的 5min / 15min 告警看的是"最近一段时间新增了多少"。官方预算只按日、周、月累计到阈值时告警，可以用日预算加多档阈值近似实现。
- **拦截的前提条件**：必须在 Organizations 管理账号创建，Organization 开启全部功能并启用 SCP；独立账号和成员账号不能设拦截。SCP 对管理账号不生效，管理账号自己的 Bedrock 调用拦不住。从达到上限到拦截生效有几分钟延迟，这段时间的用量照常计费。
- **按人预算**：Identity Center 用户和用户组的预算还在预览，只告警、不拦截。Bedrock 部分只统计发往 Bedrock Runtime 端点的按 token 计费推理，不含 Mantle 端点、批量推理和双向流。
- **统计范围**：Provisioned Throughput、Guardrails、非按 token 计费的推理不计入 AI 预算。
- **区域**：不支持中国区和 AWS GovCloud (US)。
- **每日日报**：官方没有主动推送的日报，需要在控制台查看或自己调用 CE API 汇总。

## 已部署本项目的用户

可以继续运行，已部署的栈不受本仓库停止维护的影响：自动更新只跟随 GitHub Release，不再发布新 Release 就不会再升级。价目表不再更新，新模型的费用估算可能不准。

确认官方方案满足需求后，建议删除栈以节省约 $8–9/月的 CloudWatch 费用。原来依赖本项目往飞书、钉钉、企业微信推送告警的，先部署 [sample-ai-budget-notifier](https://github.com/huizi-2003/sample-ai-budget-notifier) 并接到 AI cost budget 上，确认群里能收到再删栈。

**删除前备份数据（可选）**：删栈会一并删除 DynamoDB 表 `bedrock-cost-guard`，包括最近 90 天的对账记录。如需保留，先创建按需备份，备份在表删除后仍然保留：

```bash
aws dynamodb create-backup --table-name bedrock-cost-guard --backup-name bedrock-cost-guard-final
```

**删除栈**：以下命令都假设栈名是 `bedrock-cost-guard`，不是的话改 `STACK`。

```bash
STACK=bedrock-cost-guard
aws cloudformation delete-stack --stack-name $STACK
aws cloudformation wait stack-delete-complete --stack-name $STACK
```

**如果删除停在 `DELETE_FAILED`，原因是 `AgentCoreRuntime`**：开过自动更新的栈由 `StackUpdateRole` 执行删除。这个角色缺少 `bedrock-agentcore:DeleteWorkloadIdentity` 权限，删不掉 AI 账单总结用的 AgentCore Runtime，报错是 `not authorized to perform: bedrock-agentcore:DeleteWorkloadIdentity`。按下面的步骤处理，用的是你自己登录的权限，不需要改 IAM：

```bash
STACK=bedrock-cost-guard

# 1. 记下 Runtime ID。栈删除后就查不到了
RUNTIME_ID=$(aws cloudformation describe-stack-resource --stack-name $STACK \
  --logical-resource-id AgentCoreRuntime \
  --query StackResourceDetail.PhysicalResourceId --output text)
echo "$RUNTIME_ID"

# 2. 跳过 Runtime，删掉栈里的其余资源
aws cloudformation delete-stack --stack-name $STACK --retain-resources AgentCoreRuntime
aws cloudformation wait stack-delete-complete --stack-name $STACK

# 3. 手动删除 Runtime。它的 workload identity 会随之自动删除，整个过程约 3–4 分钟
aws bedrock-agentcore-control delete-agent-runtime --agent-runtime-id "$RUNTIME_ID"
```

几分钟后执行下面的命令，返回 `ResourceNotFoundException` 就说明 Runtime 已经删掉：

```bash
aws bedrock-agentcore-control get-agent-runtime --agent-runtime-id "$RUNTIME_ID"
```

**删除 `StackUpdateRole`**：这个角色设置了 `DeletionPolicy: Retain`，删栈后不会自动删除。确认栈已删除成功后执行（必须先删内联策略，再删角色）：

```bash
aws iam delete-role-policy --role-name $STACK-stack-update-role --policy-name StackUpdatePolicy
aws iam delete-role --role-name $STACK-stack-update-role
```

**（可选）删除日志组**：删栈不会删除 Lambda 和 AgentCore Runtime 的日志组。它们的保留期是 30 天，费用很低，不删也可以。要删除的话，先列出来确认都属于本栈：

```bash
aws logs describe-log-groups --log-group-name-prefix /aws/lambda/$STACK- --query 'logGroups[].logGroupName' --output text
aws logs describe-log-groups --log-group-name-prefix /aws/bedrock-agentcore/runtimes/bedrock_cost_guard_summarizer- --query 'logGroups[].logGroupName' --output text
```

再对列出的每一个执行 `aws logs delete-log-group --log-group-name <日志组名>`。

如果暂时不删栈，但想先停掉费用，可以在 Web Console「配置管理」页关闭监控总开关（停止 CloudWatch 拉取），在「版本管理」页关闭自动更新。
