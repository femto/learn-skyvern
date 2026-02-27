# s04: 四个 AI 命令

> 四个 AI 命令。

## 问题

你需要稳定的高层能力来描述动作、提取数据、校验状态。

## 解决方案

Skyvern 在 `page` 上提供四个核心 AI 命令:

- `act`
- `extract`
- `validate`
- `prompt`

## 最小代码

```python
# act
await page.act("Click the login button and wait for the dashboard to load")

# extract
result = await page.extract("Get the product name and price")
result = await page.extract(
    prompt="Extract order details",
    schema={"order_id": "string", "total": "number", "items": "array"}
)

# validate
is_logged_in = await page.validate("Check if the user is logged in")

# prompt
summary = await page.prompt("Summarize what's on this page")
```

## 试一试

1. 给 `extract` 加上 schema
2. 用 `validate` 判断页面是否成功跳转
