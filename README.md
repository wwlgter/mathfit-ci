# 数学刷题 · 华为手表 Lite Wearable

> **装不上？把这个链接整段丢给你的 AI 助手**，它会照着《安装指南》一步一步带你装好：
> https://github.com/wwlgter/mathfit-ci/blob/main/安装指南.md
>
> 直接发给 AI 的原文：「按这个指南帮我把「数学刷题」装到我的华为手表上 —— https://github.com/wwlgter/mathfit-ci/blob/main/安装指南.md」

离线题库 · 1000 道高考数学风格选择题 · 答完一题立刻出解析 · 错题可回顾 · 表冠操作 · 零权限零联网

适配 **HUAWEI WATCH FIT 3 / FIT 4**（方屏 408×480）与 **GT 系列**（圆屏）。

---

## 下载

| 用途 | 文件 |
| --- | --- |
| 方表（FIT 3 / FIT 4） | [`dist-unsigned/mathfit_rect_unsigned.app`](https://github.com/wwlgter/mathfit-ci/blob/main/dist-unsigned/mathfit_rect_unsigned.app) |
| 圆表（GT 系列） | [`dist-unsigned/mathfit_circle_unsigned.app`](https://github.com/wwlgter/mathfit-ci/blob/main/dist-unsigned/mathfit_circle_unsigned.app) |
| 安装工具 | 腕连手表助手（<https://wanlian.fit>）/ 小白调试助手 / HOKIT，任选其一 |

> 下载的是**未签名 `.app`**。华为应用必须签名，而签名与手表的 UDID 绑定，作者签好的包只能装作者自己的表；用上面的工具按你的手表现场重签一次即可。
>
> Release 页还有 `.zip` 版（GitHub Release 不接受 `.app` 后缀），内容和 `.app` 完全一样，下载后解压出 `.app` 再用。

## 功能

| 功能 | 说明 |
| --- | --- |
| 三科混排 | 代数 50% / 几何 30% / 概率统计 20%，每局自动配比 |
| 即时解析 | 选完选项立刻判定对错并给出解题步骤，不用等整局结束 |
| 错题回顾 | 一局结束后可逐题回看错题与解析 |
| 每局题数 | 设置里可选 10 / 15 / 20 题，记住选择 |
| 表冠操作 | 转表冠切换选项，点屏幕作答 |
| PK 比分 | 结算页把本轮成绩和「数学 AI」比一场，胜 / 平 / 惜败 |
| 纯离线 | 题库打包在应用内，不联网、不申请权限、不收集数据 |

## 关于题库

1000 道题按高考数学考纲与真题风格编写，覆盖集合与逻辑、不等式、函数、三角、数列、导数、立体几何、解析几何、向量、概率统计等模块。**不是历年真题原文照搬**，是同一考点的等价命题；为适配手表小屏，全部题目不依赖图形和表格。

## 别人能不能装

能，但**不能直接装作者签好的 hap**。原因很简单：华为调试证书里写的是一台手表的 UDID，签好的包换台表就装不上。所以对外发的是未签名 `.app`，由腕连这类工具按每台手表的 UDID 现场重签。具体走法见[《安装指南》](安装指南.md)。

## 自己构建

见 [`CI构建说明.md`](CI构建说明.md)。推一次代码，GitHub Actions 自动出未签名包。

## 许可

代码 MIT。题库为作者与 AI 协作编写，供学习使用。
