############
待办事项
############

本页记录个人待办事项，按状态分为「进行中」「待办」「已完成」三部分。

**标记约定**

* [ ] 未完成
* [x] 已完成

新增事项时，在对应小节下写一行列表项；完成后把方括号里的空格改成字母 x，
再把该条移动到「已完成」小节。需要补充说明时，可在事项下缩进写备注或链接。

**格式示例**

.. code-block:: text

    * [ ] 事项描述
    * [x] 已完成的事项

**********
进行中
**********

* personal-finance
    * [ ] 概率论与数理统计 
            * 使用skill分解，整理知识点，做成 自己能够理解的知识图谱，方便查阅；
            * 平均值标准误差的理解,skil 
    * [ ] QMT 客户端学习 
            * `迅投知识库 <https://dict.thinktrader.net/?id=1L5eYT>`_

*  [ ]通过AI 制作家庭财务报表
    * 制作家庭财务报表，核心是 “摸清家底 + 看清现金流 + 管住负债 + 追踪目标”。
    * 建议从三张核心表开始：资产负债表、收入支出表、预算/目标表，
    * 再按需增加债务明细、投资明细、保险明细。

* [ ] 家庭儿童媒体中心,研究
    *  `kindo <https://github.com/Aaron-LiLei/kindo>`_
    * `civideo <https://github.com/bitoceango/civideo>`_

**********
待办
**********

* [ ] 研究消息总线 / 任务信箱类项目
    * `agent-relay-server <https://github.com/edimuj/agent-relay>`_ ：优先考察；轻量 HTTP 消息总线，跨主机路由，官方 Claude Code 插件 + 实时仪表盘（npm 周下载约 2.7K）
    * `bot-relay-mcp <https://github.com/Maxlumiere/bot-relay-mcp>`_ ：优先考察；LLM 无关、自托管，持久化收件箱 / 任务队列，本地 SQLite，适合混用 Codex / Cursor
    * `Pulsar <https://github.com/yocontra/pulsar>`_ ：跨工具、跨主机（Tailscale mesh），带移动端监控
    * agent-bus 同名项目多：`ericfitz/agentbus <https://github.com/ericfitz/agentbus>`_ 、`zb-ss/agent-group-mcp <https://github.com/zb-ss/agent-group-mcp>`_ 、`alessandrobologna/agent-bus-mcp <https://github.com/alessandrobologna/agent-bus-mcp>`_
    * 其他：`Claude Bridge <https://github.com/constripacity/Claude-Bridge>`_ （Claude Code 专用跨机中继）、`minymaton <https://github.com/immutlex-dev/minymaton>`_ （Rust 持久化，需 ACK）、agentcourier（端到端加密，PyPI，暂无官方 GitHub）

* [ ] 研究 freefall
    * OpenAI Skydive 的开源替代：语音 + 屏幕的桌面 Agent，可用任意模型。
    * https://github.com/walidboulanouar/freefall

* [ ] 研究,将绘本转换成动画视频
    * https://github.com/lhlGitHub/hand-drawn-storybook-animation-skill
    * https://github.com/gnipbao/story-to-handdrawn-video


* [ ] 行为树学习
    * https://roboticseabass.com/2021/05/08/introduction-to-behavior-trees/
    * https://py-trees.readthedocs.io/en/devel/index.html
    * https://blog.csdn.net/weixin_46300916/article/details/155038318
    * https://zhuanlan.zhihu.com/p/581125086
    * https://www.zhihu.com/column/c_1572932842551775232
    * https://github.com/splintered-reality/py_trees
    * https://py-trees.readthedocs.io/en/devel/introduction.html

* [ ] skills 工具验证
    * book-to-skill
        * https://github.com/virgiliojr94/book-to-skill/blob/master/README.zh-CN.md
        * book-to-skill超详细教程
            * https://mp.weixin.qq.com/s/f3GLf9080ZHWqWqcAcQ2bg?poc_token=HMR66GqjP28g3rfFgv7iLDTYZQ0ItKc6Cnwn4GfU
    * diagram-design
        * https://github.com/cathrynlavery/diagram-design
        * AI 终于可以画出好看的图表了
            * https://mp.weixin.qq.com/s/XgE78Rm20ukCyeicxNYGQA
    * anatomy
        * https://github.com/wheresryan22/anatomy
        * 神级画图 Skill
            * https://mp.weixin.qq.com/s/BIfRleEEVRCUtPmSU8XB9w
    * hyperframes
        * https://github.com/heygen-com/hyperframes
        * DeepSeek也能生成视频了
            * https://mp.weixin.qq.com/s/4X0RMUwifZFbGsm4EbupNg
    * `img2threejs <https://github.com/img2threejs/img2threejs>`_
        * `一个开源的图像到 3D 重建 AI Agent 技能 <https://mp.weixin.qq.com/s/ltzgwzHHbneag2KF8UeHjw>`_
    * `dashi-ppt-skill <https://github.com/chuspeeism/dashi-ppt-skill>`_
        * `一个真正适合职场人的 PPT Skill <https://mp.weixin.qq.com/s/fn1O7Ij13p1DD2s3wk-aMg>`_

* [ ] Microduck 研究
    * https://github.com/fanhao375/microduck-replica.git

* [ ] 研究 iceoryx2
    * Rust 实现的零拷贝 IPC 数据平面，是 iceoryx 的后继者；ROS 2 link adapter/gateway（原型）已用 Humble + rmw_cyclonedds_cpp 验证，也可通过 rmw_iceoryx2（alpha）直接作为 ROS 2 的 RMW。
    * 注意：CycloneDDS 自带的共享内存零拷贝 PSMX 插件对接的是 Iceoryx 2.0（上一代），不是 iceoryx2。
    * https://iceoryx.io/
    * https://github.com/eclipse-iceoryx/iceoryx2
    * https://github.com/ekxide/rmw_iceoryx2

* [ ] `研究 Dora <https://dora-rs.ai/>`_
    * 智能数据流导向机器人架构 (Agentic Dataflow-Oriented Robotic Architecture) – 一个 100% Rust 的实时机器人与 AI 应用框架。
    * `dora-github <https://github.com/dora-rs/dora>`_

* [ ] Lichee Zero 研究
    * https://wiki.sipeed.com/hardware/zh/lichee/Zero/Zero.html
    * https://licheezero.readthedocs.io/zh/latest/index.html

* [ ] AI（agent 具身智能）相关岗位查询
    * 山东智衍科技（魏桥全资控股的子公司）
    * 工业 AI 解决方案
        * https://www.quanzhi.com/job/6a0e8befa35f113293583023#1


* [ ] 一份完整的数学自学路线图
    * https://mp.weixin.qq.com/s/tD9-NHujKwM9Z9K5aaOuqg
    * How to Learn Mathematics: A Self-Study Roadmap
        * https://abakcus.com/articles/how-to-learn-mathematics

* [ ] 待整理 Human-Atlas
    * https://github.com/slorksmo/Human-Atlas

* [ ] ayakaleaf-pro
    * `Overleaf Pro 付费功能全开源 <https://mp.weixin.qq.com/s/1DGQlPmGMB9g2UsxAanCqg>`_
    * `Overleaf Pro 开源版本 <https://github.com/ayaka-notes/ayakaleaf-pro>`_

* [ ] openmontage <https://github.com/calesthio/openmontage>`
    * `OpenMontage: AI 生成图像的开源工具 <https://mp.weixin.qq.com/s/Df_6M4XrXQi-0nElNgtkLw>`_

* [ ] `open-notebook <https://github.com/lfnovo/open-notebook>`_


* [ ] 3D建模 
    * **Tinkercad 3D建模入门**
    * 3D打印（带孩子玩转，玩具制作）
        * 数学基础概念,在动手中理解（几何、代数、三角、概率、统计）
    * 儿童木工探索(带孩子玩转,手工玩具制作）
        * 数学基础概念,,在动手中理解（几何、代数、三角、概率、统计）
    * AI + mcp + freeCAD
        * 带孩子玩转，玩具制作, 从想法到成品，AI 生成设计图纸，mcp 生成 freeCAD 脚本，freeCAD 生成 STL 文件，3D 打印机打印出玩具。
        
**********
已完成
**********

暂无。

.. 注意：本文件不要以 ---- 分隔线结尾，否则 docutils 会报
   "Document may not end with a transition"。
