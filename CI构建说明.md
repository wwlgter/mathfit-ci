# 构建说明（GitHub Actions 云端构建）

不用装 DevEco Studio，推代码就出包。

## 一次性准备

1. Fork 或直接用本仓库（Actions 默认开启）。
2. 不需要任何 Secret：**本仓库故意不放调试证书**，CI 只产出未签名 `.app`。
   想自己签名出 `.hap` 给自己手表装，见下面「自己签名」。

## 每次构建

推一次代码（或 Actions 页点 **Run workflow**），约 5–8 分钟，产物在运行页的 **Artifacts**：

```
dist/
  unsigned/mathfit_rect.app      ← 方表，未签名（对外分发用）
  unsigned/mathfit_circle.app    ← 圆表，未签名
  *.app                          ← 同上，平铺一份（未放证书时）
```

有 Artifacts 下载记录说明编译通过；编译日志里 `hvigorw assembleApp` 出现 `BUILD SUCCESSFUL` 即成功。

## 流水线做了什么

| 步骤 | 作用 |
| --- | --- |
| `ErBWs/setup-ohos@v2`（CLT 6.1.1.280） | 装 HarmonyOS 命令行工具链（版本别随手升，与 `modelVersion 6.1.1` 对应） |
| `ohpm install --all` | 装依赖 |
| `hvigorw assembleApp --mode project` | 编译双 Module（`entry_rect` 方表 + `entry_circle` 圆表） |
| `scripts/clean_config_in_app.py` | 修 Lite Wearable 的 config.json 结构，否则手表不认 |
| `tools/split_app.py` | 把双 Module 的 `.app` 拆成两个单 HAP 的 `.app` |
| `tools/sign/sign-app-to-hap.js` | **仅当 `certs/app.p7b` 存在**时签名；本仓库没有，所以跳过 |

## 自己签名（想让自己的手表直接装）

1. AGC 控制台建应用（包名 `com.mathpk.watch`），用仓库里的 `certs/default.csr` 签发调试证书，下载 `.p7b`。
2. 在 AGC 里把你手表的 UDID 加进调试设备列表（每账号每年 100 台）。
3. 把 `.p7b` 放成 `certs/app.p7b`，推上去，CI 会额外产出 `dist/mathfit_rect.hap` / `dist/mathfit_circle.hap`。
4. 用 `hdc install` 装到手表。

⚠ 这个 `.hap` 只能装进 UDID 在证书里的设备，**不要发给别人**。

## 改题库

题库在 `entry_rect/src/main/resources/rawfile/shards/`（两个 Module 各一份，内容相同），
`manifest.json` 记录总分片数，`q*.json` 每片 30 题。改完记得两个 Module 一起改，否则方表/圆表题量不一致。
