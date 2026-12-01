# 贡献指南

感谢你对 chuanqi-tuya-1.0（Wen Yifan Portfolio）项目的关注！本项目是基于 Next.js（TypeScript）的静态作品集网站，以下是参与贡献的基本流程。

## 环境准备

```bash
npm install
npm run dev
```

本地开发服务器启动后，浏览器打开 `http://localhost:3000` 即可预览。

## 构建验证

提交 PR 前，请确认构建流程可以正常跑通：

```bash
npm run build
```

> ⚠️ 请使用 `npm run build`，不要用 `npx next build` 替代——后者会跳过项目自带的图片预处理和静态导出修复步骤。

本项目使用静态导出（`output: "export"`），产物目录是 `out`，不使用 `next start`。可用以下方式本地验证产物：

```bash
python -m http.server 4173 --directory out
```

然后打开 `http://localhost:4173/synthesis/` 核对作品集页面是否正常渲染。

## 提交前自查清单

- [ ] `npm install` 后依赖安装无报错
- [ ] `npm run dev` 本地预览页面正常，无控制台报错
- [ ] `npm run build` 构建成功，`out` 目录产物完整（包含 `_next`、`portfolio-assets`、`portfolio-optimized` 等）
- [ ] 如涉及动效/性能相关改动，请同步更新 `docs/motion-performance.md` 中的验证记录
- [ ] 改动范围内没有引入无关文件或临时调试代码

## 代码规范

项目目前未在仓库中声明统一的 lint/格式化配置说明，建议：

- 遵循现有代码的 TypeScript/Next.js 组件风格和文件组织方式；
- 变量、组件命名保持与现有代码一致的风格；
- 新增依赖前请评估是否必要，避免引入体积过大或与静态导出不兼容的包。

## 如何提 Issue / PR

1. 提 Issue 前请先搜索是否已有类似问题。
2. 提交 Issue 时请说明：复现步骤、期望行为、实际行为、运行环境（Node.js 版本、操作系统）。
3. 提交 PR 前请确保已完成上面的自查清单，并在 PR 描述中说明改动内容和验证方式。
4. 保持单个 PR 聚焦一个改动点，便于审阅。
