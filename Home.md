# 字幕云使用指南

把 NAS 上的视频变成可管理的字幕任务：选择媒体、提取音频、生成或翻译字幕，再把字幕保存到指定目录。

> [!TIP]
> **第一次装，从快速部署开始。** 已经在用 3.x 的用户不要套用新装模板，请走升级指南，保留原来的数据卷和目录映射。

| 你想做什么 | 从这里开始 |
| --- | --- |
| 我是第一次装 | [快速部署](快速部署) |
| 我在用 3.x，想带着旧数据升级 | [3.x 无损升级与回退](3.x-无损升级与回退) |
| 我已经在用 4.x，想更新 | [OTA 在线更新与镜像更新](OTA-在线更新与镜像更新) |
| 我想用官方壁纸、任务分页或管理 Colab | [v4.0.15 常用功能](v4.0.15-常用功能) |
| 我有多个媒体盘，或用 Emby 的 STRM | [多挂载与 Emby STRM 配置](多挂载与-Emby-STRM-配置) |
| 找不到字幕、PWA 报错，或更新一直转圈 | [常见问题](常见问题) |

## 先分清两种更新

**OTA 在线更新**在字幕云网页里完成，更新应用，不用重拉容器镜像。**镜像更新**由 Docker 拉取新镜像，适用于首次安装、从 3.x 升级，或发版说明明确要求更换运行环境的情况。

查版本时看[公开更新日志](https://github.com/jzdxjk/subtitle-modal-web/blob/main/CHANGELOG.md)，不要只拿 Docker 标签和网页里的应用版本互相比。OTA 更新后，镜像标签不一定会变。

[在线更新包](https://github.com/jzdxjk/subtitle-cloud-ota/releases) · [Compose 模板](https://github.com/jzdxjk/subtitle-modal-web/blob/main/docker-compose.yml) · [反馈问题](https://github.com/jzdxjk/subtitle-modal-web/issues)
