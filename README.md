# BioInfo Wiki

面向中文读者的生物信息学知识库。内容覆盖生物学对象、计算模型、核心算法、分析流程和数据资源，帮助读者从问题出发理解方法，而不是只查某个工具的用法。

在线阅读：<https://holtwood-genomics.github.io/wiki-bioinfo/>

## 内容入口

| 入口 | 内容 |
|---|---|
| 导论 | 项目定位、学习路径和贡献方式 |
| 基础与数学 | 生物对象、抽象模型和算法基础 |
| 核心方法 | 索引、比对、组装和概率模型 |
| 组学应用 | RNA-seq、单细胞、表观组、长读长等方向 |
| 临床应用 | 变异检测、临床变异解释、结构生物信息学 |
| 数据与资源 | 参考基因组、注释、文件格式和数据库 |
| 附录 | 术语、参考资料和索引 |

如果第一次阅读，建议先看[导论](https://holtwood-genomics.github.io/wiki-bioinfo/intro/)，再按问题进入相应板块。

## 本地开发

技术栈是 Astro、Starlight、TypeScript 和 KaTeX。

```bash
npm install
npm run dev
```

常用检查：

```bash
npm run build        # 生产构建
npm run check        # 项目检查（含类型检查和构建）
npm run check:links  # 内部链接检查
```

## 贡献

欢迎修正错误、改善结构、修复链接或提出新页面建议。先读 [`CONTRIBUTING.md`](CONTRIBUTING.md)；写作规范和内容边界见站点内的[导论](https://holtwood-genomics.github.io/wiki-bioinfo/intro/)。

## 许可证

[MIT](LICENSE)。

## 相关项目

- [awesome-bioinfo-algorithms](https://github.com/holtwood-genomics/awesome-bioinfo-algorithms)：生物信息学算法列表
- [micos-2024](https://github.com/holtwood-genomics/micos-2024)：宏基因组分析流程
