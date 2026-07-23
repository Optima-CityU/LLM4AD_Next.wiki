## [LLM4AD_Next 新功能：集成 FunSearch / ReEvo / EoH 等主流方法](https://mp.weixin.qq.com/s/zGtrIvNoqBiqE-tGwP8PNw)

LLM4AD_Next 在模块化组件的基础上，进一步把 FunSearch、ReEvo、EoH 等一批主流的自动算法设计方法集成进来，并在多个实际问题上得到应用与验证：在线装箱（Online Bin Packing）、旅行商问题的构造式启发式、带引导式局部搜索的 TSP 与流水车间调度（FSSP-GLS）、贝叶斯优化的采集函数设计等等。这些方法在平台上已不止"能用"，而是跑通并附有完整示例代码，可直接照着改套到自己的问题上。本文同步介绍平台最新能力，包括「改哪儿」自动推荐、演化树可视化与内置 VSCode 等，让你在一个统一基座上完成自动算法设计。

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