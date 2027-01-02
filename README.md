# 先声

找到已经做过这件事的人。

线上体验：https://xiansheng-313076-9-1338128086.sh.run.tcloudbase.com/

## 这是什么

你在纠结要不要做一件事，比如读研、转行、转专业，但不知道该去找谁聊。先声会从知乎公开内容里找真的做过这件事的人，你不用先想好目标是谁，只要把处境写清楚就行。找不到匹配的人，它会老实说找不到，不会硬凑几个不相关的答主充数。

选中一个候选人后，先声会基于他真实写过的内容生成一段开场白，会提到他具体写了什么、和你的处境哪里重叠，不是"你好想请教一下"那种模板句子。生成完自己复制去发私信，知乎开放平台没有代发私信的接口，这一步没法自动化。

知乎黑客松 2026·校园新锐季参赛作品，赛道：灵魂匹配局。

## 核心流程

1. 描述正在纠结的处境
2. 调用知乎搜索接口，在真实公开内容里寻找已经做过这件事的人
3. 没有匹配结果时展示原因，不编造候选人
4. 选中一个候选人
5. 基于其真实内容调用知乎直答接口生成定制开场白
6. 复制开场白，自己去发私信

可选接入知乎 OAuth 登录：登录后用你关注的人做加权排序，不登录也能用完整的核心流程。

## 技术栈

- Next.js 16（App Router）+ TypeScript + Tailwind v4
- API Routes 当薄后端，没有额外的服务端框架
- 部署在腾讯云 CloudBase 云托管，push 到 main 自动构建发布
- 直接调用知乎开放平台官方接口（知乎搜索 + 直答 Agent），生成提示词明确要求只能引用真实传入内容

## 本地运行

```bash
npm install
npm run dev      # http://localhost:3000
npm test         # 全部走 mock，零网络请求
npm run lint
npx tsc --noEmit
```

需要在 `.env.local` 里配置知乎开放平台的 `ZHIHU_ACCESS_SECRET`、`ZHIHU_OAUTH_APP_ID`、`ZHIHU_OAUTH_APP_KEY`、`ZHIHU_OAUTH_REDIRECT_URI` 等环境变量（不在仓库里，需自行在 developer.zhihu.com 申请）。


<!-- COMPLIANCE:SCOPE-AND-DISCLAIMER:START -->
## Scope, Safety Risks & Disclaimer

### Intended Scope
This project is provided free of charge as an open-source technical utility and demonstration tool for lawful developer workflows, personal productivity, and educational research.

### Safety Risks & Known Limitations
- **Third-Party Terms & Rate Limits**: When interacting with external websites, browsers, or APIs, users must comply with target platforms' Terms of Service, `robots.txt`, authentication rules, and rate limits. Do not use this tool for unauthorized scraping, bypassing access controls, or automated abuse/spam.
- **Privacy, Copyright & Generated Content**: Users are responsible for ensuring lawful authorization before processing personal data, copyrighted materials, or third-party media. AI-generated text, images, audio, or video may contain inaccuracies or inadvertent likeness/copyright issues and must be reviewed and labeled as required by applicable law.
- **Browser & Local Permissions**: Review all requested browser permissions, API scopes, and local storage behaviors before installing or modifying this software.

### Open-Source Liability Disclaimer
This software is provided **"AS IS"** under its open-source license without warranty of any kind. Downstream users and operators bear sole and independent responsibility for data-protection compliance (e.g., PIPL/GDPR), intellectual property rights, platform rules, and any consequences arising from deployment or content distribution. Unlawful or unauthorized use is strictly prohibited.

---

## 功能边界、安全风险与免责声明

### 功能与适用边界
本项目为免费开源的技术工具与示例实现，仅限用于合法合规的研发学习、个人效率提升及经授权的自动化场景。

### 安全风险与已知局限
- **第三方平台条款与访问合规**：对接外部网站、浏览器或第三方接口时，使用者须遵守目标站点的服务条款（ToS）、`robots.txt` 与频率限制，严禁用于未经授权的数据抓取、绕过访问控制或批量滥用。
- **隐私、版权与生成内容责任**：处理个人信息、受版权保护素材或第三方媒体前，须自行取得合法授权；AI 生成的文本、图像或音视频可能存在失真、侵权或合规标识缺失，对外发布前须人工审核。
- **权限与数据留存**：安装或二次开发浏览器扩展与数据工具前，请自行审查所需权限范围及本地凭据存储方式。

### 开源免责声明
本项目依据开源协议按**现状（AS IS）**免费提供，不附带任何明示或默示担保。使用者及下游运营方独立承担数据隐私合规（如《个人信息保护法》/GDPR）、知识产权及平台规则责任；严禁将本项目用于任何违法违规或未授权用途。
<!-- COMPLIANCE:SCOPE-AND-DISCLAIMER:END -->
