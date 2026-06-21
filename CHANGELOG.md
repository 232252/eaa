# Changelog

## 5.0.1 (2026-06-21)
- 🐛 **Bug 修复**
  - 修复 commands.rs 中硬编码版本号 "4.0.0" → 使用 `env!("CARGO_PKG_VERSION")` 与 Cargo.toml 同步
  - 修复 main.rs 中 `about = "...v4.0..."` 硬编码 → 移除版本号
  - 修复 cmd_validate 中硬编码 `±50.0` 异常阈值 → 改用常量 `EXTREME_DELTA_THRESHOLD`
  - 修复 types.rs 中注释 "Output mode (new in v4.0)" 保留作为历史记录
- 🐍 **脚本修复**
  - `scripts/migrate.py` 修复严重 bug: 用 bash 变量语法 `${EAA_DATA_DIR:-./data}` 在 Python 字符串里,完全无效。改用 `os.environ.get()`
- 🔧 **配置**
  - `Cargo.toml` 中 `repository` 字段从 `nicholasgao/eaa` 改为 `232252/eaa` (当前实际仓库)

## 5.0.0
- 初始发布
