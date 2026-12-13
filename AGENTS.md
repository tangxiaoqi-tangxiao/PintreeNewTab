# PintreeNewTab 项目指南

## 项目概述
PintreeNewTab 是一个浏览器扩展，将书签转换为美观的新标签页导航页面。支持 Chrome/Edge。

## 技术栈
- **框架**: WXT (Web Extension Tools)
- **语言**: TypeScript + JavaScript  
- **样式**: Tailwind CSS + DaisyUI
- **包管理**: npm

## 关键目录
- `src/entrypoints/page/` - 新标签页主界面（HTML + CSS + JS）
  - `js/index.js` - 核心业务逻辑，页面初始化入口
  - `js/bookmarkApi.js` - 书签获取、排序（文件夹前置排序）、删除缓存
  - `js/bookmarkRender.js` - 书签/文件夹卡片渲染、空状态、文件夹图标预览
  - `js/bookmarkEditor.js` - 书签编辑弹窗（新建/编辑/图标选择）
  - `js/contextMenu.js` - 右键菜单（书签操作、新建书签/文件夹）
  - `js/sidebar.js` - 侧边栏导航树渲染
  - `js/breadcrumb.js` - 面包屑导航
  - `js/search.js` - 搜索（书签/网页/AI）
  - `js/drag.js` - 书签拖拽排序（sortablejs）
  - `js/settings.js` - 设置项绑定（右键菜单、新标签页、文件夹图标、文件夹前置、主题模式）
  - `js/theme.js` - 主题应用与切换（浅色/自动/深色）
  - `js/state.js` - 全局状态（当前文件夹、面包屑、图标模式）
  - `js/i18n.js` - 国际化文案填充
  - `css/` - 样式（`index.css` 入口 + `styles.css` Tailwind/daisyUI 配置）
  - `config/index.js` - IndexedDB 数据库名配置
  - `utils/` - 工具函数（`IndexedDB.js` 数据库封装, `utils.js` favicon处理/树操作）
- `src/entrypoints/background/` - 后台脚本（点击插件图标打开新标签页）
- `src/entrypoints/content/` - 内容脚本（当前为空）
- `public/_locales/` - 国际化文件 (7种语言)

## 主要功能
1. **书签管理** - 获取、渲染、编辑、删除、创建书签/文件夹，支持拖拽排序
2. **搜索** - 书签搜索、网页搜索(Google/Bing/百度)、AI搜索(ChatGPT/Perplexity/秘塔)
3. **图标管理** - 自动获取favicon，支持本地上传，IndexedDB缓存
4. **主题切换** - 明/暗主题，跟随系统
5. **国际化** - 支持中/英/日/韩/俄/德语

## 构建命令
```bash
npm install        # 安装依赖
npm run dev        # 开发模式
npm run build      # 生产构建
npm run zip        # 打包扩展
```

## 权限说明
- `storage` - 存储用户设置
- `bookmarks` - 访问浏览器书签  
- `favicon` - 获取网站图标

## 核心依赖
- `sortablejs` - 书签拖拽排序
- `wxt` - Web扩展开发框架
- `tailwindcss` (v4) + `daisyui` (v5) - UI样式

## 文字颜色体系
浅色与深色模式下的文字颜色采用统一对应关系，保证两种模式下文字清晰可读。新增或修改文字元素时遵循以下对应关系：

| 用途 | 浅色模式 | 深色模式 |
| --- | --- | --- |
| 标题/主文字（应用名、弹窗标题、书签标题、输入框文字） | `text-gray-900` | `dark:text-gray-100` |
| 标签（表单标签、侧边栏导航） | `text-gray-700` | `dark:text-gray-300` |
| 正文/次要（页脚、搜索图标、空状态提示） | `text-gray-500` | `dark:text-gray-400` |
| 弱化文字（图标选项标签、书签URL） | `text-gray-600` | `dark:text-gray-400` |

规则：
- 每个文字元素必须同时设置浅色和深色，缺一不可（浅色用深灰、深色用浅灰，一一对应）。
- 禁止出现颜色倒置（如深色模式比浅色模式更暗）或对比度过低（如浅色模式用 `gray-400` 以下）。
- 弹窗/菜单等容器内若未显式设置文字颜色，会继承 daisyUI 的 `--color-base-content`（浅色近黑、深色近白），此时不需要额外添加 `text-*` 类。

## 主题色
项目品牌主题色为绿色 `#0BA665`（`rgb(11, 166, 101)`）。

- **使用位置**：加载 spinner（`border-top-color`）、文件夹图标（`fill`）、侧边栏选中态（`text-main-500`）、`.text-main-500` 类、`.btn-brand` 绿色按钮等。
- **`.btn-brand` 按钮**（styles.css 定义）：背景 `rgba(11, 166, 101)`，白字，hover `#0a9457`，active `#09804b`。用于需要强调品牌色的操作按钮（如新功能提醒的"知道了"）。
- **深色模式不改变品牌绿**，主题色在明暗模式下保持一致。
- 需要强调色时优先使用品牌绿，避免混入无关色相。

## Git 提交与发版流程

适用于本项目（`master` → `origin`，SSH：`git@github.com:tangxiaoqi-tangxiao/PintreeNewTab.git`）。发布由 tag 触发 CI，因此顺序不能乱。

### 1. 提交信息格式

```
type(scope)：中文描述
```

- `type`：`feat` / `fix` / `docs` / `build` 等，与历史提交保持一致。
- `scope`：模块名，如 `contextMenu`、`drag`、`search`、`settings`、`favicon`；跨模块可用顿号连接（`feat(contextMenu、drag、search、settings)：…`）。
- 冒号使用全角「：」，描述用中文、简洁、不带句号。
- 一次提交只做一类改动；不要用 `git add .`，只添加本次涉及的文件。

### 2. 版本号规则

- 版本号来源：`scripts/get-version.mjs`，优先级 `APP_VERSION` 环境变量 > 最新 git tag > `package.json` > `0.0.0`。
- **以 git tag 为准**，`package.json` 的 `1.0.0` 只是占位，不需要改。
- 小修/优化：patch +1（`1.2.13` → `1.2.14`）；较大功能可 minor +1（`1.3.0`）。动手前与用户确认目标版本。

### 3. 完整流程（从改代码到发布）

```powershell
# ① 改完代码先做类型检查
npm run compile                      # tsc --noEmit，必须无报错

# ② 提交功能改动（只 add 涉及文件）
git add src/entrypoints/page/js/contextMenu.js src/entrypoints/page/index.html
git commit -m "feat(contextMenu)：删除确认弹窗显示书签或文件夹标题"

# ③ 更新 release.md：只保留当前版本一个分节
#    ## v1.2.14 简短标题
#    1. 条目一
#    2. 条目二

# ④ 生成 changelog.data.js
#    未打 tag 时最新 tag 还是旧版本，必须用 APP_VERSION 覆盖，否则脚本会因版本不一致 exit 1
$env:APP_VERSION='v1.2.14'; node scripts/sync-changelog.mjs

# ⑤ 提交更新说明
git add release.md src/entrypoints/page/js/changelog.data.js
git commit -m "docs(release)：release"

# ⑥ 打注记标签（历史标签为空消息，指向更新说明提交）
"" | git tag -a v1.2.14 -F -

# ⑦ 推送分支和标签
git push origin master
git push origin v1.2.14

# ⑧ 本地验证打包（可选，但建议）
npm run zip                          # 产物 .output/wxt-starter-<版本>-chrome.zip
```

### 4. 推送 tag 之后会发生什么

`.github/workflows/build.yml` 监听 `v*.*.*` 标签推送，自动执行 `npm install` → `npm run zip` → 用 `softprops/action-gh-release` 创建 GitHub Release，附件为 `.output/*.zip`，Release 正文取**该 tag 提交里的 `release.md`**。

因此：**必须先提交更新说明，再打 tag**，否则发布的 Release 正文还是旧版本内容。

### 5. 常见坑

- `npm run build` / `npm run zip` 会触发 `prebuild` / `prezip` 自动跑 `sync-changelog`；若 `release.md` 首个分节版本 ≠ 当前版本（最新 tag），脚本报错退出，用 `APP_VERSION=vX.Y.Z` 临时覆盖。
- `release.md` 出现多个版本分节时只取第一个并告警，因此每次发版要清掉旧分节。
- PowerShell 中 `git push` 的正常输出走 stderr，会显示成 `RemoteException`，**不代表失败**；看 `old..new master -> master` 或 `git status -sb` 确认。
- PowerShell 会把 `-m ""` 吞掉，报 `switch 'm' requires a value`；打空消息标签用 `-F -` 传空 stdin。
- 行尾 `LF will be replaced by CRLF` 警告可忽略（仓库换行策略所致）。
- 不要提交 `.output/`、`node_modules/`、`.wxt/`。
- 标签建议带 `v` 前缀并保持三位语义化版本，CI 只匹配 `v[0-9]+.[0-9]+.[0-9]+`。

### 6. 本次实际操作记录（可作为范例）

| 步骤 | 提交 / 标签 |
| --- | --- |
| 功能改动 | `fdcd01d feat(contextMenu)：删除确认弹窗显示书签或文件夹标题` |
| 更新说明 | `6e11ed0 docs(release)：release`（含 `release.md`、`changelog.data.js`） |
| 标签 | `v1.2.14`（注记标签，空消息，指向 `6e11ed0`） |
| 推送 | `master` 与 `v1.2.14` 均已推送 |
| 产物 | `.output/wxt-starter-1.2.14-chrome.zip`，manifest 版本 `1.2.14` |

