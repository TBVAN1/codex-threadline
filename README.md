# Threadline

**让长期研究的会话标题记住关键进展。** Threadline 是一个 Codex 桌面端插件，用创建日期、稳定的研究主题和最近一次重要结果标记会话。中途问一个问题、读一篇论文或查看任务状态，标题保持原样。

## 从初始会话到跨周接续

以下是虚构的研究示例。每行的两个标题属于同一项研究，分别来自首次工作和后来新开的会话。

| 领域 | 初始会话 | 接续会话 |
| --- | --- | --- |
| 天文学 | 03.02 - 系外行星凌星搜索 - 筛出 14 个候选信号 | 03.16 - 系外行星凌星搜索 - 排除 9 个食双星信号 |
| 数字人文 | 06.05 - 清代地方志地名考证 - 完成旧地名索引 | 06.24 - 清代地方志地名考证 - 确认 37 处同名异地 |
| 城市气候 | 08.11 - 街道树冠降温效应 - 完成三城区测温校准 | 09.03 - 街道树冠降温效应 - 午后温差中位数为 1.4°C |
| 计算机系统 | 11.07 - 图查询缓存优化 - 建立延迟基线 | 11.19 - 图查询缓存优化 - P99 延迟降低 18% |

同一个会话跨天继续时，日期始终是创建日。以天文学为例：

| 时间 | 本轮发生的事 | 侧边栏标题 |
| --- | --- | --- |
| 03.02 | 跑完第一轮筛选 | 03.02 - 系外行星凌星搜索 - 筛出 14 个候选信号 |
| 03.03 | “请解释这篇 paper 里的相位折叠方法” | 保持原题 |
| 03.04 | “复核任务跑到哪了？” | 保持原题 |
| 03.06 | 完成仪器噪声复核 | 03.02 - 系外行星凌星搜索 - 14 个信号通过噪声复核 |

在新会话中说明“接着做上次的系外行星凌星搜索，排查食双星”，有助于模型识别接续关系。主题可以沿用，进展只记录新会话中有依据的结果。

### 从对话中途分叉

从任意一轮 fork 后，Threadline 优先用**分叉后你发出的第一条消息**确定新主题。分叉本身不会触发改名。比如从行星观测项目中单独研究光谱校准：

| 阶段 | 消息或成果 | 标题 |
| --- | --- | --- |
| 父会话 | 完成木星观测 | 03.02 - 行星观测 - 已完成木星观测 |
| 03.09 分叉后的第一问 | “请解释木星大气氨气光谱的校准方法” | 问答阶段保持原题 |
| 03.10 分叉后取得进展 | 完成三组标定并复核误差 | 03.09 - 木星氨气光谱校准 - 三组标定通过复核 |

插件比较父子会话的轮次 ID，跳过共同历史。即使首问命中跳过规则，首次达到里程碑时仍会参考它。再次分叉从最新的分叉点重新定位。分叉首次命名不匹配其他会话的候选标题，后续更新沿用分叉自己的主题。

## 安装

需要 Codex 桌面端，以及 Hook 环境中可用的 Python 3.9+ 和 Codex CLI。Python 只用标准库。默认模式使用当前对话模型和桌面端的 `set_thread_title` 工具，无需另配 API 密钥。

```sh
git clone https://github.com/TBVAN1/codex-threadline.git
cd codex-threadline
settings="${CODEX_HOME:-$HOME/.codex}/threadline"
mkdir -p "$settings"
cp -n plugins/threadline/config.ini "$settings/config.ini"
codex plugin marketplace add "$PWD"
codex plugin add threadline@codex-threadline
```

保留本地仓库作为插件源。打开桌面端 **Settings → Hooks**，查看并信任 Threadline 的 `UserPromptSubmit` 和 `Stop`。如果列表尚未刷新，请重启桌面端后打开新会话。安装后不会批量改写旧会话。

## 用自己的规则决定何时改名

编辑 `~/.codex/threadline/config.ini`，保存后下一轮生效。设置了 `CODEX_HOME` 时使用其下的 `threadline/config.ini`。下面是一套偏向论文写作的配置，完整默认值见 [config.ini](plugins/threadline/config.ini)。

```ini
[titles]
mode = desktop
template = {date} - {core} - {current}
date_format = %m.%d
lookback = 12
skip_prefixes = 请解释, 请问, Explain
update_when =
    只追踪长期研究。首次和后续改名都必须满足以下任一条件。
    完成一章、得到经过复核的实验结论、正式投稿或收到审稿结果。
    不记录文献问答、单句润色、任务计划或等待状态。
rules =
    主题用论文的研究对象和方法名。进展写章节号或最重要的结论。
    保留术语原文和数值，避免泛泛的「已完成」。
```

- `skip_prefixes` 是硬跳过规则。忽略开头空白和英文大小写。命中后即使后文还要求执行任务，也跳过本轮命名。用英文逗号分隔，留空关闭。
- `update_when` 让模型判断是否值得更新。默认只记录长期工作的里程碑。模型可能误判，尤其是没有说明任务背景时。
- `rules` 控制措辞。`template` 中的 `{date}`、`{core}` 和 `{current}` 各保留一次，用固定文字分隔。跨年可用 `date_format = %Y.%m.%d`。
- `lookback` 限定普通新会话首次命名参考的最近会话数，设为 0 关闭。只参考相同工作目录、项目归属匹配的旧标题。新会话首次落盘前尚无项目归属时只匹配未分组的旧标题。
- 要固定标题，给标题加 `!` 前缀。已记录的标题被手动改成其他格式时，插件会停止建议改名。符合模板的手动标题可能被记入历史。首次接管前插件无法区分普通手改标题和自动标题。

## 找回被新进展替换的标题

在仓库根目录搜索历史标题中的连续文字，忽略大小写。

```sh
python3 plugins/threadline/threadline.py "候选信号"
```

每一条命中都附有更新时间和可打开原会话的 [桌面端链接](https://learn.chatgpt.com/docs/reference/commands)。搜索只覆盖启用后记录的标题，不检索对话正文。

## 工作方式与数据范围

**默认 desktop 模式**使用 [UserPromptSubmit Hook](https://learn.chatgpt.com/docs/hooks) 将命名规则、当前标题和首次命名的候选标题等信息加入当前模型上下文。是否调用改名工具由当前模型决定。没有该工具时跳过改名。异步 Stop Hook 读取标题，将符合模板的新标题记录到本地。标题相同不重复记录。

**可选 api 模式**适合希望单独指定命名模型的用户。将 `mode` 改为 `api`，在 `[model]` 配置支持 JSON 对象输出的 Chat Completions 端点。默认示例使用本地 Ollama。需要鉴权时，`key_env` 指定桌面端可见的环境变量名。不要将密钥写进仓库。

此模式在异步 Stop Hook 中判断。除命中跳过规则等情况外，每轮向指定端点发送命名规则、用户文本末尾最多 1,600 字符、最后回复末尾最多 2,400 字符和上次主题与进展。首次还包括首条请求预览的前 500 字符和候选标题等信息。使用远程服务会外发这些数据且可能产生费用。只有明确返回 `update: true` 且标题改变时，插件才通过 [Codex App Server](https://learn.chatgpt.com/docs/app-server) 写入新标题。

分叉首次命名时，两种模式都用分叉后首问的前 500 字符替代父会话预览和候选标题。两种模式都将标题、主题、进展和更新时间保存到 `$CODEX_HOME/threadline/history/<thread-id>.jsonl`。删除会话或卸载插件不会清除这份本地索引。

## 卸载

```sh
codex plugin remove threadline@codex-threadline
codex plugin marketplace remove codex-threadline
```

[MIT License](LICENSE) · [插件源码](plugins/threadline/threadline.py)
