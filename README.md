# Vanta-Plugins-Store

VantaCode 插件商店索引。App 里的插件市场读的就是本仓库的 `index.json`，插件包在 `packages/` 下。

## 商店是怎么维护的

- `index.json` 与 `packages/*.zip` 由 GitHub Actions 每小时自动同步生成（`scripts/sync_stores.py`），来源是上游 Nox 插件商店和 AiCode 插件商店，**不要手改**，改了也会被下一次同步覆盖。
- 本地插件维护在 `local/index.json`，同步时合并进 `index.json`；包文件同样放在 `packages/`。
- 上游下架或更新版本时，本地索引和包文件会自动跟随。

## 安装插件

VantaCode → 设置 → 插件 → 插件市场，选中插件安装并启用即可。也可以把插件 zip 通过侧载方式导入。

## 本地插件

| 插件 | 说明 |
| --- | --- |
| Vanta娘（`vanta.niang`） | VantaCode 自研桌宠：按状态播放动画片段，带气泡台词、可拖拽、可调大小 |
| VantaGate 网关（`vanta.gateway`） | 本地 OpenAI 兼容网关，把多个免费模型渠道汇成一个供应商，装完自动注册为供应商 |
| Magpie 网关（`magpie.gateway`） | 在 App 的 Linux 环境里托管 magpie 本地 AI 网关，一个端点同时说 OpenAI Chat / Responses、Anthropic Messages 与 Gemini |
| 破甲注入器（`dsh.purge`） | 官方收录 · 群友提供 |
| VantaCode 桌宠（`vanta.pet`） | 电脑端桌宠：透明悬浮窗、按状态播放动画、可拖拽、气泡台词 |
