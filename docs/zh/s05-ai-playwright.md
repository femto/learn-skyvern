# s05: AI 增强 Playwright

> AI 增强 Playwright。

## 问题

传统 CSS/XPath 选择器容易因为页面变化而失效。

## 解决方案

在 Playwright API 里加入 `prompt` 参数, 让 AI 找元素。
也可以设置 fallback: 先用选择器, 失败再用 AI。

## 最小代码

```python
# 1. 传统 Playwright
await page.click("#submit-button")

# 2. AI 直接定位
await page.click(prompt="Click the green Submit button")

# 3. Fallback
await page.click("#submit-btn", prompt="Click the Submit button")
```

## 试一试

1. 把 selector 写错, 观察 AI fallback 是否接管
2. 比较纯 selector 与 prompt 的稳定性
