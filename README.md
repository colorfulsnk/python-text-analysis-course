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

## 知识图谱一瞥

以 Lecture 7「词嵌入模型」为例，课程用可视化方式串起从 One-hot 稀疏表示到 Word2Vec、Transformer/BERT、SBERT、BGE-M3 与 Qwen3-Embedding 的演进路线：

![词嵌入模型知识图](images/lecture6-embedding-map.png)

## 考核方式

| 考核模块 | 占比 | 考核内容 | 提交时间 |
|----------|------|----------|----------|
| 平时成绩 | 40% | 出勤 + 课堂练习 + 课堂参与 | 贯穿全学期 |
| 程序设计与期末课程论文 | 60% | 编程项目 + 研究设计报告（可附完整代码） | 第 18 周前 |

- **编程项目**：运用 Python 与文本分析工具解决一个经管类实际问题，可与期末论文的技术实现部分结合。
- **研究设计报告**：选题背景、研究目的、数据来源与样本选择、变量构建、实证模型等，2000 字以内。
- **评判标准**：具备发表潜力的项目，潜力越高分数越高。
- **提交方式**：纸质版现场提交（封面 + 论文内容）。

## 参考书目

- 《大数据分析——Python 实践与大型语言模型应用》：Python 基础、数据处理、机器学习与大模型应用
- 《经济金融文本分析》：文本分析的学术方法与经济金融领域应用

---

## 使用说明

课件仅供课程学习与教学研究使用，请勿用于商业用途。引用或转载请联系作者：xiejs@dufe.edu.cn
