# BBE Translations

BBE 非官方翻译材质包 · Unofficial translations for BBE

本项目为 Minecraft Java 版模组 [BetterBlockEntities](https://github.com/EdeenMC/betterblockentities)（BBE）提供非官方多语言翻译。它是一个资源包，只包含 `assets/betterblockentities/lang/*.json`，不含模组代码，也不会修改原版游戏文本。

项目地址：<https://github.com/EndlessPixel/BBE-translations.git>

## 特性

- 共 36 个语言文件（含基准 `en_us.json`），覆盖常用 Minecraft 语言及地区变体。
- 键名与上游 `en_us.json` 完全对齐，便于随上游更新同步。
- 每日自动同步上游新增/改动的语言文件，有变更才提交。
- 可按需删减语言：不想要的 `*.json` 直接删除即可，不影响其他语言。

## 支持语言

| 语言 | 代码 | 语言 | 代码 | 语言 | 代码 |
|---|---|---|---|---|---|
| 英语（美国） | `en_us` | 英语（英国） | `en_gb` | 简体中文 | `zh_cn` |
| 繁体中文（台湾） | `zh_tw` | 繁体中文（香港） | `zh_hk` | 文言 | `lzh` |
| 日语 | `ja_jp` | 韩语 | `ko_kr` | 俄语 | `ru_ru` |
| 德语 | `de_de` | 法语 | `fr_fr` | 加拿大法语 | `fr_ca` |
| 西班牙语 | `es_es` | 墨西哥西班牙语 | `es_mx` | 巴西葡萄牙语 | `pt_br` |
| 欧洲葡萄牙语 | `pt_pt` | 意大利语 | `it_it` | 荷兰语 | `nl_nl` |
| 波兰语 | `pl_pl` | 土耳其语 | `tr_tr` | 乌克兰语 | `uk_ua` |
| 阿拉伯语 | `ar_sa` | 希伯来语 | `he_il` | 印地语 | `hi_in` |
| 泰语 | `th_th` | 越南语 | `vi_vn` | 印度尼西亚语 | `id_id` |
| 捷克语 | `cs_cz` | 瑞典语 | `sv_se` | 丹麦语 | `da_dk` |
| 挪威语（书面） | `nb_no` | 芬兰语 | `fi_fi` | 匈牙利语 | `hu_hu` |
| 希腊语 | `el_gr` | 罗马尼亚语 | `ro_ro` | 保加利亚语 | `bg_bg` |

兼容的资源包格式以 [`pack.mcmeta`](pack.mcmeta) 为准。

## 安装

1. 确认已安装 Minecraft Java 版和 BetterBlockEntities 模组；仅有本资源包时不会显示 BBE 配置项。
2. 克隆或下载本仓库：`git clone https://github.com/EndlessPixel/BBE-translations.git`；将得到的 `BBE-translations` 目录放入 `.minecraft/resourcepacks/`。
3. 进入游戏：**选项 → 资源包**，把本包移到右侧“已选中”列表。若同时启用其他资源包，请将本包放在上方以覆盖同名语言键。
4. 进入 **选项 → 语言**，选择上表中的对应语言。BBE 的设置界面即会显示为本语言。

服务端也可将本包放入服务器的 `resourcepacks` 目录并通过 `server.properties` 分发。

## 自动同步

[`.github/workflows/sync-upstream-lang.yml`](.github/workflows/sync-upstream-lang.yml) 每天 UTC 00:00（北京时间 08:00）自动执行，也可在 Actions 页面手动运行。

同步逻辑：

- 从 `EdeenMC/betterblockentities` 的 `main` 分支拉取 `en_us.json`、`pt_br.json`、`ru_ru.json`、`sv_se.json`。
- 校验下载内容为合法 JSON，失败则跳过，避免把 404 页面提交进来。
- 仅当文件内容与已提交版本不同时才提交。
- 其余语言文件在本仓库维护，不会被自动覆盖。

> 不建议手动修改上述 4 个自动同步的文件，改动会在下次运行时被覆盖。

## 参与翻译

欢迎提交 PR 补充或修正翻译：

- 以 `en_us.json` 为基准，保留全部键名，仅修改字符串值。
- 提交前用 `python3 -m json.tool <文件>` 校验 JSON 合法性。
- `BBE`、`Sodium`、`Vanilla`、`Fancy` 等专有名词或模式名建议保留原文。
- 新增语言请使用 Minecraft 官方语言代码命名，例如 `fr_fr.json`。

## 许可

本仓库中原创编写或整理的翻译内容以 **CC0 1.0 Universal** 贡献到公有领域，可自由复制、修改、分发，无需署名。详见 [`LICENSE`](LICENSE)。

从上游仓库同步的 `en_us.json`、`pt_br.json`、`ru_ru.json`、`sv_se.json` 版权归上游作者所有，仍遵循上游项目各自的许可。
