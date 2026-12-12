<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/header-dark.svg">
  <img src="./assets/header-light.svg" width="100%" alt="Zahn · Gankidea，上海">
</picture>

你好，我是 Zahn，在东华大学读智能科学与技术。

我喜欢把程序中间发生的事展示出来。学优化算法时，我想看清每一步为什么往那个方向走。让编程助手去跑远程任务时，我关心的是连接断开以后，还能不能找回刚才的作业。

## 公开项目

### [OptLab · 最优化实验室](https://github.com/Gankidea/OptLab)

**把学习率从 0.2 改成 1，梯度下降会怎样？** 在点搜索实验里，把函数设为 `(x-2)^2`，从 0 出发。第一次会逐步靠近 2，第二次会在 0 和 4 之间往返。单步走几次，就能把公式、曲线和迭代表对起来。

[![OptLab 黄金分割实验，观察每一步如何缩小搜索区间](https://raw.githubusercontent.com/Gankidea/OptLab/master/preview/range.png)](https://github.com/Gankidea/OptLab)

这是三人课程设计，教学版放在我的 Fork 中。我负责表达式求值、优化算法、三维投影和数值验证。六个实验都能离线运行，解压后双击 `index.html` 即可。

[下载教学版](https://github.com/Gankidea/OptLab/archive/refs/heads/master.zip)　·　[求解器](https://github.com/Gankidea/OptLab/blob/master/assets/js/lib/algos.js)　·　[数值测试](https://github.com/Gankidea/OptLab/blob/master/assets/js/lib/test-suite.js)

### [colab-gpu · 远程 GPU 任务](https://github.com/Gankidea/colab-gpu)

在不同编程助手之间切换时，同一套工具往往要装到不同位置。我在 [JamesDimachkie 的项目](https://github.com/JamesDimachkie/colab-gpu)上补了一个 Python 安装器，可以先预览目标目录，再选择链接或复制。

扩展分支也整理了两种 MCP 连接方式，分别用于操作浏览器里的笔记本和管理远程运行时。我还补了作业 ID 校验和错误信息中的令牌处理。

[安装器源码](https://github.com/Gankidea/colab-gpu/blob/21822d84d1a1b818886bbe431275f452d009059b/skills/colab-gpu/scripts/install_skill.py)　·　[安装测试](https://github.com/Gankidea/colab-gpu/blob/21822d84d1a1b818886bbe431275f452d009059b/tests/test_install_skill.py)　·　[两次提交的完整差异](https://github.com/Gankidea/colab-gpu/compare/4e8e234a411396dc93d0201f92ee3156722e289d...21822d84d1a1b818886bbe431275f452d009059b)

## 另外两个自用项目

**练谱 Gymlab**　我用 TypeScript 让微信小程序和 Expo 客户端共用训练记录规则，再用 WebGL 把练过的部位标到人体上。这里有个很实际的取舍，改了下周的训练计划，上周真正做过的组数还得原样保留。

**VPS Control**　我把多台服务器的日常监看和本机管理分开，管理私钥留在自己的电脑上。做灾备时，我更关心备份能否在另一台机器上恢复，所以把隔离恢复演练安排在正式切换之前。

这两个仓库保持私有，欢迎交流跨端数据同步、三维交互和恢复演练。
