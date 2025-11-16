# 寒武纪--S
转向更广泛的超感知范式。
VSI-Super，一个两部分的基准：VSR（长时程视 觉空 间回 忆）和 VSC（持续视 觉空
间计数）（为什么要单独把计数拿出来，感觉没有迁移效果）
提出 预测感知作为前进方向，并提供了一个概念验证：一个自监督的下一
潜在帧预测器利用 意外（预测误差）来驱动记忆和事件分割（信息熵的关系）

我们探讨空间超感知是否仅仅是一个数据问题

对于 Tomato，这种表现不佳是意料之中的：该基准要求从高帧率视频中理解细粒度细
节，而模型主要依赖于时间上子采样的单帧和 32 帧输入，难以满足需求。  


<img width="1430" height="318" alt="image" src="https://github.com/user-attachments/assets/c50a2ed9-12be-4b73-a2db-84538f299c52" />

1.潜在帧预测（LFP）头
2.两种辅助损失，均方误差（MSE）和余弦距离
3.仅用于 LFP 目标的 VSI-590K 中的 290K 视频子集

<img width="1405" height="612" alt="image" src="https://github.com/user-attachments/assets/2e168375-cff3-4d89-90a5-0b354aa497cb" />

在 VSI-Super 计数（VSC）基准中，我们考察了一种简单的情景，其中使用意外性来分割连
续的视觉输入，将场景变化识别为自然的断点，从而将视频流划分为空间上连贯的片段。这种方法
也类似于人类的问题解决方式：在对大区域内的物体进行计数时，人们通常一次只关注一个区域，然
后再整合结果。这种行为也与“门效应”相关，即穿过一道门或进入一个新房间会在记忆中形
成一个自然的边界。模型持续在事件缓冲区中累积帧特征。当检测到高意外性的帧
时，缓冲区中的特征被汇总以生成片段级的答案，随后缓冲区被清空以开始新的片段。此循环重复
直到视频结束，之后所有片段的答案被聚合以形成最终输出。

标注人员从一个精心筛
选的物体池中选择物体，并使用 Gemini-2.0-Flash 在四个不同的帧中手动插入异常物体，重点关注
将物体放置在合理的位置。对于每次插入，标注人员记录物体的位置及其出现顺序。

<img width="786" height="849" alt="image" src="https://github.com/user-attachments/assets/2b77fab3-b36f-45b5-bd42-a7b7fb8f3ad9" />
<img width="793" height="493" alt="image" src="https://github.com/user-attachments/assets/f10512c8-e034-48d6-bb72-7b23c15b7fa5" />
<img width="818" height="456" alt="image" src="https://github.com/user-attachments/assets/4a07b382-3716-41c7-ad2c-81dcc9be5708" />
importance(z_old) = f(s_t, similarity(z_old, z_t))


