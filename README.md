<div align="center">

# 💬 WeChat · 鸿蒙版

**基于 HarmonyOS NEXT（ArkTS / ArkUI）仿写的微信客户端 —— 课程设计 · 学习项目**

[![HarmonyOS](https://img.shields.io/badge/HarmonyOS-NEXT-000000?style=flat-square&logo=harmonyos&logoColor=white)](https://www.harmonyos.com/)
[![ArkTS](https://img.shields.io/badge/Language-ArkTS-3178C6?style=flat-square)](https://developer.huawei.com/consumer/cn/arkts/)
[![IDE](https://img.shields.io/badge/IDE-DevEco%20Studio-0a59f7?style=flat-square)](https://developer.huawei.com/consumer/cn/deveco-studio/)

</div>

---

## ✨ 页面与功能

| 页面 | 源码位置 | 说明 |
|---|---|---|
| 登录 / 注册 | `pages/WeiChatLogin`、`pages/WeiChatRegister` | 账号登录与注册界面 |
| 主界面 | `pages/Index`、`pages/MainPage01` | 微信经典四栏：微信 / 通讯录 / 发现 / 我 |
| 聊天 | `pages/liaotian/ChatPage` | 单聊会话界面 |
| 朋友圈 | `pages/pyq` | 朋友圈信息流 |
| 二维码名片 | `pages/erweima/MyQrCodePage` | 个人二维码名片 |
| 搜索 | `pages/search/SearchPage` | 全局搜索 |
| 视频号 | `pages/VidioPage`、`pages/Play/Play` | 视频号列表与播放页 |

## 🛠 技术栈

- **HarmonyOS NEXT** + **ArkTS** 声明式 UI 开发
- DevEco Studio（hvigor 构建）
- 页面路由：`entry/src/main/resources/base/profile/main_pages.json`

## 🚀 运行

1. 用 **DevEco Studio** 打开项目根目录
2. 配置 HarmonyOS NEXT 模拟器或真机
3. 运行 `entry` 模块即可

## 📁 目录结构

```text
Wechat_Project/
├── AppScope/                 # 应用级配置与资源
├── entry/                    # 主模块
│   └── src/main/
│       ├── ets/pages/        # 各页面（登录/主界面/聊天/朋友圈/视频号…）
│       └── resources/        # 图片、字符串、路由配置
├── hvigor/                   # 构建工具配置
├── build-profile.json5       # 工程构建配置
└── oh-package.json5          # 依赖声明
```

## ⚠️ 说明

本项目为**个人学习 / 课程设计作品**，界面与交互参考微信，仅用于技术学习，与腾讯公司无关。数据均为本地模拟，不含真实服务端。
