# s09: TypeScript SDK

> TypeScript SDK。

## 问题

前端或 Node.js 环境里, 你需要用 TS SDK 连接 Skyvern。

## 解决方案

使用 `@skyvern/client` 并复用与 Python 相同的 API 思路。

## 最小代码

```typescript
import { Skyvern } from "@skyvern/client";

const skyvern = new Skyvern({ apiKey: "your-api-key" });
const browser = await skyvern.launchCloudBrowser();
const page = await browser.getWorkingPage();

await page.goto("https://example.com");
await page.click("#login-button");
await page.agent.login("skyvern", { credentialId: "cred_123" });
await page.click({ prompt: "Add first item to cart" });
await page.agent.runTask("Complete checkout with: John Snow, 12345");

await browser.close();
```

## 试一试

1. 用 TS SDK 复现 s03 的 Python 示例
2. 结合前端表单输入生成 prompt
