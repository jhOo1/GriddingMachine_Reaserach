# GriddingMachine 论文

《面向地球系统模式的全球网格数据库：GriddingMachine框架更新与应用》

主稿对应 [Overleaf 原项目](https://www.overleaf.com/project/6ad187c7099334b21a9823a4) 第 2328 版（北京时间 2026 年 12 月 24 日 19:34）。主文件、引用的子文件和 4 张配图均取自该版本。批注和修订历史保留在原项目中，离线包仅供备份和编译。后续请在原项目中逐处修改，保留原有批注。

## 离线编译

在本目录运行 latexmk -pdf main.tex，或使用 pdfLaTeX 编译至交叉引用稳定。模板使用 chinese.cls 和 CJK 中文字体，参考文献由 thebibliography 环境排版。此次编译得到 36 页，正文包含 4 张图、4 张表及 17 条参考文献。

- 图 1 为 gm-framework.pdf。矢量图标许可见 gm-icons-license.txt。
- 图 2 由 gm-visual.tex 引用 gm-interface.pdf。表 2 由 gm-tags.tex 排版。
- 图 3 和图 4 分别使用 figures/Figure2.png 和 figures/Figure3.png。离线包只包含正文引用的图片，以免旧图片在 Windows 上因大小写相同而覆盖新版。

## 本地阅读稿

论文目录中，GriddingMachine论文初稿_v0.3.md 和 GriddingMachine论文初稿_v0.3_语言优化版.docx 沿用原文件名，内容对应第 2328 版。GriddingMachine_逐句修订稿.pdf 由本版主稿编译。

补充材料单独维护。GriddingMachine论文补充材料.docx 由同名 Markdown 稿生成。source_manifest.json 分别记录在线主稿、阅读稿和本地补充材料的 SHA-256 校验值，文本统一按 LF 换行计算。
