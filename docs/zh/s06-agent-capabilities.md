# s06: page.agent 能力

> 高阶代理能力。

## 问题

复杂任务往往需要跨多步的推理和动作编排。

## 解决方案

使用 `page.agent` 提供的高阶能力:

- `run_task(prompt)`
- `login(credential_type, credential_id)`
- `download_files(prompt)`
- `run_workflow(workflow_id)`

## 最小代码

```python
await page.agent.login(credential_type="skyvern", credential_id="cred_123")
await page.agent.run_task("Complete checkout with: John Snow, 12345")
```

## 试一试

1. 用 `run_task` 执行一个多步任务
2. 如果有凭据, 尝试 `login`
