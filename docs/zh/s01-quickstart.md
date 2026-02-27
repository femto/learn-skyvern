# s01: 本地 quickstart

> 先跑起来。

## 问题

第一次上手, 最重要的是确认本地环境和服务都能正常启动。

## 解决方案

使用官方 quickstart 一步完成依赖与服务启动。

## 最小步骤

```bash
pip install skyvern
skyvern quickstart
```

如果你有自定义数据库, 可以传入连接串:

```bash
skyvern quickstart --database-string "postgresql+psycopg://user:password@localhost:5432/skyvern"
```

## 试一试

1. 运行 `skyvern quickstart` 后, 查看终端输出是否包含服务地址
2. 下一节用 UI 验证是否可访问
