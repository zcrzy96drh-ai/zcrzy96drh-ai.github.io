---
title: "让几个模型开一场会：多智能体对话协同平台"
date: "2026-11-30"
draft: false
summary: "把几家大模型放进同一场讨论，让它们互相挑毛病。发言权怎么定、身份怎么藏、长会话怎么不爆炸——以及三个只有真跑才暴露的坑。"
ShowToc: true
---

## 核心功能与演示

- **自由讨论**：主持人控场，成员轮转，随时可插话、点名、暂停、修正某条发言
- **任务调派**：目标拆成看板任务，按成员的能力与成本评级派单，逐项验收
- **辩论模式**：正反方严格交替，裁判阶段小结加终局评分
- **人机混合**：人类作为成员之一参与讨论
- **匿名盲评**：所有成员只以显示名互称，互相不知道对方是哪个模型
- **全链路留痕**：每次发言、每个选人决策、每笔 token 消耗都落库，可回放可导出

{{< figure src="/images/multi-agent/01-overview.webp" caption="群聊主界面：中间是讨论流，右侧是任务看板，底部是插话与指令输入区" >}}

{{< figure src="/images/multi-agent/02-task-board.webp" caption="任务调派：右侧看板显示每个任务的状态，主持人逐项验收" >}}

## 技术架构

整体是「FastAPI 后端 + SSE 流式推送 + SQLite 落库 + 原生 JS 单页前端」，核心难点在中间那层群聊引擎。

```
web/index.html          单页前端（会话、看板、设置）
routers/                chat / admin / files / knowledge / skills / pages
chat_engine.py          选人决策、流式调用、失败重试
engine/
  groupchat_run.py      群聊主循环：消息流、标记解析、落库
  prompts.py            全部提示词模板（单一来源）
  identities.py         身份映射与 token 估算
agent_prune/            上下文裁剪（4 种策略）
monitor/                用量记账、告警、健康检查、回放
```

三处关键设计：

**发言权是显式状态机，不是模型自觉。** 见下方代码。

**协议标记替代 function-calling。** 国产模型对工具调用支持参差不齐，所以状态同步全部走自然语言标记——【讨论结束】【任务-N-完成】【转交】。模型只要会写字就能参与。

**裁剪不花钱。** 长会话的 token 是二次增长的，但裁剪本身如果调用模型，等于用成本换成本。所以四种裁剪策略全部是纯规则计算。

## 开发过程（复盘式）

### 第一步：先让七个模型能说话

最初的版本只有轮转：一人一句，说满 N 轮结束。跑通了才发现问题——没有主持人，讨论会发散；没有结束条件，有时候永远轮不到收尾。

于是加入主持人角色，给它三条职责：开场、判断谁该接话、收尾总结。主持人本身也是一个模型，用提示词约束行为。

### 第二步：发言权从「轮转」升级为「分层决策」

轮转太机械。讨论的节奏不该是均匀的——有的模型刚说完别人的观点，这时候该让它接；有的模型一直在附和，该让别人说。

所以把「谁下一个发言」做成一个分层决策函数，每一层有明确的进入条件，不靠提示词里写「请自觉」。

### 第三步：匿名

第一场讨论跑完，发现模型会慕强：只要第一个发言的「听起来很权威」，后面几个就纷纷附和。这种倾向在提示词里写「请独立思考」压不住，只能动协议。

### 第四步：可观测

讨论跑多了，需要知道「这一场花了多少钱」「哪个模型经常失败」。于是每一笔调用都记账：模型、输入输出 token、耗时、成本。失败单独统计，连续失败三次的成员移出当前讨论的候选。

{{< figure src="/images/multi-agent/03-dashboard.webp" caption="监控面板：token 消耗、调用延迟、失败统计" >}}

### 第五步：体验层的十几轮打磨

实机使用后积累了一批反馈，基本都是「看起来能用、用起来别扭」那类：

- 删除会话和停止讨论没有确认，误点就没了
- 移动端右栏抽屉挡住内容，需要遮罩层
- 流式输出时气泡高度抖动，读起来累
- 失败横幅不常驻，错过就不知道刚才发生了什么
- 空状态显示「暂无数据」，和「加载失败」长一个样

最后一条最要命。用户看到「暂无数据」会以为是空的，实际上可能是接口静默失败了。后来把所有空态都分成两种：真的没有，和加载失败。

## 关键难点与解决

### 一、发言权：分层决策而不是轮转

```python
def select_next_speaker(ctx, last_speaker, groupchat):
    """纯选人决策：返回下一位发言 Agent 或 None（结束群聊）。

    优先级：用户终止 > 人类插话→主持人 > 暂停等待 > 终止条件
    > @mention 定向 > 主持人介入（节奏/预算/兜底） > 轮转（未发言优先→发言最少）
    """
    msgs = groupchat.messages

    if ctx.cancel():
        ctx.end("用户手动终止")
        return None

    # ── 强制指令（directive）最高优先级，立即分发并让主持人执行 ──
    if getattr(ctx, "drain_directives", None) and ctx.drain_directives():
        if ctx.moderator:
            return ctx.choose(ctx.moderator, "directive", "人类强制指令→主持人执行")

    # ── 暂停：选人边界生效；暂停期间插话留在队列，resume 后再注入 ──
    ctx.wait_paused()
```

再往下是结束条件、@提及定向、主持人介入、轮转兜底。代价是函数很长，好处是任何一次选人都有据可查——`ctx.choose()` 落库时会记录走的是哪条分支、理由是什么。回放一场讨论，能看到的不只是谁说了什么，还有系统当时为什么这么选。

### 二、@点名要能容忍模型的排版习惯

主持人被要求用「@显示名 | 任务-N | 要求」的强格式点名。但模型不会老实照做——实测出现过 `@🔥 星火`、`@Kimi：`、`@Kimi|任务-2` 各种写法。

早期版本解析不到名字，导致「主持人点了名，但没人接任务」。修法是在取 token 之前先剥掉 @ 后的非文字字符：

```python
# 主持人常写成「@🔥 星火」「@Kimi：」「@Kimi|任务-2」
# ——@ 后紧跟的图标 emoji / 空格 / 全角标点剥离后再取点名 token，
# 并把常见全角标点与「|」纳入 token 边界
content = re.sub(r"@\W*", "@", content)
mentions = re.findall(r"@([^\s，。,.@【】：；！？、（）《》「」『』…|]+)", content)

if mentions:
    backends = []
    for t in mentions:
        t2 = t.strip()
        if t2.lower() in ("all", "全体", "全员"):
            backends.extend([b for b in ctx.valid_models if b not in backends])
            continue
        # 大小写不敏感匹配（@deepseek / @DeepSeek 均路由）
        b = ctx.brand_to_backend.get(t2) or ctx.brand_to_backend.get(t2.lower())
        if b and b in ctx.valid_models and b not in backends:
            backends.append(b)
    if backends and getattr(ctx, "set_mention_queue", None):
        ctx.set_mention_queue(backends)
```

### 三、匿名要做在协议层，不做在提示词层

分三层实现：

**第一层，身份映射。** 配置层维护 `backend → display_name` 的映射，所有发往模型的消息里只用显示名。

**第二层，系统侧输出脱敏。** 模型输出里出现厂商名就替换掉，但保留显示名白名单——否则主持人 @点名也会被清洗成「该成员」，点名失效。

```python
# 输出过滤兜底：模型名脱敏（提示词规则的系统侧保障，拦截→替换为"该成员"）
# 显示名白名单：主持人 @点名 是合法称呼，不脱敏（否则调派点名失效）
if self.is_debate:
    allowed = {d["brand"] for d in self.debate_display.values()}
    allowed.add("裁判")
else:
    allowed = set(self.brand_to_backend.keys())
content = sanitize_model_names(content, allowed_names=allowed)
```

**第三层，剥掉自我介绍前缀。** 模型很爱在开头加一句「deepseek：」或「我是千问」，提示词禁止了也不管用。兜底再剥一遍，只匹配开头，不动正文里的合法引用：

```python
self_brand = self._msg_identity(name).get("brand", name)
if self_brand and name != "moderator" and name != "moderator_summary":
    _esc = re.escape(self_brand)
    _pat = re.compile(
        r'^\s*(?:我是)?\s*' + _esc + r'\s*[：:\-—]+\s*'
        + r'|^\s*我是\s*' + _esc + r'\s*[，,。:：]?\s*'
        + r'|^\s*作为\s*' + _esc + r'\s*[，,]?\s*',
        flags=re.IGNORECASE)
    content = _pat.sub('', content, count=1)
```

匿名之后，同样的模型组合，反驳的比例明显提高。

### 四、协议标记的滥用要防

用标记替代工具调用有一个副作用：模型会借「人类」的名义给自己的更正加权威。实测遇到过一次——某模型把自己的一条修正包装成【人类修正】，另一个模型真的当作人类意见采信了。

修法是把成员输出里的这个标记中性化：

```python
# 成员冒用【人类修正】标记——模型借「人类」名义给自己的更正加权威
# 成员输出一律把该标记中性化为「更正」；正式的系统注入不在此分支
if name != (_mod_name or session_mod_name.get(self.sid, "moderator")):
    content = re.sub(r"【人类修正[^】]{0,30}】", "更正", content)
```

### 五、长会话裁剪：不花钱的那一种

```python
class TokenBudgetStrategy(PruneStrategy):
    """Token 预算：从最新消息往前加，直到达到 token 上限"""

    def __init__(self, budget_ratio: float = 0.8):
        # budget_ratio: 占 max_tokens 的比例，留给 system prompt 和 response
        self.budget_ratio = budget_ratio

    def prune(self, messages, max_tokens, system_message=""):
        budget = int(max_tokens * self.budget_ratio)
        sys_tokens = estimate_tokens(system_message)
        available = budget - sys_tokens

        kept, total = [], 0
        for msg in reversed(messages):
            tok = estimate_tokens(str(msg.get("content", "")))
            # 负预算/单条超大消息不再整条丢弃——
            # 至少保留最近一条，避免裁剪后上下文为空
            if total + tok > available and kept:
                break
            kept.insert(0, msg)
            total += tok
        return kept
```

`and kept` 是刻意留的。早期版本在预算为负时会把上下文裁空，模型收到一个只有系统提示词的请求，回复质量断崖式下跌——而这个问题在短会话里完全看不出来。

### 六、三个只有真跑才暴露的坑

**流式连接的跨轮次污染。** 前端刷新后把「最后收到的帧号」清零，服务端按零号全量回放缓冲——连上一轮的结束帧也回放了。前端收到结束帧就关连接，表现是：同一会话发第二条消息，界面立刻弹出上一轮的「讨论结束」。这个问题在单轮测试里永远发现不了，最后是写脚本直接驱动接口才复现。

**正则回溯。** 安全检测里有一条邮箱规则，写法是常见的 `[\w.-]+@[\w.-]+\.\w+`。正常文本没问题，但遇到长串不含 @ 的字符，回溯是平方级的：

```python
# 邮箱 pattern 限长：`[\w.-]+` 无界量词在无 @ 长串上是 O(n²)
# （实测 50KB=12.4s，1MB 可楔死整个服务）；限长 + need="@" 预过滤双保险
(re.compile(r"[\w.-]{1,64}@[\w.-]{1,64}\.\w{1,24}", re.I), "low", "邮箱地址", "@", None),

_SCAN_MAX = 20000  # 单条内容最多扫描前 20K 字符，防超长回溯
```

50KB 消息能让服务卡住十几秒，CPU 打满，连终止信号都杀不掉——事件循环已经被饿死。修法是三件事一起做：量词限长、特征字符预过滤、扫描长度截断。单做限长不够，长文本本身还是会被完整扫一遍。

**测试桩把真实链路挡住了。** 好几个功能单元测试全绿，真跑讨论就出问题——因为测试把整个群聊运行函数替换成了桩，问题恰好出在被替换的那一段。后来立了条规矩：凡是打桩的地方，就是风险最高的地方。

## 测试与部署

测试是自建的断言器，不是 pytest——没有依赖，全部在临时库里跑，不碰生产数据：

```bash
python3 tests/run_all.py
```

六个测试文件，覆盖引擎行为、路由冒烟、审计回归、知识库、打包链路、安全加固。当前的通过情况我在 README 里如实标注：一千二百余项断言，其中十余项是后续 UI 改动后未同步的旧断言。

部署就是本地起服务：

```bash
cd 项目根
./venv/bin/python3 server.py --port 8899 --no-browser
```

有两条纪律是踩坑之后写进流程的：

- **后端改动必须重启才生效**，重启必须三连验证：杀进程 → 确认端口空闲 → 看新进程 pid
- **跑测试必须在干净环境**——不带代理、不带上游 API Key，否则测试会绕过 mock 打真上游

## 总结与未来规划

这个版本是完整形态：四种协作模式、七家厂商接入、打包授权体系都在。

后面的事分两条线走：一条是把平台开源出去（见下一篇），另一条是继续打磨开发版里没开源的部分——辩论模式的裁判终审、人机混合的席位管理。

---
