# 隐私政策与 Google Play Data safety

本目录包含可离线预览、可上传 GitHub Pages 的静态 HTML，没有第三方字体、图片、JavaScript、统计或 Cookie 代码。

| 文件 | 用途 |
|---|---|
| `index.html` | 面向用户的中英双语隐私政策；公开政策 URL 指向这个文件 |
| `data-safety.html` | 开发者 Data safety 填报参考；不是已提交的 Google Play 声明，不作为政策 URL 使用 |

开发者与联系信息来自用户提供的参考文档：**M Kevin Liu / 154637026@qq.com**。应用名称为 **背诵助手 / Memorize**，Android 包名为 **com.ccc.memorize**。

政策文件日期暂为 **2026-12-18，版本 1.0**；如果首次公开生效日期不同，请在中英文正文和页头同步更新。
儿童隐私条款沿用参考文档的“不面向 13 岁以下儿童”；必须确认与本应用实际目标受众和 Play 声明一致，如面向儿童则重新评估策略。

## 本地预览

直接用浏览器打开 `index.html` 和 `data-safety.html`，或者在本目录运行：

```sh
python3 -m http.server 8080
```

打开 `http://localhost:8080/`。两个文件均内嵌样式，单独复制仍可显示。

## GitHub Pages 发布

### 独立隐私仓库

把 `index.html`（以及可选的开发者参考页）放在仓库根目录。到仓库 Settings → Pages，选择从分支发布及根目录。
公开政策地址通常为：

```text
https://YOUR-GITHUB-USER.github.io/YOUR-REPOSITORY/
```

### 使用本项目仓库的 docs 目录

将项目上传仓库，在 Pages 中选择分支与 `/docs`。当前文件位置对应：

```text
https://YOUR-GITHUB-USER.github.io/YOUR-REPOSITORY/privacy/
```

`YOUR-GITHUB-USER` 和 `YOUR-REPOSITORY` 是示例变量，需要替换成自己的值；不要把示例链接提交到商店。
部署方式不同（Actions 或自定义域名）时，按实际输出地址使用。

## 发布前必查

- 开发者名称、收件邮箱、应用名称、包名和生效日期准确。
- 儿童年龄声明与真实目标受众相符；正式 AdMob／UMP 配置完成。
- 最终 release 的数据流、依赖和权限仍与政策一致。模型下载、广告、系统备份和云端导出不能描述为“整个 App 完全离线”。
- 隐私政策 URL 是公开 HTTPS 页面，不需要登录，手机上可访问；不是 GitHub 源码页面。
- 设置页已提供“隐私政策”入口，离线读取打包的 `docs/privacy/index.html`，支持中英双语和应用深色模式；修改政策后需重新打包 App 才能更新离线版本。在 Play Console 和 AdMob 填入发布后的实际 HTTPS URL；当前尚未上传 GitHub。
- 打开 `data-safety.html`，核对 SDK 官方披露后手工完成 Console 表单。Google 官方网页在本次环境未成功抓取，页面已明确列出待复核项目。
- 用户没有 App 账户；本地数据删除、系统备份、第三方数据与支持邮件的删除范围应按页面分别理解。

## 维护

新增云 OCR、账户、同步、反馈上传、分析、崩溃上报、广告聚合、支付或权限时，应重新核对本政策和 Data safety。
默认无网页脚本；如果自行加入统计、表单、外部字体或追踪组件，需要同步更新托管页面的数据说明。
