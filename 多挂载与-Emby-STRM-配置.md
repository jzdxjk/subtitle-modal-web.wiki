# 多挂载与 Emby STRM 配置

## 卷与端口

**冒号左边是 NAS 上的实际目录，右边是字幕云在容器里看到的目录。** 多个媒体目录用不同的容器路径；从旧版升级时尽量保留原路径和主机端口。

~~~yaml
volumes:
  - ./config:/config
  - ./cache:/cache
  - ./media:/mnt/media
  - ./media-115:/mnt/115
  - ./output:/output
  - ./strm:/strm
~~~

| 路径 | 用途 |
| --- | --- |
| /config | 配置、升级快照和数据库。需要支持 POSIX 权限。 |
| /cache | 缓存。 |
| /mnt/media、/mnt/115 | 两个媒体来源示例。 |
| /output、/strm | 字幕输出、STRM 文件目录。 |

## Emby STRM HTTP/HTTPS 直链

STRM 文件里是链接，不等于视频本身已挂载。要让字幕云读取 Emby 的 HTTP/HTTPS 直链，需要把信任的站点加入白名单。下面都是示例域名：

~~~yaml
environment:
  - TZ=Asia/Shanghai
  - SUBTITLE_V4_STRM_ORIGINS=https://media.example.com
  - SUBTITLE_V4_STRM_REDIRECT_ORIGINS=https://cdn.example.com
~~~

第一项允许字幕云访问源站，第二项允许跳转到指定 CDN；只有真的存在跳转才需要配置后者。只加自己信任的站点，不要把账号、Token 或带凭据的地址贴到公开问题单。

## Emby 后台任务默认策略

Emby 插件后台任务默认只走自有设备，不会因为后台任务隐式触发付费 Modal。公开排障时不要泄露插件令牌。
