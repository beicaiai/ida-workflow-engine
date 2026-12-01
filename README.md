# ida-workflow-engine

**beicaiworkflow 的可选 native 分析引擎（IDA Pro 9.4 便携版）。**

主仓库：[beicaiai/beicaiworkflow](https://github.com/beicaiai/beicaiworkflow)

## 这是什么

beicaiworkflow 的六阶段流水线默认用 **Ghidra 12.2** 做 native 分析。本仓库提供 IDA Pro 9.4 作为可选增强引擎 —— 装上后 agent 可以同时调度两个反编译器交叉验证，native 链路的伪代码质量和符号还原度会明显提升。

## 获取

下载 Release 里的 `IDA.zip`（约 1.7 GB）：

> **[⬇ 下载 IDA.zip](https://github.com/beicaiai/ida-workflow-engine/releases/download/v1.0/IDA.zip)**

SHA256：

```
（见 Release 页面）
```

## 部署（给 agent 的指令）

1. 下载 `IDA.zip`
2. 解压到 beicaiworkflow 根目录，得到 `IDA/IDA_Pro_9.4_CN/`（`ida.exe` 在这一层）
3. 重跑 `一键部署.bat`，看到 `[OK] IDA 9.4 便携版（ida-pro-mcp 13337）` 即识别成功
4. IDA 内菜单 `Edit → Plugins → MCP` 启动服务，地址 `http://127.0.0.1:13337/mcp`
5. agent 客户端手动添加：

```json
{"mcpServers":{"ida-pro-mcp":{"type":"http","url":"http://127.0.0.1:13337/mcp"}}}
```

## 目录结构（解压后）

```
IDA/
└── IDA_Pro_9.4_CN/
    ├── ida.exe              (12.3 MB，主程序)
    ├── ida.dll / ida32.dll  (反编译核心)
    ├── sig/                 (FLIRT 签名库 1.4 GB)
    ├── python311/           (内置 Python，IDAPython 开箱即用)
    ├── til/ plugins/ cfg/   (类型库 / 插件 / 配置)
    └── 【先看我】readme.md   (原包说明)
```

## 不装它行不行

**行。** beicaiworkflow 的全部六阶段（接入→侦察→构建→门禁→减枝→加固交付）在只有 Ghidra 的情况下完整跑通，功能零缺失。装 IDA 属于效果增强，不是功能补齐。

## 版本

| 组件 | 版本 |
|---|---|
| IDA Pro | 9.4 Build 260714 |
| 内置 Python | 3.11.9 |
| ida-pro-mcp | 2.0.0（66 个工具） |

## 许可

IDA Pro 是 Hex-Rays SA 的商业软件。本仓库内容仅供 beicaiworkflow 工作流内部对接使用。

---

**作者：贝才**
