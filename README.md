<div align="center">

# Python语言与文本数据分析

**Python Language and Text Data Analysis** · 课程课件（Jupyter Notebook）

![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)
![NLP](https://img.shields.io/badge/NLP-Text%20Analysis-0f766e)
![LLM](https://img.shields.io/badge/LLM-Application-7c3aed)
![Course](https://img.shields.io/badge/Course-2026-orange)

**授课：谢佳松** · 东北财经大学经济学院 · 数字经济与创新发展研究中心 副教授

[个人主页](https://xiejs.netlify.app) · [课程课件仓库](https://github.com/colorfulsnk/python-text-analysis-course)

</div>

---

> **课程理念**：不再是「学习 Python」，而是「成为 Python 用户」——不死记硬背，而是理解基本原理和使用方法。
>
> AI 是强大的工具，但并非全能的大脑。**善用 AI 的人将取代不善用 AI 的人**；Python 正是进入 AI 赋能编程世界的最佳入口。

## 课程简介

传统的经济金融分析主要依赖统计年鉴与 CSMAR、Wind 等结构化数据库；而在大数据时代，大量有价值的信息以文本等非结构化形式沉淀于网页与文档中。本课程以 Python 为工具，串联「**文本获取 → 文本处理 → 文本分析 → 大模型应用**」的完整链条，帮助经济管理类学生把非结构化文本转化为可研究的证据。

课程共 10 讲，覆盖 Python 编程基础、正则表达式与网络爬虫、文本预处理与词嵌入模型，以及大语言模型的本地部署、API 调用、提示词工程与经济金融 Agent 设计。全部课件以 Jupyter Notebook 发布，可直接在 GitHub 网页中阅读和运行。

## 你会学到什么

- 掌握基本的 Python 语法与数据处理流程
- 熟练使用正则表达式进行文本匹配与信息抽取
- 理解网络爬虫原理，能够开展合规的数据采集
- 完成文本预处理、分词、词云图可视化等基础分析
- 理解词袋法、TF-IDF、Word2Vec、SBERT 等文本表示方法
- 了解大语言模型的发展脉络与典型应用（本地部署、API、Agent、Skill）
- 追踪前沿 AI 工具，切实提升研究与学习效率

## 课程知识脉络

下图概括了自然语言处理从规则时代、统计时代、深度学习时代到大语言模型时代的演进——这也是本课程从「文本处理」走向「大模型应用」的知识主线。

![NLP 发展历程](images/nlp-history.png)

## AI 在经管研究中的应用

大语言模型正在重塑经济与管理研究的范式：它既是高效率的**文本测量工具**（情感、主题、语义分类），也是可以模拟经济主体行为、辅助推理与写作的**研究助手**。本课程专设模块，把 AI 从「工具」提升到「研究范式」的高度。

- **文本测量**：用 LLM 提取政策不确定性、市场情绪、企业数字化转型等过去难以量化的概念（如金星晔等，2024，用 ERNIE 测度企业数字化转型）
- **预测与资产定价**：LLM 对新闻的语义判断可预测股票收益（Lopez-Lira & Tang）；大模型提供超越传统小模型的样本外预测能力
- **研究助手**：创意生成、文献综述、代码编写、数学推导与稳健性检验（Korinek, 2023, *JEL*）
- **新型数据**：AI 驱动的定性访谈与开放式问卷分析，揭示经济信念与行为机制（Haaland et al., 2025, *JEL*）

> 核心判断：LLM 不会取代研究者，但善用 LLM 的研究者将显著提升研究效率与边界。本课程的 Agent 与 Skill 设计模块，正是帮助你把 AI 变成可复用的研究生产力。

## 课程体系框架

从文本数据获取到 LLM 进阶应用，课程知识体系可概括为五个递进的模块：

![课程体系框架](images/course-framework.png)

> 上图为课程体系的整体框架示意；具体讲次编号按学期安排可能调整，请以「课件目录」为准。

## 课程模块

| 模块 | 主题 | 对应讲次 |
|------|------|----------|
| Part 1 | Python 编程基础与科学计算生态 | Lecture0–2 |
| Part 2 | 文本数据提取：正则表达式与爬虫 | Lecture 3–4 |
| Part 3 | 文本数据基本分析方法 | Lecture 5–7 |
| Part 4 | 文本分析前沿：大语言模型应用 | Lecture 8–9 |

## 课件目录 / Lecture Notebooks

| 讲次 | 主题 | 核心内容 | 文件 |
|------|------|----------|------|
| Lecture0 | 课程大纲 Syllabus | 课程安排、编程环境、学习路线与考核说明 | [Notebook](Lecture0%20Syllabus.ipynb) |
| Lecture 1 | Python 基础 | 开发环境搭建与 Python 基础语法 | [Notebook](Lecture%201%20Python%20%E5%9F%BA%E7%A1%80.ipynb) |
| Lecture 2 | Python 进阶 | 数据处理核心库与科学计算生态 | [Notebook](Lecture%202%20Python%20%E8%BF%9B%E9%98%B6.ipynb) |
| Lecture 3 | 正则表达式与文本匹配 | 模式匹配、信息抽取与文本清洗 | [Notebook](Lecture%203%20%E6%AD%A3%E5%88%99%E8%A1%A8%E8%BE%BE%E5%BC%8F%E4%B8%8E%E6%96%87%E6%9C%AC%E5%8C%B9%E9%85%8D.ipynb) |
| Lecture 4 | 爬虫与反爬实战 | 网页数据抓取原理与反爬策略 | [Notebook](Lecture%204%20%E7%88%AC%E8%99%AB%E4%B8%8E%E5%8F%8D%E7%88%AC%E5%AE%9E%E6%88%98.ipynb) |
| Lecture 5 | 文本预处理、分词与词云图可视化 | 中文分词、文本清洗与词云可视化 | [Notebook](Lecture%205%20%E6%96%87%E6%9C%AC%E9%A2%84%E5%A4%84%E7%90%86%E3%80%81%E5%88%86%E8%AF%8D%E4%B8%8E%E8%AF%8D%E4%BA%91%E5%9B%BE%E5%8F%AF%E8%A7%86%E5%8C%96.ipynb) |
| Lecture 6 | 传统文本分析任务 | 词袋法、TF-IDF 与经典文本分析任务 | [Notebook](Lecture%206%20%E4%BC%A0%E7%BB%9F%E6%96%87%E6%9C%AC%E5%88%86%E6%9E%90%E4%BB%BB%E5%8A%A1.ipynb) |
| Lecture 7 | 词嵌入模型：One-hot、Word2Vec、SBERT 与 Qwen3 Embedding | 从稀疏表示到动态语义嵌入与中文语义检索 | [Notebook](Lecture%207%20%E8%AF%8D%E5%B5%8C%E5%85%A5%E6%A8%A1%E5%9E%8B%EF%BC%9AOne-hot%E3%80%81Word2Vec%E3%80%81SBERT%E4%B8%8EQwen3%20Embedding.ipynb) |
| Lecture 8 | LLM 配置：本地部署及 API 调用 | Ollama 本地部署与主流大模型 API 调用 | [Notebook](Lecture%208%20LLM%E9%85%8D%E7%BD%AE%EF%BC%9A%E6%9C%AC%E5%9C%B0%E9%83%A8%E7%BD%B2%E5%8F%8AAPI%E8%B0%83%E7%94%A8.ipynb) |
| Lecture 9 | 经济金融 Agent 与 Skill 设计 | 提示词工程、LangChain 框架与任务自动化 | [Notebook](Lecture%209%20%E7%BB%8F%E6%B5%8E%E9%87%91%E8%9E%8DAgent%E4%B8%8ESkill%E8%AE%BE%E8%AE%A1.ipynb) |

> 课件将持续更新，建议按讲次顺序学习；每讲 Notebook 既包含讲解，也包含可运行的代码示例。

## 参考教材与文献

**主要教材**

<table>
<tr>
<td align="center" width="50%"><img src="https://raw.githubusercontent.com/colorfulsnk/python-text-analysis-course/main/images/textbook-big-data.png" width="180"><br><b>《大数据分析：Python实践与大型语言模型应用》</b><br>谢佳松 主编，刘娟 副主编<br>东北财经大学出版社, 2026</td>
<td align="center" width="50%"><img src="https://raw.githubusercontent.com/colorfulsnk/python-text-analysis-course/main/images/textbook-econ-text.png" width="180"><br><b>《经济金融文本分析》</b><br>林建浩、张一帆、陈良源 著<br>高等教育出版社, 2025</td>
</tr>
</table>

**参考文献（按主题分组，均为经管领域文本分析 / LLM 相关文献）**

*文本分析与大语言模型：方法综述*

- Loughran, T., & McDonald, B. (2016). Textual Analysis in Accounting and Finance: A Survey. *Journal of Accounting Research*, 54(4), 1187–1230.
- 沈艳、陈赟、黄卓（2019）《文本大数据分析在经济学和金融学中的应用：一个文献综述》，《经济学（季刊）》第18卷第4期，1153–1186。
- Korinek, A. (2023). Generative AI for Economic Research: Use Cases and Implications for Economists. *Journal of Economic Literature*, 61(4), 1281–1317.
- Haaland, I., Roth, C., Stantcheva, S., & Wohlfart, J. (2025). Understanding Economic Behavior Using Open-Ended Survey Data. *Journal of Economic Literature*, 63(4), 1244–1280.

*LLM 在金融与资产定价中的应用*

- Lopez-Lira, A., & Tang, Y. Can ChatGPT Forecast Stock Price Movements? Return Predictability and Large Language Models（工作论文 / *Journal of Financial Economics* 审稿中）.

*基于大语言模型的经济与创新测度*

- 金星晔、左从江、方明月、李涛、聂辉华（2024）《企业数字化转型的测度难题：基于大语言模型的新方法与新发现》，《经济研究》第3期，34–53。
- 刘青、肖柏高（2023）《劳动力成本与劳动节约型技术创新——来自 AI 语言模型和专利文本的证据》，《经济研究》第2期。

*文本分析 / LLM 与创新扩散（授课团队论文）*

- 谢佳松、樊嘉诚、林建浩（2025）《信息摩擦、公共数据与企业创新边界》，《经济研究》第11期。关键词：信息摩擦、公共数据、创新边界、数据结构、大语言模型。
- 谢佳松、林建浩（2025）《双边信任与创新扩散》，《世界经济》第9期，59–88。
- 谢佳松、才国伟（2025）《金融网络何以推动创新扩散》，《财贸经济》第1期，99–115。
- 谢佳松、林建浩、罗挺威（2023）《传统善会善堂的历史遗产——基于企业社会责任的研究》，《财经研究》第4期，109–123。

> 以上文献的作者、卷期与页码均经期刊官网 / RePEc / DOI 逐条核对。
---

## 使用说明

课件仅供课程学习与教学研究使用，请勿用于商业用途。引用或转载请联系作者：xiejs@dufe.edu.cn
