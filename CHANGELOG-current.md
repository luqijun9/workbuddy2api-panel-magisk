**本模块 26.12.04_1**　发布于 14:44 UTC+8

**上游 2026.12.3.2246 的改动**

* feat(pool): 延迟感知选号 —— TTFB EWMA 以乘性因子进入权重
* fix(server): DeepSeek v4.1 全池额度限流后再降级 v4
* feat: 添加 Windows 托盘菜单并统一用户数据目录
* feat(ratelimit): 按账号模型配额预过滤并支持 6004 先换号/先换模型
* feat(panel): 重构模型限流页的全局模式、额度视图与预览
