# rime-ice（自用版）

基于 [iDvel/rime-ice](https://github.com/iDvel/rime-ice) 定制，配合 **Windows 小狼毫（Weasel）** 与 **Android Trime** 双端使用。

## 主要定制
- **微软双拼 + 全拼混打**：`double_pinyin_mspy.schema.yaml`（词典指向 `leslie.dict.yaml`，自造词使用 `custom_phrase_double.txt`）。
- **八股文语法模型**：启用 `zh-hans-t-essay-bgw`、`contextual_suggestions: true`、`max_sentences: 2`（需 `librime >= 1.17.0`；模型文件需自行放入本地 Rime 目录）。
- **独立英文模式**：新增 `en_mode` 开关（`中英` / `英文`，缩写 `混` / `英`），配合 `en_mode_processor`、`en_boost`、`en_comment_filter`、`en_spacer`、`en_user_filter`、`en_wild_*` 等 Lua 脚本与 `english.schema.yaml` / `english_full.schema.yaml` / `en_comment.schema.yaml`。
- **扩展词库**：在 `cn_dicts/` 中新增股票、诗词、地名、医学、药品、错音、多音等词库。
- **Trime 主题**：`leslie.trime.yaml`（雾凇6 · 优化版），配套字体位于 `fonts/`。

## 常用快捷键与触发
- `uU`：双拼部首拆字反查（`radical_mspy`）
- `` ` ``：辅码引导符
- `Control+Shift+9`（输入中）：发送 `;`（微软双拼 `ing` / Trime 按钮联动）
- `Caps_Lock` / `Shift_L`：提交编码（`default.custom.yaml`）

## 双端同步与注意事项
- 使用 Syncthing 同步时，参考 `.stignore` 忽略 `build/`、`*.userdb/`、`installation.yaml`、`user.yaml`、`default.custom.yaml` 等本地生成文件，避免双端二进制冲突。
- GitHub Actions 工作流保留自上游且限定 `if: github.repository == 'iDvel/rime-ice'`，在本仓库不会自动运行。
