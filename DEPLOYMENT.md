# EdgeTunnel 部署结构说明（deployment-refactor 分支）

> 本文档只描述**部署结构与部署方式**，不修改任何核心功能。
> 核心运行代码为根目录 `_worker.js`（单文件 Worker，`export default { fetch }` 入口），本分支未对它做任何改动。

## 一、项目结构

```text
edgetunnel/
├── _worker.js        # 核心：单文件 Worker，包含全部运行逻辑与内嵌管理页面（勿手动改动）
├── wrangler.toml     # Cloudflare Workers 配置：main = "_worker.js"，KV 绑定按需开启
├── package.json      # 【本分支新增】部署/开发脚本声明（npm run dev / deploy / dry-run / tail）
├── DEPLOYMENT.md     # 【本分支新增】本文档
├── README.md         # 项目主文档（功能说明、部署图文教程链接）
├── CHANGELOG         # 版本变更记录
├── LICENSE / img.png / .gitignore / .github/
```

关键事实：

- **本项目没有构建环节**（无打包器、无前端源码目录）：部署即上传 `_worker.js` 源码本身。
- **前端管理页面内嵌于 `_worker.js`**，部分静态页面引用外部 `https://edt-pages.github.io`。
- 因此不存在 Build Command / Build Output Directory，任何要求"构建产物目录"的部署配置都是不适用的。

## 二、推荐的部署方式：Cloudflare Workers（方案 B）

理由：`wrangler.toml` 已声明 `main = "_worker.js"`（Workers 入口约定）；项目无静态资产、无构建产物，单文件直传 Workers 最贴合项目现状，环境变量与 KV 绑定管理也最直接。

### 方式 1：wrangler 命令行（推荐，可脚本化/可回滚）

```bash
npm install            # 仅安装 wrangler 工具本身
npx wrangler login     # 浏览器授权一次
npm run deploy         # 等价于 wrangler deploy，按 wrangler.toml 部署
npm run dry-run        # 本地打包校验，不上传
```

环境变量与绑定建议写入 `wrangler.toml` 的 `[vars]`，或部署后在 Dashboard 的 Worker `设置 → 变量` 中配置（`keep_vars = true` 已保证部署不丢变量）。

### 方式 2：Dashboard 粘贴代码

Workers 控制台新建 Worker → 把 `_worker.js` 全文粘贴 → 保存部署 → `设置 → 变量` 添加 ADMIN 等变量 → `设置 → 绑定` 按需绑定 KV（变量名 `KV`）。

## 三、兼容的部署方式：Cloudflare Pages 上传（方案 A）

`_worker.js` 放在 ZIP 根目录时命中 Pages 的 `_worker.js` 高级模式约定，因此官方 main.zip 可直接在 Pages「上传资产」部署：

1. Pages 控制台 → `上传资产` → 项目取名 → 上传 ZIP → 部署
2. `设置 → 环境变量`：添加 `ADMIN`（管理密码）
3. `设置 → 绑定`：按需绑定 KV 命名空间（变量名 `KV`）
4. 重新上传 ZIP 创建新部署使其生效

> 注意：Pages 上传方式**每次更新都要手动重新上传 ZIP**，且环境变量/绑定修改后需重试部署；Workers 方式（方式 1）一条 `npm run deploy` 即可更新，更适合持续开发。

## 四、环境变量速查（与 README 一致）

| 变量名 | 必填 | 说明 |
| :--- | :---: | :--- |
| **ADMIN** | ✅ | 后台管理面板登录密码 |
| **KEY** | ❌ | 快速订阅路径密钥 |
| **UUID** | ❌ | 强制固定 UUID（UUIDv4 格式） |
| **PROXYIP** | ❌ | 全局自定义反代 IP |
| **URL** | ❌ | 默认主页伪装地址 |
| **GO2SOCKS5** | ❌ | 强制走 SOCKS5 的域名名单 |
| **DEBUG** | ❌ | 开发者调试日志 |
| **OFF_LOG** | ❌ | 关闭 KV 日志记录 |
| **BEST_SUB** | ❌ | 开启优选订阅生成器 |
| **PRELOAD_RACE_DIAL** / **TCP_CONCURRENT_DIAL** / **PROXY_CONCURRENT_DIAL** | ❌ | 拨号相关调优参数 |

## 五、测试与回滚

- **独立测试环境**：使用独立命名的 Worker（如 `edgetunnel-test`）部署，配置独立环境变量，绝不指向线上正式项目。
- **回滚**：`stable-current` 分支始终保存当前稳定版本；Workers 部署还可在 Dashboard `部署记录` 中一键回退到任意历史版本。
- **发布 ZIP**：`edgetunnel-deploy.zip` = 仓库内容原样打包（不含 node_modules/dist 等开发缓存），仅用于备份与手动迁移，不改变项目结构。
