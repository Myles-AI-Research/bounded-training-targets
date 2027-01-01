# 隐藏置换的有界训练目标

[English](README.md)

[阅读论文](paper.pdf) · [Lean 核验范围](FORMAL.md) · [在本目录复现结果](#reproduce-from-this-directory) · [许可条款](#attribution-and-licenses)

一个程序会在新数据到来之前重新安排行的顺序。与直接预测输出相比，用描述输入与输出之间关系的训练标签，能否让模型更好地学会这条规则？本项目把三个问题分开考察，即**预测器接收多少比特**、**编码器读取多少输入**，以及**训练好的网络实际上能做到什么**。

假设十行中有五个正号和五个负号。预测器知道置换，并收到关于输入的一个比特。若要预测归一化后的输出列，选取最优的那个比特后，与只看到该比特时相比，平方误差可以减少 **1/9**。改用另一种训练标签，减少量可以达到 **2/9**。具体做法是读取两个符号，发送它们是否相同，再把输出标签乘以第一个符号。预测器始终收不到第一个符号本身。把读取输入的次数也计入成本，就能看出这种方法多付出了什么代价。

理论假设输入列从所有正负号数量相等的列中均匀抽取，置换也均匀抽取，且二者相互独立。标签可以是由一对输入和输出计算得到的任意欧氏向量，要求对每一对输入和输出，其范数都不超过一。输入编码器和标签的计算过程都看不到置换本身。

* **定理 1 和定理 4。** 在比特预算相同时，优化标签相对于直接预测所能带来的改进，至多为某个普适常数除以行数。上述单比特例子可以推广到不小于六的所有偶数长度，说明这一量级无法再改进。有限长度下的比较结合了 Johnson 谱和逐行范数约束。借助平衡切片上的集中界，可以把两个最优值都与同一条有限长度曲线对应起来。二元率失真曲线和多项式递推都源自经典文献。
* **定理 7。** 当长度为不小于六的偶数时，若编码器自适应地读取 $r$ 行（总行数为 $n$），其中 $1 \le r < n$，则增益至多为 $r/(n-1)$。即使消息长度不受限制，这一界仍成立。直接发送原始观测值就能达到该界。

**学习实验。** 一个小型网络需要在另一种程序分布上学会这条规则。更新 1,200 次后，在留出的程序实例中，用完整输入和交叉熵训练的方法有 38.75% 的实例能把八个新列全部答对，无提示的乘积回归方法则为 33.94%。这些百分比是在同一组 600 个实例上取六个随机种子的平均值。改用同一学习率后，两种三比特方法的表现次序发生了逆转。理论不保证改善训练效果或语言模型表现。

## 仓库内容

* [英文稿件](paper.pdf)、[LaTeX 源文件](paper.tex)、[构建说明](BUILD.md)、[码率曲线图](curve.pdf)和[绘图程序](figure.py)。
* [有限规模核验](checks.py)和[预期输出](checks.txt)。六行的穷举核验使用整数计算。对置换矩阵的直接比较采用数值计算。
* [独立的对换核验](swap_check.py)和[预期输出](swap_check.txt)。它将每个对换作用于切片，以此重建投影算子。精确有理数计算覆盖从四到十二的各个偶数长度下的 600 个受限核，不使用多项式递推。四行的情形包括不发送消息时的例外。
* [Lean 核验清单](FORMAL.md)、[谱证明](Spectrum.lean)、[有限证书证明](Hints.lean)和[重放输出](lean.txt)。目前只完成了部分形式化。
* [实验](train.py)、[敏感性分析](sensitivity.py)、[指标](results.txt)和[独立审计](audit.py)。JSON Lines 文件保存每次运行的用时、指标、配置和错误示例。输入在本地生成，不需要语料库或训练好的权重。

<a id="reproduce-from-this-directory"></a>

## 在本目录复现结果

有限规模核验需要一个装有 NumPy 2.3.2 的 Python 环境。汇总和独立的对换核验只用 Python 标准库。请保持断言开启。审计和训练还需要 PyTorch 2.8.0（已在 CPU 上使用 Python 3.13.7 测试）。以下命令假定 shell 使用 UTF-8。核验脚本会先检查存档文件，再执行任何重建操作。

~~~sh
python -B verify.py
python -B report.py
python -B swap_check.py
python -B checks.py
python -B audit.py
~~~

最后一条命令会根据行特征重新解释程序，逐一对照输入核验所有已保存的失败示例，重新计算表 2，核验两套三比特码本，并穷举检查 15 维构造。浮点核验结果的末位可能因平台而略有差异。

核验 Lean 时，请使用 lean-toolchain 指定的版本以及 lakefile.toml 中精确指定的依赖。在包含这些文件的新 Lake 项目目录中，一次性安装依赖及其缓存。如果已有版本匹配的环境，请使用该环境的 lake env，并传入 verify.sh 的绝对路径。Bash 仅用于设置搜索路径和运行核验。

~~~sh
lake update
lake exe cache get
lake env bash verify.sh
~~~

脚本默认将编译器输出写入 build-hints。也可以用 lake env lean -j2 Spectrum.lean 或 lake env lean -j2 Hints.lean 单独检查各模块，不执行重放。参见[范围与假设](FORMAL.md)。

## 训练与测量

只做冒烟测试时，使用第一条命令。要复现全部 154 次测量，请按顺序执行其余命令，并保留存档数据。若要在单独的目录重新生成完整报告，请将 report.py 复制到该目录，再把三个新输出文件改成原来的文件名。

~~~sh
python -B train.py --stage check --steps 30 --cut 0 > smoke.jsonl
python -B train.py --stage tune > new-tune.jsonl
python -B train.py --stage test --tuned new-tune.jsonl > new-test.jsonl
python -B sensitivity.py > new-sensitivity.jsonl
~~~

敏感性分析沿用最初在开发阶段选定的配置。如果重新选择后配置有变，请先在同一学习率下核验所有实验组，再解释敏感性结果。要在原来的测试样本组上完整重跑一个拟合模型，请在本目录运行以下 Python 代码。

~~~python
from train import panel, held, run
x = run(713, "ce", .004, 1200, 32, panel(held, 600, 3701), 8.)
print(x["final"]["metrics"][0])
~~~

每次运行都包含 final 和 cut 两条记录。后者取训练前八秒内最后一次保存的、更新次数为 25 的倍数的结果。指标表按全部程序、含覆盖操作的程序和仅含置换的程序分行。每行依次给出平均来源识别准确率、首列路由完全正确率、八列路由全部正确率、平衡列的平均整列正确率、六个平衡列全对率、两个不平衡列全对率、八列全对率，以及所有列的预测路由相同的比例。示例索引从零开始。准备时间包括码本训练。生成时间包括运行合成数据解释器的时间。目标计算时间包括生成提示和求值目标函数。经过时间包括准备、生成、前向传播、损失计算、反向传播和优化器更新。墙钟时间还包括复制检查点和评估。除联合模型外，测试时计算出的映射会在八列间复用。计时受硬件和同时运行的其他任务影响。实验用内置矩阵乘法检验复合运算。现成的解释器已经能够解决这项任务。

## 构建论文

[LaTeX 源文件](paper.tex)使用 JMLR 官方预印本样式。PDF 是一份独立预印本。请在全新的项目副本中操作，将 Tectonic 加入 PATH，并使用 Python 3.11 或更高版本。曲线图已随附。

~~~sh
python -m pip install -r requirements.txt
python -B fetch_style.py
python -B build.py
python -B check_pdf.py
~~~

上游样式的指定版本、校验和及可选的绘图步骤见[构建详情](BUILD.md)。为使已有链接继续有效，仓库保留了[先前的 Typst 源文件](paper.typ)。与该源文件对应的 PDF、曲线图和构建步骤见 [v1.0.1 版本目录](https://github.com/Myles-AI-Research/bounded-training-targets/tree/v1.0.1)。

<a id="attribution-and-licenses"></a>

## 署名与许可

版本 1.0.2，2026 年十二月。本项目在推导、实现、核验和写作中获得了大量 AI 协助。引用时请注明 *How much can a training target reveal about a hidden permutation?*、版本 1.0.2 和[原始仓库](https://github.com/Myles-AI-Research/bounded-training-targets)。请保留适用的声明并说明所做的更改。稿件未列作者行。

* 仓库根目录中的原创 Python、Lean 和 shell 源码、可执行示例、lakefile.toml、lean-toolchain 和 Git 配置文件采用 [MIT 许可证](LICENSE)。请保留相应声明。
* 原创论文、LaTeX 与 Typst 稿件、图、文档、说明文字，以及在相关权利适用范围内的原创合成记录和报告，采用 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)。本项目不对事实性测量数据施加额外限制。
* 构建辅助程序、PDF 检查辅助程序和空白模板基于 AI4Math 预印本工具包。请保留其 [MIT 声明](STYLE-LICENSE)。JMLR 官方样式另从[指定版本的上游来源](BUILD.md)获取，保留其自身声明。
* 第三方出版物以链接形式提供。工具、工具消息、依赖项、字体和嵌入的字体子集仍适用各自条款。码率曲线图嵌入了 [Bitstream Vera](VERA-LICENSE.txt) 的一个子集。上一版请参阅 [Typst 资源声明](https://github.com/typst/typst-assets/blob/main/NOTICE)和 [Libertinus](https://github.com/alerque/libertinus)。这里不分发第三方工具链、数据集或权重。清单用于索引各文件的完整性信息。
