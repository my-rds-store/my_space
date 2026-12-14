##################################################################
Claude Code 权限与 settings.json 配置
##################################################################

记录 Claude Code 权限相关的三种「最大放行」配置方式，以及各 settings
文件的作用域与优先级。

写在哪个文件
============

.. list-table::
   :header-rows: 1
   :widths: 46 28 26

   * - 文件
     - 作用域
     - 是否提交 git
   * - ``.claude/settings.json``
     - 本项目，团队共享
     - 提交
   * - ``.claude/settings.local.json``
     - 本项目，仅本人
     - 不提交（自动 gitignore）
   * - ``~/.claude/settings.json``
     - 所有项目
     - N/A

文件的优先级
============

优先级从高到低：

#. 企业托管策略 ``managed-settings.json``（Linux 位于 ``/etc/claude-code/``）
#. 命令行参数
#. ``.claude/settings.local.json``
#. ``.claude/settings.json``
#. ``~/.claude/settings.json``

要点：

* 叠加方向是 user → project → local：越靠后越「具体」，同名标量键（如
  ``defaultMode``）由高优先级文件覆盖低优先级文件
* 权限规则（``allow`` / ``ask`` / ``deny``）跨文件合并生效；同一条请求
  ``deny`` 命中优先于 ``allow``
* 新建的 ``.claude/settings.json`` 对已开着的会话不一定热加载（监听器只在
  会话启动时已有配置文件的目录上工作），写完建议重启会话验证

方案一：bypassPermissions —— 最彻底，一个键全放行
==================================================

.. code-block:: json

    {
      "permissions": {
        "defaultMode": "bypassPermissions"
      }
    }

* 等价于启动时加 ``claude --dangerously-skip-permissions``，所有权限弹窗全部跳过
* 首次生效时会弹一次确认对话框；想连这个都跳过，加顶层键
  ``"skipDangerousModePermissionPrompt": true``
* ``deny`` 规则仍然生效——想留一根保险丝可以顺便写一条，比如
  ``"deny": ["Bash(rm -rf /*)"]``
* ``defaultMode`` 合法值：``acceptEdits`` | ``auto`` | ``bypassPermissions`` |
  ``default`` | ``dontAsk`` | ``plan``

方案二：宽 allow 白名单 —— 日常推荐，力度可控
==============================================

.. code-block:: json

    {
      "permissions": {
        "defaultMode": "acceptEdits",
        "allow": [
          "Bash",
          "Read",
          "Edit",
          "Write",
          "NotebookEdit",
          "WebFetch",
          "WebSearch",
          "Agent",
          "TodoWrite"
        ],
        "additionalDirectories": ["/home/promote/somepath"]
      }
    }

要点：

* 裸工具名 = 该工具全部用法放行：``"Bash"`` 一条就等于任何 shell 命令都不再询问
* 文件类规则用路径形式按目录收紧：``Edit(docs/**)``、``Read(docs/**)``
  （写入类工具统一用 ``Edit(路径)`` 匹配）
* MCP 工具写 ``"mcp__服务器名"`` 放行整台服务器（全局 settings 里已有的
  ``mcp__pencil`` 就是这个格式）
* ``"enableAllProjectMcpServers": true`` 可自动批准项目 ``.mcp.json`` 里的服务器
* ``additionalDirectories`` 把权限范围扩到项目目录之外

方案三：不改文件，临时全放行
============================

.. code-block:: sh

    claude --dangerously-skip-permissions

只影响这一次会话，适合偶尔需要跑一批 adb/网络操作时用。
等价写法（新参数）：``claude --permission-mode bypassPermissions``。

.. admonition:: ★ Insight

    * 三个容易混淆的键各管一层：``allow`` / ``deny`` 管「哪条规则命中」，
      ``defaultMode`` 管「没命中时默认怎么办」，``sandbox`` 管「命令跑在什么
      隔离环境里」。``bypassPermissions`` 只解决弹窗，不改变沙箱行为——命令被
      沙箱拦截是另一层的事，由 ``sandbox`` 配置（如 ``allowUnsandboxedCommands``）
      和工具调用的 ``dangerouslyDisableSandbox`` 参数控制。
    * 有个名字很有欺骗性的模式：``dontAsk`` 听起来像「不再问」，实际语义是
      「把本来要弹窗的请求直接拒绝、绝不等人」——它是给无人值守会话减少阻塞用的，
      求「最多权限」千万别选它。
    * 设置文件按 user → project → local 顺序叠加，后写的覆盖先写的；但新建的
      ``.claude/settings.json`` 对已开着的会话不一定热加载，写完建议重启会话验证。
