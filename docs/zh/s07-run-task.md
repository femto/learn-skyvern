# s07: run_task

> 一句话任务。

## 问题

你想快速验证 Skyvern 的能力, 又不想搭建复杂流程。

## 解决方案

使用 `Skyvern.run_task` 直接运行一句话任务。

## 最小代码

```python
from skyvern import Skyvern

skyvern = Skyvern()
result = await skyvern.run_task(prompt="Find the top post on hackernews today")
print(result)
```

## 试一试

1. 把 prompt 换成你自己的业务场景
2. 记录任务输出并保存为日志
