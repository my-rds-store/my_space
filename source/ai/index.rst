##############
AI
##############

本页记录 AI 工具、MCP、Claude/Agent 生态与产品设计资源；更新较快，以官方文档为准。

.. contents::
   :local:
   :depth: 2



************
SKILL使用
************

Claude Code 只识别 ``~/.claude/skills/`` 或项目 ``.claude/skills/`` 下的一级目录。

推荐做法
--------

* 真实文件放独立 Git 仓库，例如 ``~/my-skills/``
* 每个 Skill 建符号链接：

.. code-block:: bash

   # 用户级
   ln -s ~/my-skills/my-skill ~/.claude/skills/my-skill

   # 项目级（仅本机，不要提交到团队仓库）
   ln -s ~/my-skills/my-skill <project>/.claude/skills/my-skill

* 在源仓库正常 git commit/push；其他设备 git pull 后立即生效
* 项目/团队需要锁定版本时，用 Git submodule 挂到 .claude/skills；不要把绝对路径链接提交给团队

注意
----

* 链接单个 Skill，不要把整个 skills 目录替换成链接
* Skill 必须平铺在 skills/ 下一级，不能保留分类子目录
* Windows 需开启开发者模式，并设置 git config --global core.symlinks true
* 符号链接下 allowed-tools 对自身目录的 Read 规则可能不生效
* 需要提交符号链接时，.gitignore 可能忽略它，需 git add -f


**************
MCP      
**************

* `MCP 规范与文档 <https://modelcontextprotocol.io/>`_
* `MCP Official Website <https://mcp.so/>`_
* `Playbooks MCP <https://playbooks.com/mcp>`_

* 面向软件库文档的 RAG 检索能力（MCP）
    * `docs-mcp-server: context7 的开源替代方案 <https://github.com/arabold/docs-mcp-server>`_
        `Grounded Docs MCP Server    <https://grounded.tools/>`_

    * `git-mcp <https://github.com/idosal/git-mcp>`_


* blender
    * `Blender MCP Server <https://www.blender.org/lab/mcp-server/#addon>`_
    * 前置步骤：
        * 下载并安装 Blender：https://www.blender.org/download/
        * 安装 MCP Add-on（仅注册 MCP 服务端不够，与 Blender 会话交互需要该插件，且 Blender 需运行并启用）
            * 方式 A：把插件包拖进 Blender 窗口，需拖两次——第一次添加 Blender Lab 仓库，第二次才安装插件本身；该方式可接收插件更新通知
            * 方式 B：在扩展面板选择 Install from Disk 从磁盘安装
        * 安装 ``uv`` （安装后自动提供 ``uvx`` 命令）；首次启动会通过 git 拉取仓库并构建，需联网

    .. code-block:: sh

        # 安装 uv（提供 uvx）
        curl -LsSf https://astral.sh/uv/install.sh | sh

        claude mcp add blender -- uvx --from git+https://projects.blender.org/lab/blender_mcp.git#subdirectory=mcp blender-mcp

  
    .. code-block:: json

        "mcpServers": {
            "blender": {
                "command": "uvx",
                    "args": [
                        "--from",
                        "git+https://projects.blender.org/lab/blender_mcp.git#subdirectory=mcp",
                        "blender-mcp"
                    ]
                }
            }
        }


* ROS
    * `ros-mcp-server <https://github.com/robotmcp/ros-mcp-server>`_
        * 通过 MCP 让 LLM/Agent 与 ROS/ROS2 机器人系统交互（话题、服务、行为控制等）

    * `gazebo-mcp <https://github.com/kvgork/gazebo-mcp>`_
        * 通过 MCP 控制 Gazebo 仿真（加载世界、控制关节、SLAM/Nav2、传感器数据等）

* `drawio-mcp <https://github.com/jgraph/drawio-mcp>`_
    * 通过 MCP 生成/编辑 draw.io 图表

* `stepscribe-cad <https://github.com/idris900323/stepscribe-cad>`_
    * 大型 STEP 装配分析工具：BOM/包围盒/体积、两两 BRep 接触、销轴关节与运动学关系，
      为 ROS URDF 提供几何/测量/关节数据；内置 16 个 MCP 工具（仅 stdio）

    * Ubuntu 22.04 环境经验：系统 Python 3.10 没有 OCP，不要升级/替换系统 Python；
      用 uv 单独管理 CPython 3.11 venv（uv 自动下载解释器），``stepscribe doctor`` 自检全绿

      .. code-block:: sh

         uv venv --python 3.11 .venv
         uv pip install stepscribe-cad

         # 注册 MCP（仅支持 stdio 传输）
         claude mcp add --transport stdio stepscribe -- \
             /home/promote/opt/stepscribe-cad/.venv/bin/stepscribe mcp


* Figma
    * `Figma-Context-MCP <https://github.com/GLips/Figma-Context-MCP>`_
    * `cursor-talk-to-figma-mcp <https://github.com/sonnylazuardi/cursor-talk-to-figma-mcp>`_

* `GitNexus <https://github.com/abhigyanpatwari/GitNexus>`_
    * 1. 知识图谱索引工具 - 将代码库索引为知识图谱，让 AI 代理能够深度分析代码依赖、调用链和执行流程
    * 2. MCP 服务器 - 通过 Model Context Protocol 提供 7 个工具和多种资源
    * 3. 本地运行 - 所有操作都在本地进行，代码不会离开你的机器

* agent-browser 
    * https://github.com/vercel-labs/agent-browser.git
        * agent-browser 是 Vercel Labs 出的「专门给 AI Agent 用的」浏览器自动化命令行工具（CLI），核心目标是：让大模型可以像人一样打开网页、点点点、填表、上传文件、截图、获取页面内容，但所有操作都以 CLI 和「AI 友好的数据结构」呈现，非常方便接入各类 LLM / Agent

* `awesome-mcp-servers <https://github.com/punkpeye/awesome-mcp-servers>`_




**************
Claude
**************

* `Anthropic 文档 <https://docs.anthropic.com/>`_
* `新功能 <https://code.claude.com/docs/zh-CN/whats-new>`_

.. toctree::
   :maxdepth: 1

   claude_settings

* permission-mode

.. code-block:: sh

    claude --permission-mode bypassPermissions   # 等价于 --dangerously-skip-permissions(旧)

    # permission-mode bypassPermissions 是 Claude Code 中权限要求最宽松的一个模式。它等价于 --dangerously-skip-permissions，核心作用是跳过常规的逐项操作审批，让 AI 代理自动执行大部分工具调用，从而实现更高程度的自动化
    # 适合的场景：
    #    全自动流水线：在 CI/CD 环境或需要完全无人工干预的自动化脚本中运行 Claude Code。
    #    隔离的代码实验：在一个可以随时丢弃的容器里，让 Claude 自由地进行大规模重构或代码生成实验。
    # 
    # -permission-mode bypassPermissions 是一个为极致自动化设计的强力工具，它用牺牲人工监督来换取效率。它的存在有其合理性，
    #  但代价是显著的安全风险。 除非你在架构上（如通过容器隔离） 已经为此做好了准备，否则应优先考虑使用更安全的 auto 模式或默认的手动模式。


* **Plugins**

    * `claude-mem <https://claude-mem.ai>`_


* **Agent skills**

    * `UI UX Pro Max <https://github.com/nextlevelbuilder/ui-ux-pro-max-skill>`_
    * `frontend-design <https://claudekit.github.io/frontend-design-pro-demo>`_

* **subagents**

    * awesome-claude-code-subagents

        * https://github.com/VoltAgent/awesome-claude-code-subagents

        * Claude Code Subagents & Commands Collection

            * https://github.com/davepoon/buildwithclaude
            * https://www.buildwithclaude.com/browse


* Claude code +subagent + Git Worktree

    * https://www.bilibili.com/video/BV1MdqfB6EDn?spm_id_from=333.788.videopod.sections&vd_source=6c16ccca40aa689dd4c3950c899f53d1

* **voltagent**

    * https://voltagent.dev/ 
    * https://github.com/voltagent/voltagent/

* https://github.com/oraios/serena
* https://github.com/Maciek-roboblog/Claude-Code-Usage-Monitor
* `claude-code-glm-statusline <https://github.com/Darkycl/claude-code-glm-statusline>`_
    * GLM Coding Plan 订阅者的 Claude Code 状态栏，实时显示配额与上下文用量

* **UI设计**

    * `superdesign <https://app.superdesign.dev/>`_
    * `firecrawl <https://www.firecrawl.dev/>`_

        * `firecrawl-mcp-server <https://github.com/firecrawl/firecrawl-mcp-server>`_

    * `Animatopy <https://sarthology.github.io/Animatopy>`_
    * `coolors <https://coolors.co>`_


    * `shadcn-mcp`

        * `shadcn-ui <https://ui.shadcn.com/>`_
        * `shadcn-vue <https://www.shadcn-vue.com/>`_

产品设计
--------------

* `OpenSpec <https://github.com/OpenSpec/OpenSpec>`_
    * `【Claude Code】OpenSpec 安装与使用 <https://zhuanlan.zhihu.com/p/1971369431671219035>`_
    * `OpenSpec,SpecKit and AgentOS. <https://www.youtube.com/watch?v=d3Glwdf_xA8>`_

* `planning-with-files <https://github.com/OthmanAdi/planning-with-files.git>`_
    * https://zhuanlan.zhihu.com/p/1994343817332143003

* chm 转 markdown
    * `chm-converter <https://github.com/DTDucas/chm-converter>`_
    * `sudo apt install kchmviewer`

***********
Tools
***********

* `openclaw <https://github.com/openclaw/openclaw.git>`_

    * https://github.com/m1heng/clawdbot-feishu.git

* `cc-switch <https://github.com/farion1231/cc-switch.git>`_

------------

* `Presenton AI 演示文稿生成 <https://github.com/presenton/presenton.git>`_

-----------

* `langchain  <https://github.com/langchain-ai/langchain>`_

    * 构建 LLM 应用 / Agent 的开源框架 + 生态

-----------

* `Manim <https://docs.manim.community/en/stable/>`_

* `manimgx <https://manimgx.academa.ai/user-guide/quickstart/>`_



--------------------------------

* `repomix <https://github.com/yamadashy/repomix>`_

    * repomix 是一个开源工具，可以将 Git 仓库中的代码和文档转换为适合大语言模型（LLM）使用的格式，
      以便更好地进行代码理解、生成和自动化任务。

    * 安装与使用示例：


    .. code-block:: sh

        npm install -g repomix  --registry https://registry.npmmirror.com

        repomix --remote http://192.168.2.100/pmpilot-4.0.0/v2x-2.0/obu/obu_client.git
        repomix --remote http://192.168.2.100/pmpilot-4.0.0/v2x-2.0/obu/obu_client.git --remote-branch main
        repomix --remote http://192.168.2.100/pmpilot-4.0.0/v2x-2.0/obu/obu_client.git --remote-branch 935b695
        repomix --remote http://192.168.2.100/pmpilot-4.0.0/v2x-2.0/mcu/traffic_light_test_ui.git --style markdown,
        repomix  .

* `gitingest <https://gitingest.com/>`_

    * gitingest 是一个开源工具，可以将 Git 仓库中的代码和文档转换为适合大语言模型（LLM）使用的格式，
      以便更好地进行代码理解、生成和自动化任务。

