# s03: Python SDK 起步

> SDK 起步。

## 问题

UI 适合体验, 但真正落地通常需要 Python SDK 来编排流程。

## 解决方案

使用 `Skyvern` 客户端启动浏览器, 获取页面对象。

## 最小代码

```python
from skyvern import Skyvern

# 本地模式
skyvern = Skyvern.local()

# 或连接 Skyvern Cloud
# skyvern = Skyvern(api_key="your-api-key")

browser = await skyvern.launch_cloud_browser()
page = await browser.get_working_page()

await page.goto("https://example.com")
await page.click("#login-button")
```

## 试一试

1. 加入 `page.click(prompt="Click the login button")`
2. 完成后记得 `await browser.close()`
