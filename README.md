# 郑嘉涵 · Jiahan Zheng

北京大学 · 信息与计算科学（智能方向）

我喜欢把课堂上的算法做成能玩、能看、能交互的东西。最近在琢磨两个问题：解谜游戏怎样给出不会把玩家带进死局的提示？角色突然转向时，怎样让下一步看起来自然？

## [动物好邻居 · Animal Neighbors](https://github.com/zjh-04/animal-neighbors)

猫想挨着兔子，又得离老鼠够远。把这些习性写成约束，就有了一个能在方格和蜂巢之间切换的解谜游戏。**6 章、60 关**，下载一个 HTML 文件就能离线玩。

<p align="center">
  <a href="https://github.com/zjh-04/animal-neighbors"><img src="https://raw.githubusercontent.com/zjh-04/animal-neighbors/main/iterations/shots/00-progression.webp" alt="动物好邻居从方格原型到六边形关卡的五次迭代" width="100%"></a>
</p>

最有意思的 bug 出在提示上。某一步符合眼前的规则，却可能让最后几格无解。让提示和关卡生成器共用求解器后，在 24 个连续提示测试场景里，走进死局的次数从 **8 次降到了 0 次**。

[下载游戏](https://github.com/zjh-04/animal-neighbors/raw/refs/heads/main/index.html) · [约束求解器](https://github.com/zjh-04/animal-neighbors/blob/main/tools/solver.mjs) · [五版迭代记录](https://github.com/zjh-04/animal-neighbors/tree/main/iterations)

## 视觉与动画

### [MoCCA · 角色运动匹配](https://github.com/zjh-04/MoCCA)

从 BVH 动捕数据里检索与当前姿态、目标轨迹相匹配的动作帧，再用阻尼过渡接上前一段动作。可以在运动学渲染和 ODE 物理仿真之间切换。

[观看动作演示](https://github.com/zjh-04/MoCCA/blob/main/images/demo.gif) · [运动控制代码](https://github.com/zjh-04/MoCCA/blob/main/answer_project.py)

### [NST · 神经风格迁移](https://github.com/zjh-04/NST)

固定 VGG19 的参数，直接优化图像像素。用同一组输入对比 Gatys 和拉普拉斯变体，观察画面的轮廓、笔触与损失曲线如何变化。

[模型实现](https://github.com/zjh-04/NST/tree/main/NST-main/models) · [实验指南](https://github.com/zjh-04/NST/tree/main/NST-main)

## 软件与交互

| 项目 | 实现细节 | 工具 |
| --- | --- | --- |
| [归藏 · 桌面资产手账](https://github.com/zjh-04/guicang-desktop) | 记录物品使用次数，计算单次成本，追踪库存与订阅续费 | Java · Vue 3 · SQLite |
| [Gomoku · 五子棋](https://github.com/zjh-04/Gomoku) | 绘制 15 × 15 棋盘，实现黑棋禁手判定与人机对弈 | C++ · Win32 GDI |
| [WordCloud · 词云布局](https://github.com/zjh-04/wordcloud) | 沿螺旋线寻找落点，用占用网格检测文字碰撞 | Python · NumPy · Pillow |
| [MyAccount · 团队记账项目](https://github.com/zjh-04/Qt-large-homework) | 从收支录入到目标设定与账目分析 | C++ · Qt |

<details>
<summary>课程与兴趣</summary>

- 人工智能与机器学习、计算机视觉、自然语言处理与大语言模型
- 数据结构与算法、计算机系统导论、程序设计实习、Java 程序设计
- 可视计算与交互、角色动画与运动仿真

</details>

[联系我](mailto:296111057@qq.com) · [全部仓库](https://github.com/zjh-04?tab=repositories)
