# s08: 连接本地 Chrome

> 接管自己的浏览器。

## 问题

有些场景需要使用本地浏览器配置、Cookie 或扩展。

## 解决方案

指定本地 Chrome 路径, 让 Skyvern 通过 CDP 连接。

## 最小代码

```python
from skyvern import Skyvern

browser_path = "/Applications/Google Chrome.app/Contents/MacOS/Google Chrome"

skyvern = Skyvern(
    base_url="http://localhost:8000",
    api_key="YOUR_API_KEY",
    browser_path=browser_path,
)

result = await skyvern.run_task(prompt="Find the top post on hackernews today")
print(result)
```

## 注意

从 Chrome 136 开始, 默认用户目录不可直接 CDP 连接。
Skyvern 会把默认 user_data_dir 复制到 `./tmp/user_data_dir` 后再连接。

## 试一试

1. 替换为你本机的 Chrome 路径
2. 用需要登录态的网站验证 Cookie 是否生效
