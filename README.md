# DNA 纳米技术与 DNA 折纸：可编程分子自组装（Seeman–Rothemund–Shih）

- 日期 / date: 2026-12-09 01:10 (Asia/Shanghai)
- 学科 / field: Chemistry（化学）
- 状态 / status: Open — 形式化表述，未证明 / formal statement, NOT proved

## 研究背景

DNA 通常被视为遗传信息载体；DNA 纳米技术（DNA nanotechnology）把双链互补碱基配对（A–T、G–C）的序列特异性当作一种可编程的分子工程语言，用单链与短寡核苷酸"订书钉链"（staple strands）自组装出设计好的二维、三维纳米结构与纳米机械装置。它属于化学与纳米科学交叉方向：核心问题是如何通过序列设计与链间杂交，把分子砖块组织成具有确定几何形状、可寻址排布其他分子的结构。

**里程碑论文**：

- Nadrian C. Seeman，"Nucleic acid junctions and lattices"，*Journal of Theoretical Biology* 99(2):237–247，1982 年 11 月，DOI 10.1016/0022-5193(82)90002-9。论文设想把分支 DNA 接头通过黏性末端互补组装成二维/三维有序晶格，奠定把 DNA 用作非生物可编程材料的思想基础。
- Bernard Yurke、Andrew J. Turberfield、Allen P. Mills Jr.、Friedrich C. Simmel、Jennifer L. Neumann，"A DNA-fuelled molecular machine made of DNA"，*Nature* 406:605–608，2000 年，DOI 10.1038/35020524。以链置换（strand displacement）驱动的 DNA 镊子，可被"燃料链"反复开合，是 DNA 纳米机械的早期代表。
- Paul W. K. Rothemund，"Folding DNA to create nanoscale shapes and patterns"，*Nature* 440:297–302，2006 年 3 月 16 日，DOI 10.1038/nature04586。DNA 折纸（DNA origami）方法：用一条约 7 千碱基（7 kb）的单链支架（scaffold）配合 200 余条短寡核苷酸订书钉链，一步自组装成约 100 nm 直径、空间分辨率约 6 nm 的任意二维形状（方块、圆盘、五角星、笑脸等），并可在表面编程文字与图案、进一步组装成扩展晶格与三角形六聚体（约 30 兆道尔顿分子复合物）。
- William M. Shih、Joel D. Quispe、Gerald F. Joyce，"A 1.7-kilobase single-stranded DNA that folds into a nanoscale octahedron"，*Nature* 427:618–621，2004 年，DOI 10.1038/nature02307。
- Shawn M. Douglas、Hendrik Dietz、Tim Liedl、Björn Högberg、Franziska Graf、William M. Shih，"Self-assembly of DNA into nanoscale three-dimensional shapes"，*Nature* 459:414–418，2009 年，DOI 10.1038/nature08016；Hendrik Dietz、Shawn M. Douglas、William M. Shih，"Folding DNA into twisted and curved nanoscale shapes"，*Science* 325(5941):725–730，2009 年，DOI 10.1126/science.1174251。把折纸从二维扩展到三维，并实现扭曲与弯曲的纳米形状。
- Shawn M. Douglas、Ido Bachelet、George M. Church，"A Logic-Gated Nanorobot for Targeted Transport of Molecular Payloads"，*Science* 335(6070):831–834，2012 年 2 月 17 日，DOI 10.1126/science.1214081。以适体编码逻辑门控制的 DNA 折纸纳米机器人（六角桶，约 35×35×45 nm；7308 碱基 M13mp18 来源支架、196 条订书钉链），可识别细胞表面蛋白并条件性开启、释放抗体片段等载荷。

**核心研究者**：

- **Nadrian C. "Ned" Seeman**：1945 年 12 月 16 日生于芝加哥，2021 年 11 月 16 日逝世；芝加哥大学学士（1966），匹兹堡大学晶体学/生物化学博士（1970），MIT 博士后（随 Alexander Rich）；先后任职 SUNY Albany，1988 年起入纽约大学化学系。他被公认为 DNA 纳米技术的开创者：1991 年组装出首个三维 DNA 立方体，2009 年实现设计的三维 DNA 晶体；1995 年获 Feynman 纳米技术奖，2010 年与 Donald Eigler 共享 Kavli 纳米科学奖。
- **Paul W. K. Rothemund**：加州理工学院（Caltech），DNA 折纸方法的发明人。
- **William M. Shih**：哈佛大学 Wyss 生物启发工程研究所 / 丹娜-法伯癌症研究所，三维 DNA 折纸与 DNA 纳米结构方向代表学者。
- **Hendrik Dietz**：慕尼黑工业大学，扭曲/弯曲三维 DNA 结构与 DNA 组装体方向代表学者。
- **Shawn M. Douglas、George M. Church、Ido Bachelet**：哈佛 Wyss 研究所团队，逻辑门控 DNA 纳米机器人。
- **Bernard Yurke**：原贝尔实验室/朗讯，DNA 镊子与链置换分子机械方向代表学者。

**应用场景与制备工艺**：DNA 折纸的支架多取自 M13mp18 噬菌体来源的单链 DNA（约 7308 核苷酸），订书钉链为化学合成寡核苷酸；设计借助 caDNAno 等计算机辅助设计工具，混合后经快速升温—缓慢冷却的一炉退火（one-pot annealing）完成自组装；产物以透射电镜（TEM）、电镜断层成像等表征。潜在应用包括可编程纳米药物与靶向递送载体、金属纳米颗粒/蛋白质的模板化定点排布、纳米光子学与等离子体结构、DNA 计算与纳米机械装置，以及辅助生物大分子结晶的定向排布工具。

截至本轮调研，DNA 纳米技术与 DNA 折纸这一方向本身尚未获得诺贝尔化学奖。

## 待解命题

本仓库记录的开放目标不是复述既有自组装结果，而是把"序列设计—链杂交—几何结构—可寻址排布"链条中的设计与可组装性关系形式化为待核验命题：

1. **序列—结构可组装性**：给定目标三维形状与支架/订书钉链序列设计，在退火热力学与链置换动力学约束下，结构能否以足够产率折叠成目标构象；可形式化的开放问题是：序列互补、 staple 排布与目标几何之间满足何种条件时，目标构型在自由能上稳定且可去杂折叠。
2. **可寻址排布与功能集成**：在已折叠结构上，其他分子（纳米颗粒、蛋白、染料、载荷）按设计位点定点附着的位置精度与正交可寻址性；可形式化的开放问题是：多组分共组装的位点特异性、正交性与结构保持边界。

仓库内 Topic.lean 仅以 stub 形式记录上述命题，证明目标以 sorry 标记，未完成证明。

## 预期贡献

- 理论层面：把碱基互补、链杂交与自组装热力学还原为可分析的序列—几何映射，为可编程分子自组装的设计规则与产率/稳定性极限提供形式化基础。
- 应用层面：DNA 纳米结构服务于靶向药物与载荷递送、纳米颗粒与蛋白质阵列模板化排布、纳米光子器件、DNA 计算与纳米机械等实践方向；相关结构可作为多组分纳米工程的可寻址平台。
- 形式化层面：若后续在 Lean 4 / Mathlib 中对可组装性条件、或多组分共组装的位点特异性与正交性给出严格陈述与证明，可作为可编程分子自组装命题形式化的示范案例。

## 局限与风险

- 选题性质：「有望获奖」是基于公开研究热度、引文影响力与既有里程碑（2010 Kavli 纳米科学奖、高被引里程碑论文等）的判断，不构成获奖预测，也不代表本仓库拥有原创科研成果。
- 年代与授奖惯例：DNA 纳米技术发端于 1980 年代初，折纸方法成熟于 2006 年；诺贝尔化学奖对跨学科纳米结构方向的授奖归属存在不确定性。开创者 Seeman 已于 2021 年逝世，诺贝尔奖惯例上不追授逝者，在世贡献者（Rothemund、Shih、Dietz 等）之间的归属与并列组合难以预判。
- 证据边界：多数生物医学与器件应用仍处于概念验证或原型阶段；DNA 结构在生理介质中的稳定性、核酸酶降解、规模化合成成本与产率、大尺寸三维组装的缺陷控制仍是开放难点。本课题记录的是研究主线与待核验命题，不对任何具体递送疗效或器件性能作实证断言。
- 重叠与避让：2020 年 Charpentier/Doudna（基因组编辑）、2016 年 Feringa/Stoddart/Tour（合成分子机器）、2022 年 Bertozzi/Meldal/Sharpless（点击化学与生物正交化学）、2021 年 List/MacMillan（不对称有机催化）均已获奖，本课题不将其列为候选；本课题聚焦 DNA 作为可编程结构材料的自组装化学，与已覆盖的合成基因电路、NGS DNA 测序、PROTAC 降解等方向在原理上相区别。
- 工具链边界：云端运行环境未安装 Lean 工具链与 Mathlib 缓存，不保证 lake build 通过；Topic.lean 中的 sorry 不代表已完成证明。

## 关键资料 References

1. Seeman, N. C., "Nucleic acid junctions and lattices", *J. Theor. Biol.* 99(2):237–247 (1982), DOI 10.1016/0022-5193(82)90002-9（DNA 分支接头与晶格自组装设想）。 — https://www.sciencedirect.com/science/article/pii/0022519382900029
2. Rothemund, P. W. K., "Folding DNA to create nanoscale shapes and patterns", *Nature* 440:297–302 (2006), DOI 10.1038/nature04586（DNA 折纸；7 kb 支架 + 200 余订书钉链；约 100 nm、6 nm 分辨率）。 — https://www.nature.com/articles/nature04586
3. Yurke, B.; Turberfield, A. J.; Mills, A. P. Jr.; Simmel, F. C.; Neumann, J. L., "A DNA-fuelled molecular machine made of DNA", *Nature* 406:605–608 (2000), DOI 10.1038/35020524（链置换驱动 DNA 镊子）。 — https://www.nature.com/articles/35020524
4. Douglas, S. M.; Dietz, H.; Liedl, T.; Högberg, B.; Graf, F.; Shih, W. M., "Self-assembly of DNA into nanoscale three-dimensional shapes", *Nature* 459:414–418 (2009), DOI 10.1038/nature08016（三维 DNA 折纸）。 — https://www.nature.com/articles/nature08016
5. Dietz, H.; Douglas, S. M.; Shih, W. M., "Folding DNA into twisted and curved nanoscale shapes", *Science* 325:725–730 (2009), DOI 10.1126/science.1174251。 — https://www.science.org/doi/10.1126/science.1174251
6. Douglas, S. M.; Bachelet, I.; Church, G. M., "A Logic-Gated Nanorobot for Targeted Transport of Molecular Payloads", *Science* 335:831–834 (2012), DOI 10.1126/science.1214081（适体逻辑门控 DNA 折纸纳米机器人；7308 nt M13mp18 支架、196 订书钉链）。 — https://www.science.org/doi/10.1126/science.1214081
7. The Kavli Prize 2010, Nanoscience: Nadrian Seeman 与 Donald Eigler（表彰在纳米尺度操控物质的前所未有的方法；Seeman 发明 DNA 纳米技术）。 — https://www.kavliprize.org/prizes/nanoscience/2010
8. NYU Chemistry: "NYU Chemistry Remembers Ned Seeman 1945–2021"（生平、教育经历、DNA 立方体/截角八面体/Borromean 环/DNA 行走器与装配线、2009 三维 DNA 晶体）。 — https://as.nyu.edu/chemistry/news/fall-2021/nyu-chemistry-remembers-ned-seeman-1945-2021.html
9. Nature 讣告: "Ned Seeman (1945–2021)", *Nature* (2021)（首个认识到 DNA 可用于设计可编程纳米结构与纳米机器，把化学变为信息科学）。 — https://www.nature.com/articles/d41586-021-03709-7

## 仓库结构

- README.md：中文摘要（本文件）。
- README.en.md：英文摘要，与中文章节逐条对齐。
- Topic.lean：Lean 4 开放命题 stub（namespace NobelDaily；candidateStatement 与 theorem candidate，sorry 为开放目标）。
- lakefile.toml：Lake 项目配置，defaultTargets 与 lean_lib 名为 NobelDaily。
- lean-toolchain：固定工具链版本 leanprover/lean4:v4.37.0-rc1。
- .gitignore：忽略 .lake 构建目录、olean/ilean 中间文件与 lake-manifest.json。
- CHANGELOG.md：版本变更记录（中英双语）。

## 许可 / License

本仓库代码与文档采用 Apache-2.0 许可；References 节所列著作与论文版权归原作者与出版方所有。
