## [LLM4AD Next 上新｜远程评估网关：让手机参与算法演化](https://mp.weixin.qq.com/s/dJ6JbxhoV1kOR9nO539umg)

模型修改了一段手机图形代码并成功编译，画面是否仍然清晰、在目标手机上是否真的更快，仍要放回真机验证。LLM4AD Next 新增**远程评估网关**，把用户自己的 Android 手机接入算法演化：平台生成候选代码，运行在本地 PC 上的常驻网关负责编译、通过 ADB 部署并收集画面与计时，再把分数、诊断和附件返回平台。文章以 Filament v1.75.0 的移动端 EASU 超分程序为例，先用 FLIP 比较候选与原生参考图的平均误差和最差帧误差，再以原版/候选交替的四组配对测速、120 帧 GPU 耗时的中位数衡量性能；在标准或宽松画质门槛下，一份候选在一加 Ace 5 至尊版上取得 **17.08%** 的 GPU 整帧耗时改善，两个场景的 FLIP 平均误差和最差帧误差均低于原版，案例也在 Google Pixel 8 上通过 USB 验证。用户可通过一条 CLI 命令和 Docker 启动网关，手机无需 root；网页发起演化、本地保留评估脚本与数据的模式，以及协助 Codex / Claude Code 生成可导入 ZIP 项目包的 cloud-package Skill 也已提供。

<img width="600" height="400" src="https://github.com/user-attachments/assets/8763b46f-24f2-453b-8744-774592afee4c" />


- **发布时间**: 2026年12月21日
- **来源**: 学习优化和基础模型


## [AutoResearch Loop：一台机器做研究，另一台机器当裁判](https://mp.weixin.qq.com/s/6-ch3zKJkRmxDCxVcelR1A)

做出来的研究到底好不好，谁说了算？AutoResearch Loop 是我们在 OpenLoopX 上线的自动科研新引擎，核心做法是把"做研究"和"判好坏"拆到两台互相看不见的机器上：Worker 负责提想法、写代码、跑实验并交付成果；Validator 维护一套 Worker 看不到、并随 Worker 能力提升不断扩充的隐藏测试集。Worker 每提交一次，Validator 就派审计智能体做作弊检查、按说明重跑现有测试、派生新测试和反馈泄漏检查，反馈只讲问题、不泄题；测试集只能加不能改，指标一律由脚本与 rubric 判定，任务在提交次数用完时结束。在 MLE-bench-Lite 的 11 个 Kaggle 竞赛任务上，AutoResearch Loop 有 7 个达到人类金牌水平，金牌率 **63.6%**（参与比较的 8 种方法中最高），平均排名 **2.82** 同样最好，其余 4 个任务中与金牌线最接近的差距仅 **0.11%**；在 FrontierScience 上，17 次迭代提交中综合得分由 **29.6%** 最高提升至 **56.3%**。目前已在 OpenLoopX 平台免费开放试用。

<img width="600" height="400" src="https://github.com/user-attachments/assets/4affecca-1eb1-45fb-a2ea-9d7e57083ea5" />


- **发布时间**: 2026年11月20日
- **来源**: 学习优化和基础模型

---

## [LLM4AD_Next 上新：自动科研 + AI自主迭代进化算法，LLM4AD_Next 接入 AutoResearchClaw](https://mp.weixin.qq.com/s/Tst1gqtVdrwtLId5NPWAFg)

我们把 LLM4AD_Next 接入了流行的开源自动科研系统 **AutoResearchClaw**（arXiv:2605.20025，star 数 14.5k）。AutoResearchClaw 输入一个科研想法即可自动完成文献检索、实验设计、代码编写、结果分析和论文生成（共 23 个阶段），但"能跑通"不等于"已经做得够好"——自动生成的算法往往还有明显改进空间。为此，在代码定稿前（第 13 步），LLM4AD_Next 会针对每个核心算法在 `EVOLVE_START/END` 标记范围内单独迭代演进，生成多个改进版本并用原实验的评测程序逐一验证：只有成绩确实更好的版本才替换原算法，没变好就保持原样并记录原因，结论写入 `stage-13/llm4ad_comparison.json` 供论文核对。在两类实验中，`cma_es` 平均改善 **49.18%**（修正了边界处理中"学的点"与"测的点"不一致的问题），两个排序算法 `ranknet_lite`、`listmle_lite` 分别改善 **3.66%** 和 **0.46%**；评测程序和数据全程不变，分数变化只能来自算法改进本身。

<img width="600" height="400" src="https://github.com/user-attachments/assets/c65e75c5-e34f-4b5c-a255-00db4ab35c44" />


- **发布时间**: 2026年9月21日
- **来源**: 学习优化和基础模型

---


## [LLM4AD_Next上新：算法设计 Skill，用通用 Agent 快速复现各类算法设计框架](https://mp.weixin.qq.com/s/A_Du1SN1tLRJ3WEi6BA5_w?scene=1)

会写代码不等于会设计算法：前者是在给定思路后把它实现出来，后者是从一片空白中想清楚该用什么思路求解。本篇推文中，我们把 EoH、FunSearch、ReEvo、MEoH、MOEA/D 等方法背后的设计方法论从各自的框架中抽出，提炼为可按需加载的**算法设计 Skill**——一份 Skill 讲清"核心机制是什么、什么设定下最有效、流程怎么走、最容易踩什么坑、什么迹象说明在收敛"，让 coding agent 自主选择、组合并执行合适的思路，而不必被绑定在单一方法的运行循环里。在 TSP 与 Bi-TSP 上的验证显示：方法被 agent 吸收为能力后，单目标 TSP 上三种方法均优于原生框架（FunSearch 提升约 **5.6%**），且**仅用约 20 次评估即超过原生框架跑满 500 次评估的结果**，评估次数少一个数量级以上；Bi-TSP 上 hypervolume 全面提升且标准差更小。由于评估才是自动算法设计真正昂贵的环节，这一差距意味着方法在评估预算受限的真实场景中变得高度可行。我们也希望由此走向一个开放的**算法设计 Hub**，让论文方法、专家经验与经典策略成为可积累、可传播、可复用的资产。

<img src="https://github.com/user-attachments/assets/79e3c13b-4f50-487e-b0c5-6b27bb3f0ecb" width="600" height="auto" />


- **发布时间**: 2026年9月10日
- **来源**: 学习优化和基础模型

---


## [LLM4AD_Next 上新：Diverse Island GA 框架，让算法从记忆中学会"分工"与"复盘"](https://mp.weixin.qq.com/s/cs-TWWLI1WYDx9agwSbT8g)

LLM4AD_Next 上线 **Diverse Island GA** 框架，让搜索同时在两条线上进化：一是"分工"——把多座岛屿长期分成利用、修正、探索三种性格，避免所有分支挤向同一局部最优；二是"复盘"——把搜索中证实有效或失败的经验整理成任务 / 项目 / 全局三层记忆，避免一次次重新发现同样的方向。我们把它放到 9 道数学基准（圆装填、矩形装填、六边形装填、距离比、不确定性不等式、自相关、最小重叠、Heilbronn 三角形等）上从零搜索，其中 **采用我们的框架从零设计得到的算法产生的结果领先 Google AlphaEvolve 与 Baidu LoongFlow 的公开指标**。本文以"26 圆装填"和"符号不确定性不等式"两道形式完全不同的题为例，剖析"分工"与"复盘"如何在搜索中形成闭环，并展示在 7 代短周期预算下开启任务记忆带来的约 **1.72%** 提升。

<img src="https://github.com/user-attachments/assets/23230f62-1398-4e32-8d8a-039011f3c61f" width="600" height="auto" />


- **发布时间**: 2026年9月7日
- **来源**:  微信公众号--学习优化和基础模型

---


## [LLM4AD_Next 上新：接入记忆功能，让算法设计从"单次搜索"走向"持续积累"](https://mp.weixin.qq.com/s/hHD_djOtwaTR7AZr4uIlBw)

LLM4AD_Next 接入记忆功能，让算法搜索从"单次搜索"走向"持续积累"。本次更新由华为诺亚方舟实验室自研的记忆管理平台 MindMemOS 提供底层支持——通过把记忆从单个 Agent 中解耦、以"实体 × 属性 × 时间"的结构统一建模，让 LLM4AD_Next 的算法搜索过程可以真正沉淀、检索并复用历史经验。两项核心变化：算法搜索开始会"复盘"——从好结果中提炼"为什么有效"，从失败中总结"下次别再这样做"；项目经验可以持续沉淀——高价值结论经用户确认后留在项目里，服务下一次任务。平台同时提供任务/项目/全局三层记忆防止经验"串台"，以及自动召回和手动指定两种调用方式，配合完整的使用情况可视化，方便开展复现、消融和对照实验。

<img src="https://github.com/user-attachments/assets/736aae2a-c0cc-4351-8585-b4bd358823de" width="600" height="auto" />

- **发布时间**: 2026年8月5日
- **来源**: 微信公众号--学习优化和基础模型

---


## [LLM4AD_Next 上新：三大顶会算法设计方法集成，交互式智能体功能升级](https://mp.weixin.qq.com/s/zGtrIvNoqBiqE-tGwP8PNw)

LLM4AD_Next 迎来两项重要更新。其一，把近两年三篇顶会的自动算法设计方法作为标准编排器搬进平台——EoH（ICML 2024，Thought 与 Code 协同进化）、ReEvo（NeurIPS 2024，引入反思机制的进化搜索）、MCTS-AHD（ICML 2025，蒙特卡洛树搜索），改一行配置即可切换，在同样的问题、同样的评估标准下公平对比，为科研提供可信的对比基线。其二，升级了为用户搭建算法设计任务的交互式智能体：底层重构为具备自主决策与自我纠错能力的 Agent，大幅提升任务构建的成功率与稳定性；同时深度注入平台使用与算法设计的领域知识，能在构建过程中随时为你答疑、主动给出配置建议。本文详细介绍这两项更新，并提供网页版与命令行两种上手方式。

<img src="https://github.com/user-attachments/assets/736aae2a-c0cc-4351-8585-b4bd358823de" width="600" height="auto" />

- **发布时间**: 2026年7月23日
- **来源**: 微信公众号--学习优化和基础模型


---

## [探索 LLM4AD_Next No.2｜用大模型自动设计组合优化启发式算法](https://mp.weixin.qq.com/s/gLlkIpWE1ZHo_2EBM6K8hw)

组合优化要解决的是：面对离散决策变量与指数级搜索空间，如何自动设计高效的启发式算法。本文介绍 LLM4AD_Next 如何用「大语言模型驱动的进化搜索」框架来做这件事——大模型提出候选算法、自动评估器客观打分，循环迭代、优胜劣汰，并采用多岛并行遗传算法（Island GA）兼顾探索与利用。你只需一句自然语言描述需求，平台便自动生成评估器、算法骨架与配置，全程可视化地看着算法一代代进化。文章以 TSP 旅行商问题与 CVRP 车辆路径问题为例说明平台的通用接入方式，并介绍了同源的「大模型 + 进化计算」范式在 2026 年 CVRPLib BKS 全球挑战赛中夺冠的实战表现，同时提供网页端与命令行两种上手方式。

<img src="https://github.com/user-attachments/assets/bfa1768c-26fd-40da-b7bc-c73af834aa4d" width="600" height="auto"/>


- **发布时间**: 2026年7月13日
- **来源**: 微信公众号--学习优化和基础模型

---

## [探索 LLM4AD_Next No.1｜从科学数据中发现数学公式](https://mp.weixin.qq.com/s/GZ-kfScXzpJZT1dE-6HIzg)

符号回归要解决的问题是：给定一批输入输出数据，自动找到一个既准确又简洁的数学表达式，来描述数据背后隐藏的规律。本文介绍 LLM4AD_Next 如何用「大语言模型设计表达式结构 + 数值优化拟合常系数」的双层框架完成这件事——你只需用自然语言说出需求，平台便会自动搜索出与数据相符的公式，并给出可解释的文字说明，而不再是一个黑盒结果。文章还结合航空翼型参数化增强（CST-LLM）与湍流模型自动修正（AutoTurb）两个真实科研案例，展示该方法在工程与科学发现中的实用潜力，并提供命令行与网页版两种上手方式。

<img src="https://github.com/user-attachments/assets/4fc665b7-1681-4c07-a5ec-deb7f6bd1621" width="600" height="auto" />


- **发布时间**: 2026年7月6日
- **来源**: 微信公众号--学习优化和基础模型

---

## [LLM4AD_Next 开源平台发布：「设计算法？我们只需要一句话」](https://mp.weixin.qq.com/s/3Iqb6hN06wNRXfMGwJyZiQ)

LLM4AD_Next 开源平台正式发布——一个基于大语言模型的自动算法设计平台。过去设计一个算法，往往需要人工建模、反复编码与调参；而在 LLM4AD_Next 中，你只需用一句自然语言描述需求，平台便能自动完成算法设计、代码生成、评估与进化优化的完整闭环，并支持网页版全程可视化、内置 VSCode 随手改随手跑。本文介绍平台的整体定位、核心能力与开箱即用的上手方式，带你快速认识「用一句话设计算法」是怎么一回事。

<img src="https://github.com/user-attachments/assets/736aae2a-c0cc-4351-8585-b4bd358823de" width="600" height="auto" />


- **发布时间**: 2026年6月22日
- **来源**: 微信公众号--学习优化和基础模型

---