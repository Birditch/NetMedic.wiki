# 贡献指南

> Language: 简体中文 | [English](Contributing-en)

欢迎贡献 bug report、DNS 提供商、语言翻译、平台后端和诊断能力。

## 报告 bug

请在 issue 中尽量包含：

- `python run.py status` 输出
- `python run.py check` 输出，可以打码公网 IPv4
- Windows 版本，建议附 `winver`
- 是否使用软路由、旁路由、VPN 或透明代理
- 触发问题的准确命令

## 本地开发

```powershell
git clone https://github.com/Birditch/NetMedic.git
cd NetMedic
pip install -r requirements.txt
python run.py status
```

提交前至少跑：

```powershell
python -m compileall netmedic
```

如果安装了开发依赖，也建议跑 pyflakes。

## 代码风格

- Python 3.10 或更新。
- 4 空格缩进。
- 类型提示鼓励使用。
- 一个 PR 只做一类改动。
- 避免把无关格式化混进功能 PR。

## 添加 DNS 提供商

默认目录只接受不做内容过滤的解析器。请不要把广告过滤、成人内容过滤、恶意站点过滤或政治过滤服务加入默认目录。

需要改：

- `netmedic/data/public_dns.py`
- `netmedic/fix/doh.py` 中的 `DOH_PROVIDERS`

每个 DoH 条目需要：

- `url`
- `region`
- `operator`
- `notes`
- `v4_ips`
- 可选 `v6_ips`

## 添加语言

1. 复制 `netmedic/locales/en.json` 到 `netmedic/locales/<lang-code>.json`。
2. 翻译 value，不要翻译 key。
3. 把语言代码加入 `netmedic/i18n.py` 的 `SUPPORTED`。
4. 更新 README 中的语言列表。
5. 开 PR。

语言代码建议使用 IETF 代码，例如 `de`、`fr`、`pt-BR`。

## 平台后端

Windows 后端当前是完整修复路径。macOS / Linux 已有包安装和运行时预览支持，DNS 写入后端见 [[路线图|Roadmap]]。

贡献平台后端时，请优先保持 `PlatformAdapter` 的抽象稳定，避免让上层 CLI 依赖平台细节。

## 发布流程

维护者发布时通常需要：

1. 更新 `netmedic/__init__.py` 中的版本。
2. 更新 `CHANGELOG.md`。
3. 打 `vMAJOR.MINOR.PATCH` 标签。
4. 推送标签并发布 wheel / sdist。
