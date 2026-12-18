# 07 · COOL Radio 公开订阅（个人网络电台播放器）

**COOL Radio** 已正式上架中国大陆区 App Store——一款为个人网络电台与播客打造的独立播放器，
原生苹果风格，无广告、无需注册登录。本仓库收录其**公开订阅**，供读者导入收听。

> COOL Radio 为**全平台**应用：iOS（App Store 正式版 / TestFlight 公测）、
> Android（APK，亦可装安卓电视与电视盒子）、Mac、Windows。
> 其中**安卓版与本仓库的安卓平板部署直接相关**，可作为平板的附加应用安装。

## 公开订阅

```
https://cooltv.top/radio_public.json
```

- 格式：JSON（COOL Radio 官方站点维护的公开电台订阅列表，1600+ 个台）
- 特性：支持多线路切换、节目单（EPG）及定时自动更新
- 教程与订阅格式说明：<https://cooltv.top/support.html>

> **来源说明**：该订阅地址由 **COOL Radio 官方站点 cooltv.top** 自行维护并发布，
> 本仓库**仅收录引用**，不参与订阅内容的编写、维护与更新；订阅内容的合法性、准确性与
> 时效性以官方站点为准。收录日期 2026-12-18，来源为 COOL Radio 官方推广信息及官网验证。

## 导入方法

1. 安装 COOL Radio（App Store 或下方 APK 下载页）。
2. App 本身不内置电台源，**首次打开页面为空属正常现象**。
3. 进入电台订阅管理页面，选择添加订阅，粘贴上面的公开订阅地址，确认导入即可收听。
4. 也可手动添加单个电台流，或导入 JSON / M3U / PLS 等订阅列表。

## 下载

| 平台 | 渠道 |
| --- | --- |
| iOS | App Store（中国大陆及全球）<https://apps.apple.com/app/id6836145843>；TestFlight 公测 <https://testflight.apple.com/join/5ZWvtyyr> |
| Android / 安卓电视 / 电视盒子 | 下载页 <https://cooltv.top/app/>（APK 直链，见页面内按钮） |
| Mac / Windows | 下载页 <https://cooltv.top/app/>（dmg / exe） |

> 安卓安装提示：若提示"禁止安装未知应用"，按提示允许浏览器安装应用即可；
> 微信里打不开下载页时点右上角 ⋯ 选"在浏览器打开"。电视上可用 U 盘拷贝安装包安装。

## 核心特色

| 功能 | 说明 |
| --- | --- |
| 自由导入电台 | 单台添加或导入 JSON / M3U / PLS 订阅列表，多线路切换、EPG、定时自动更新 |
| 实时双语字幕 | 需 iOS 26+，电台直播与播客单集纯本地离线识别并实时翻译，支持中、英、日、韩、法、西 6 种语言 |
| 歌词与听歌识曲 | 音乐电台支持歌词显示与 ShazamKit 实时识曲 |
| 播客与离线下载 | RSS 订阅、OPML 批量导入、单集离线缓存 |
| 苹果生态适配 | iCloud 多端同步、CarPlay、Apple Watch、灵动岛、桌面小组件、Siri 语音点台 |

## 订阅格式（JSON）

顶层可以是对象（含 `stations` 或 `data` 数组），也可以直接是电台数组；
`stream_url`（或 `url`）支持用英文分号 `;` 分隔多条备用线路：

```json
{
  "epg": "https://example.com/epg.xml",
  "stations": [
    {
      "name": "示例音乐电台",
      "stream_url": "https://example.com/live1.m3u8;https://example.com/live2.mp3",
      "logo": "https://example.com/logo.png",
      "group": "音乐",
      "location": "北京",
      "tvg_id": "music-01",
      "hq": true
    }
  ]
}
```

自行维护 JSON 订阅源时，单个电台还支持进阶直连字段（纯端侧，无需自建中转服务器）：

- `epg` / `epg_url`：该电台专属 XMLTV / JSON 节目单地址，优先级高于订阅顶层 `epg`。
- `epg_api`：声明式直连官方节目单接口（JSON 或轻量 XML），URL 支持 `{date}`、`{date_ymd}`、`{weekday_num}` 等日期占位符。
- `now_playing`：声明式直连官方"正在播放"接口，获取实时歌名、歌手与封面。
- `replay_api` / `catchup_source`：单台回听接口地址或时移回看模板。

## 可达性验证记录（2026-12-18）

| 资源 | 结果 |
| --- | --- |
| `https://cooltv.top/support.html` | **HTTP 200**（教程页可正常访问） |
| `https://cooltv.top/app/`（下载页） | **HTTP 200**，页面含安卓 / Mac / Windows 下载入口 |
| `https://cooltv.top/app/latest.json` | **HTTP 200**，安卓当前版本 **1.0.3**（2026-11-14） |
| `https://cooltv.top/app/COOL-Radio-1.0.3-android.apk` | **HTTP 200**，`application/vnd.android.package-archive`，约 11.8 MB |
| `https://cooltv.top/radio_public.json` | 从本仓库维护环境（境外网络）访问返回 **HTTP 403** `{"ok":false,"error":"forbidden"}`，而教程页同源可访问——判断该订阅接口对来源网络有限制（疑似仅限中国大陆网络） |

- 结论：APK 与教程页均可达；导入订阅时请确保设备网络可直连 `cooltv.top`。
- 订阅本身由站点维护并定时更新，无需也不建议在仓库内复制其内容。
