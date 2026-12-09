# fptv — 亚洲 IPTV 直播源

日本 / 韩国 / 台湾 / 香港 / 澳门 / 新加坡电视直播源，自建管道生成（iptv-api 引擎，数据源为 [iptv-org](https://iptv-org.github.io) 六国名单），每 24 小时自动更新。

## 订阅地址

全量版（159 个频道，六地齐全）：

- M3U（Kodi / VLC / 播放器）：https://raw.githubusercontent.com/leop017/fptv/main/iptv.m3u
- TXT（TVBox）：https://raw.githubusercontent.com/leop017/fptv/main/iptv.txt

测速版（89 个频道，美国节点实测可播的子集）：

- M3U：https://raw.githubusercontent.com/leop017/fptv/main/iptv-tested.m3u
- TXT：https://raw.githubusercontent.com/leop017/fptv/main/iptv-tested.txt

## 国内备用镜像（gh-proxy，内容与主链接同步）

主链接打不开或很慢时用这些：

- 全量版 TXT：https://gh-proxy.com/https://raw.githubusercontent.com/leop017/fptv/main/iptv.txt
- 全量版 M3U：https://gh-proxy.com/https://raw.githubusercontent.com/leop017/fptv/main/iptv.m3u
- 测速版 TXT：https://gh-proxy.com/https://raw.githubusercontent.com/leop017/fptv/main/iptv-tested.txt
- 测速版 M3U：https://gh-proxy.com/https://raw.githubusercontent.com/leop017/fptv/main/iptv-tested.m3u

## 分组频道数

| 分组 | 全量版 | 测速版 |
| --- | --- | --- |
| 日本 | 20 | 18 |
| 韩国 | 71 | 49 |
| 台湾 | 32 | 12 |
| 香港 | 18 | 2 |
| 澳门 | 7 | 0 |
| 新加坡 | 11 | 8 |

## 说明

- 测速在美国出口节点进行。港澳台不少频道有地区限制（如 RTHK、HOY、TDM、台湾各台），在美国测不通、但在对应地区网络或代理下可播，因此全量版完整保留、未做删减；全量版中未测通的频道不保证在你的网络下可播，请以本地实测为准。
- 台标取自 iptv-org 订阅源自带地址。
- 姊妹仓库：中国大陆直播源 [leop017/iptv](https://github.com/leop017/iptv)。
