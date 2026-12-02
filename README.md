### 嗨，我是 V3teran 👋

白天写 Go，晚上教 AI 帮我找漏洞，凌晨三点研究 CI 为什么又红了。

```go
type V3teran struct {
	Role      string   // "写代码的人，偶尔也写 bug"
	Languages []string // Go, TypeScript, Python，以及对着编译器的长叹
	Fuel      string   // ☕ × n，n 和 deadline 成反比
	Hobby     string   // 看 AI 智能体以为自己在挖洞，其实在原地打转
	OnCall    bool     // true，连周末都是
}

func (v *V3teran) Debug() error {
	return errors.New("works on my machine")
}
```

#### 🔭 最近在折腾

- 让四个 LLM 智能体组队做渗透测试：一个出主意，一个干活，一个挑刺，一个盯着前三个别摸鱼。
- 教它们一件事：**没复现出来的漏洞不叫漏洞，叫猜想**。
- 和 race detector 维持着一段相爱相杀的关系。

#### 🧰 吃饭的家伙

**Go** · TypeScript / React · Python · PostgreSQL · Redis · Docker · Linux · Web 安全

#### 📜 个人信条

1. 测试全绿 ≠ 能用，得亲手点一遍才算数。
2. 注释可能会撒谎，代码不会（只是会让你哭）。
3. 只打授权的靶机。以及我自己的代码，天天打。

#### 🙋 常见问题

**问：AI 会抢安全工程师的饭碗吗？**
答：它目前还在为「这个按钮到底点没点上」纠结，大家先放心吃饭。

**问：你的 commit message 都是什么风格？**
答：`fix: 修复上一个 fix 引入的问题`

---

<sub>⚡ 如果你读到这里，说明你比我的智能体还有耐心。欢迎 star，也欢迎来提 issue 骂我（礼貌点）。</sub>
