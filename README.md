# LX Music 音源备份

自己用的洛雪音乐（LX Music）自定义音源，2026-12-08 从 [pdone/lx-music-source](https://github.com/pdone/lx-music-source) 下载备份。

| 文件 | 音源 | 版本 | 说明 |
|---|---|---|---|
| `jiexiang.js` | 杰翔聚合音源 | 2.3.0 | 主力。全平台 flac，网易/QQ/酷我/酷狗支持母带，多接口互备 |
| `hyw.js` | HYWmusic 公益版 | v1.2.0 | 备用。酷我/QQ/网易最高 24bit，咪咕/汽水 320k |
| `changqing.js` | 长青SVIP音源 | 1.3.0 | 备用。脚本混淆过，iPhone 改版闪退时先删它 |
| `feichangdao.js` | 非常刀 | v5 | 备用 |
| `xinglan.js` | 星澜聚合音源 | v4.0.2 | 备用 |

## 怎么导入

LX Music → 设置 → 自定义源 → 在线导入，贴下面的链接（国内加了 gh-proxy 加速）：

```
https://gh-proxy.org/https://raw.githubusercontent.com/axjlzd/xzd-lx-cy/main/jiexiang.js
https://gh-proxy.org/https://raw.githubusercontent.com/axjlzd/xzd-lx-cy/main/hyw.js
https://gh-proxy.org/https://raw.githubusercontent.com/axjlzd/xzd-lx-cy/main/changqing.js
https://gh-proxy.org/https://raw.githubusercontent.com/axjlzd/xzd-lx-cy/main/feichangdao.js
https://gh-proxy.org/https://raw.githubusercontent.com/axjlzd/xzd-lx-cy/main/xinglan.js
```

加速打不开就把开头的 `https://gh-proxy.org/` 删掉再试。也可以下载 `.js` 文件到手机"文件"App，用"本地导入"。

## 哪个还能用

这类音源的服务器经常挂。导入成功但播不了歌，一般是服务器挂了，换下一个。
每日检测结果：https://raw.githubusercontent.com/pdone/lx-music-source/health-status/health-state.json

要更新到作者的最新版，用原作者的链接（把 `jiexiang` 换成其他名字）：
```
https://gh-proxy.org/https://raw.githubusercontent.com/pdone/lx-music-source/main/jiexiang/latest.js
```

## iPhone 上的替代软件

洛雪闪退得厉害时可以试 [CyMusic](https://github.com/gyc-12/Cymusic)（iPhone 专用，也能导入音源脚本，需要自己签名安装）：
https://github.com/gyc-12/Cymusic/releases/download/1.2.0/CyMusic-1.2.0.ipa

> 仅个人使用，不传播、不商用。
