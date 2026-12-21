# Chenhao Ning · 宁晨皓

中国海洋大学 · 数学与应用数学本科生

<p align="center">
  <img src="./assets/ouc.svg" height="24" alt="Ocean University of China">
  <img src="./assets/python.svg" height="24" alt="Python">
  <img src="./assets/matlab.svg" height="24" alt="MATLAB">
  <img src="./assets/r.svg" height="24" alt="R">
  <img src="./assets/latex.svg" height="24" alt="LaTeX">
</p>

## Quick Intro

- 📐 **数学建模**　擅长提炼关键变量，把实际问题转化为分类、预测或参数估计任务。
- 💻 **算法实现**　用 Python 提取特征、训练和调试模型，用 R 和 MATLAB 做统计分析与数值计算。
- 📊 **模型验证**　按组或按时间留出测试数据，通过基线对比和误差分析评估模型的泛化能力。

## Selected Projects

<picture>
  <source media="(max-width: 767px)" srcset="./assets/projects-compact.svg">
  <img src="./assets/projects.svg" width="100%" alt="三个项目的方法示意图，分别展示声学信号、极值分布和时间序列预测，不含实验数据">
</picture>

<details>
<summary><strong>非洲企鹅叫声识别</strong>　换一天录音，模型还能分清不同类型的叫声吗？</summary>

我负责声学特征设计、分类建模和程序实现。考虑到同一天的录音可能有相似的背景声，我每次留出一天的录音做测试，用其他日期的录音训练 Extra Trees 分类器。保持数据划分不变，我用宏平均 F1 比较加入谐波特征前后的识别效果。

我还结合声音传播模型与回放实验中的行为反应，估计不同叫声在海上的有效通信距离。

</details>

<details>
<summary><strong>紫外辐射极值分析</strong>　引入太阳高度角和云量，能更好地描述月极值分布吗？</summary>

我负责数据整理与可视化，参与拟合和检验非平稳广义极值模型（GEV）。我们让分布的位置参数随太阳高度角和云量变化，用极大似然法估计参数。

我们按年份留出数据，在相同站点和月份比较平稳与非平稳模型的中位数误差和分布校准情况。由于使用了当月的气象条件，这项检验不能直接衡量提前预报的能力。

</details>

<details>
<summary><strong>水厂浊度多步预测</strong>　模型预测比直接沿用最近一次读数更准吗？</summary>

作为建模团队队长，我负责问题分析和模型设计，参与算法实现与验证。我们分别研究了如何用同时刻的传感器读数估计出厂水浊度，以及如何用历史记录预测未来多个时刻的浊度。

短时间内，水质变化可能很小。赛后复核时，我们按时间顺序划分训练期和测试期，以最近一次读数作为预测基线，比较不同预测时长下的平均绝对误差和均方根误差。

</details>
