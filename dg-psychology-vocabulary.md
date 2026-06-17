# 东官的单词本 - 实施方案

> **当前版本**: 20260616（版本号使用日期格式 yyyymmdd）
> **最后更新**: 2026-06-16

## 变更记录

### 20260616
- 新增 Charles Rycroft《A Critical Dictionary of Psychoanalysis》精神分析词汇（第16个分类「精神分析」，~500-600词）
- 所有词汇新增 `definition` 字段（英文语句释义）和 `source` 字段（词源标记：penguin/apa/rycroft）
- 单词库 UI 重构：卡片简化显示（仅英文+中文），点击弹 Sheet 展示完整信息
- 修复搜索栏输入即消失 bug（拆分 Shell/List 渲染）
- 修复分类标签滚动点击后跳回起始 bug（DOM 不复建，CSS class 切换）
- 版本号改为日期格式 yyyymmdd
- 增强版本升级提示弹窗

### v1.0.0
- 初始版本，基础功能实现

---

## Context

用户需要一个可在手机上打开的纯静态 HTML 页面用于背单词。核心需求：
1. 单词中英文示意展示（单词库），支持分类筛选
2. 每日背单词任务 + 两种题型（英选中、中输英）完全随机打乱
3. **单词剔除机制**：每日任务中遇到已掌握的单词可直接跳过，系统自动补充新词填满每日目标
4. 单文件、无后端、localStorage 持久化、移动端优先
5. **必须适配 iOS Safari**（iPhone 真机浏览器）
6. **单词来源**：心理学专业词汇（几乎全量），以 JSON 格式内嵌于 HTML，包含英文、中文释义、分类（如心理学流派/词根等）

---

## 技术栈

- 单 HTML 文件，内嵌 CSS + JS
- 零外部依赖（无框架、无 CDN），完全离线可用
- localStorage 做数据持久化
- CSS 自定义属性做主题，移动端优先响应式布局
- Vanilla JS，模块化对象组织代码

---

## 数据模型

### 1. 单词 (words)
```js
{
  id: "w_1718000000000",       // 唯一ID（时间戳生成）
  english: "behaviorism",
  chinese: "行为主义",
  category: "心理学流派",       // 分类（流派/词根/研究方法等）
  mastery: 0,                   // 掌握度 0-5，新增为0
  correctCount: 0,              // 历史正确次数
  incorrectCount: 0,            // 历史错误次数
  lastReviewed: null,           // 上次复习时间戳
  createdAt: 1718000000000      // 添加时间
}
```

分类体系（参考 The Penguin Dictionary of Psychology + APA Dictionary，细分为 15 个类别）：

| # | 分类 (Category) | 估计词数 | 说明 |
|---|---|---|---|
| 1 | 心理学流派与理论 | ~200 | behaviorism, cognitivism, psychoanalysis, humanism, structuralism, functionalism... |
| 2 | 研究方法与统计 | ~200 | hypothesis, variable, correlation, ANOVA, validity, reliability, confounding, randomization, meta-analysis... |
| 3 | 认知心理学 | ~300 | perception, attention, memory, reasoning, metacognition, schema, priming, chunking... |
| 4 | 感觉与知觉 | ~150 | threshold, sensory adaptation, psychophysics, Gestalt, illusion, synesthesia... |
| 5 | 学习与记忆 | ~150 | conditioning, reinforcement, extinction, habituation, LTM/STM, forgetting curve... |
| 6 | 情绪与动机 | ~150 | emotion, arousal, intrinsic/extrinsic motivation, empathy, affect, anhedonia... |
| 7 | 人格心理学 | ~150 | trait, temperament, extraversion, neuroticism, self-efficacy, locus of control, Big Five... |
| 8 | 社会心理学 | ~200 | conformity, obedience, attribution, stereotype, cognitive dissonance, bystander effect... |
| 9 | 发展心理学 | ~150 | attachment, scaffolding, puberty, object permanence, zone of proximal development... |
| 10 | 变态与临床心理学 | ~300 | depression, anxiety disorder, schizophrenia, PTSD, OCD, bipolar, comorbidity, DSM... |
| 11 | 神经科学与生物心理学 | ~200 | neuron, synapse, neurotransmitter, dopamine, amygdala, prefrontal cortex, EEG, fMRI... |
| 12 | 心理测量与评估 | ~150 | IQ, standardization, norm, percentile, Likert scale, psychometrics, reliability, validity... |
| 13 | 心理药理学 | ~100 | serotonin, dopamine, SSRI, agonist, antagonist, psychopharmacology, placebo... |
| 14 | 词根词缀 | ~100 | psych-, -ology, cogn-, neur-, percept-, affect-, -phobia, -mania, a-/an-, hyper-, hypo-... |
| 15 | 其他与跨学科 | ~200 | placebo, bias, heuristics, mindfulness, resilience, IQ, artificial intelligence, linguistics... |
| **合计** | | **~2,500-3,000** | |

词汇整理参考来源：
- The Penguin Dictionary of Psychology (4th ed., ~17,000 entries) — Arthur S. Reber, Rhianon Allen & Emily S. Reber
- APA Dictionary of Psychology (2nd ed., ~25,000 entries) — Gary R. VandenBos, Editor in Chief
- OpenStax Psychology 2e Glossary
- Cambridge / Oxford psychology textbook glossaries

### 2. 设置 (settings)
```js
{
  dailyGoal: 10,                // 每日背词数，默认10
  reviewRatio: 0.3,            // 每日任务中复习词占比（0-1）
  filterCategories: [],         // 筛选分类（空=全部），用户可限定只背某些分类的词
}
```
注：不再需要 quizMode 设置——每轮测验始终包含英选中+中输英两种题型，随机打乱。

### 3. 每日进度 (dailyProgress)
```js
{
  date: "2026-06-10",           // 日期 YYYY-MM-DD
  wordIds: ["w_xxx", ...],      // 当天抽取的N个单词ID
  questionQueue: [              // 随机打乱后的题目队列（N×2 题）
    { wordId: "w_xxx", mode: "en2cn" },
    { wordId: "w_yyy", mode: "cn2en" },
    ...
  ],
  currentIndex: 0,              // 当前做到第几题（0-based）
  completed: false,             // 是否完成全部题目
  results: [                    // 每道题的答题记录
    { wordId: "w_xxx", mode: "en2cn", correct: true, userAnswer: "...", timestamp: ... },
    ...
  ],
  startedAt: 1718000000000,
  completedAt: null
}
```

### 4. localStorage key 设计
- `vocab_words` — 单词数组 JSON（含 mastery、进度等用户数据）
- `vocab_settings` — 设置对象 JSON
- `vocab_daily` — 每日进度对象 JSON（仅保留当天+最近7天）
- `vocab_quizState` — 当前进行中的测验状态（支持中断恢复）
- `vocab_version` — 用户上次运行时的版本号字符串（如 "v1.0.0"）

### 5. 多用户数据隔离（重要）

**天然隔离机制**：
- HTML 文件是纯静态的，**仅包含代码和内置词库 JSON**，不嵌入任何用户进度数据
- 用户的学习进度、答题记录等全部存在**各自浏览器 localStorage** 中
- 你用了 10 天后发 HTML 给同学 → 同学打开 → 他浏览器上没有你的 localStorage → **全新初始状态**
- 同一个手机上，不同浏览器（Safari vs Chrome）也是独立存储

**需要处理的边界情况**：
- 同一台手机 + 同一浏览器：多人共用时会串数据 → 方案中已有「重置所有数据」按钮，新用户可以一键清空
- 首次加载检测：如果 localStorage 中无 `vocab_words`，自动导入内置心理学词库；如果已有，保留用户数据不动（不会覆盖用户已背的进度）
- 文件更新场景：用户拿到新版 HTML（词库扩充了），但 localStorage 中已有旧数据 → 需要「导入词库更新」功能，只追加新词不覆盖已有进度

### 6. 版本管理

采用 **Semantic Versioning（语义化版本）**，版本号格式 `vMAJOR.MINOR.PATCH`：

| 版本号位置 | 说明 |
|-----------|------|
| HTML `<meta name="app-version" content="v1.0.0">` | 文件内置版本号 |
| localStorage `vocab_version` | 用户上次运行时看到的版本 |

**版本比对逻辑**（页面加载时执行）：
1. 读取 HTML 内置版本号 `builtinVersion`
2. 读取 localStorage 中的 `vocab_version`（`storedVersion`）
3. 如果 `storedVersion` 不存在 → 首次使用，导入词库，写入版本号
4. 如果 `storedVersion < builtinVersion` → 检测到新版！弹出提示「词库已更新，是否导入新增词汇？」→ 用户确认则对比内置词库与本地词库，仅追加新词（按 id 去重）
5. 如果 `storedVersion === builtinVersion` → 正常运行

**版本号变更规则**：
- **MAJOR**（如 v2.0.0）：重大 UI 重构、数据模型不兼容变更
- **MINOR**（如 v1.1.0）：新增功能、词库大幅扩充
- **PATCH**（如 v1.0.1）：Bug 修复、词库小修正

初始版本：**v1.0.0**

---

## UI 架构：底部 Tab 导航（4个Tab）

```
┌─────────────────────────────┐
│        内容区域              │
│    (根据 Tab 切换)           │
│                             │
├─────────────────────────────┤
│  📖单词库  │ 🎯背单词 │ 📊统计 │ ⚙️设置 │
└─────────────────────────────┘
```

### Tab 1: 单词库 📖
- 顶部搜索框（支持中/英文搜索）
- **分类筛选标签栏**：横向滚动的分类标签（全部 / 心理学流派 / 认知过程 / ...），点击筛选
- 单词列表（卡片式，显示英文 + 中文 + 分类标签 + 掌握度星级）
- 右上角 "+" 按钮添加新词
- 点击单词卡片可编辑/删除
- 空状态提示：「还没有单词，点击 + 添加」
- 底部显示「共 X 个单词（Y 个分类）」
- 支持按分类/掌握度排序

### Tab 2: 背单词 🎯 （核心）
- **未开始状态**：
  - 今日目标进度环（如 0/10 词，共 20 题）
  - "开始背单词" 大按钮
  - 显示今日词数、总题数、预计用时
  - 如果今日已完成，显示「今日任务已完成 ✅」+ 成绩回顾
- **答题中状态**：
  - 进度条（第 X/20 题）
  - 题型标识（「英选中」/「中输英」标签）
  - 单词卡片区域
    - 英选中模式：大字显示英文，4个中文选项按钮
    - 中输英模式：显示中文，输入框 + 提交按钮（支持回车提交）
  - 答对/答错即时反馈动画（绿色弹跳 / 红色抖动 + 显示正确答案）
  - 「跳过」按钮（不扣 mastery，该题移到队尾，稍后再答）
  - **「已掌握 🔇」按钮**（表示这个词已经完全会了，直接将该词 mastery 设为5，从当前任务中移除该词的所有题目，并从词库中自动补充一个新词+其2道题，维持每日目标数不变）
- **完成状态**：
  - 成绩单：正确数/总题数、正确率
  - 错词回顾列表（按单词聚合，显示每种题型的答题情况）
  - 「再来一组」按钮（额外复习，不影响每日任务完成状态）
  - 庆祝动画 🎉

### Tab 3: 统计 📊
- 连续打卡天数
- 累计学习单词数
- 本周/本月学习进度柱状图（纯CSS实现）
- 掌握度分布（0-5级各多少词）
- 正确率趋势

### Tab 4: 设置 ⚙️
- 每日背词数设置（步进器 5-50，步长5）
- 复习比例滑块（0% - 50%）
- 分类筛选：多选标签，可选择只背某些分类的单词（空=全部）
- **词库更新**：如果内置 JSON 有新增单词而本地没有，一键追加导入（保留已有学习进度）
- 导出/导入数据（JSON 文件，方便备份迁移）
- **重置所有数据**（二次确认，方便新用户从零开始）

---

## 测验算法

### 每日选词策略
1. 如果设置了分类筛选 `filterCategories`，仅从指定分类中选词
2. 从词库中按 `lastReviewed` 排序，取最久未复习的 N 个词作为「复习候选」
3. 从 `mastery < 3` 的词中随机取 M 个作为「新学候选」
4. 每日任务 = reviewRatio × dailyGoal 个复习词 + 剩余新词
5. 如果词库总数不足 dailyGoal，则全部加入

### 题目生成（核心变化）
1. 选定 N 个单词后，为每个词生成 2 道题：1道英选中 + 1道中输英
2. 将所有 N×2 道题放入队列，使用 Fisher-Yates 算法**完全随机打乱**
3. 用户按打乱后的顺序逐题作答，同一单词的两道题可能出现在不同位置
4. 每题即时判分：
   - 英选中：正确 mastery+1（上限5），错误 mastery-1（下限0）
   - 中输英：忽略大小写和首尾空格比较，判分规则同上
5. 更新 correctCount/incorrectCount 和 lastReviewed

### 英选中干扰项生成
- 正确答案 + 3个干扰项
- 干扰项从同分类中随机选（优先），分类不足时从全词库补充
- 保证4个选项互不相同

### 错词强化
- 答错的词（无论是哪种题型）在当前轮次所有题目结束后，重新生成2道题加入队列末尾

### 单词剔除与补充机制（"已掌握"）
- 用户在答题过程中点击「已掌握 🔇」按钮
- 该词 **mastery 直接设为 5**（完全掌握）
- 从当前 questionQueue 中**移除该词的所有题目**（可能1道或2道，取决于当前进度）
- 从词库中**自动选取1个替补新词**（优先选 mastery 最低、lastReviewed 最久的）
- 为替补词生成2道题（1英选中+1中输英），**随机插入**队列剩余位置
- 保证每日任务目标词数不变（依旧是 N 个不同的词）
- 更新 wordIds 列表：移除旧词ID，加入替补词ID

---

## 代码架构

```js
// 全局命名空间
const VocabApp = {
  // === 数据层 ===
  data: {
    words: [],
    settings: { dailyGoal: 10, ... },
    dailyProgress: null,
    quizState: null,
  },

  // === 存储层 ===
  storage: {
    load(key),
    save(key, data),
    exportAll(),      // 导出 JSON
    importAll(json),  // 导入 JSON
  },

  // === 单词管理 ===
  words: {
    add(english, chinese, category),
    update(id, data),
    delete(id),
    search(query),           // 中英文搜索
    getByCategory(category), // 按分类筛选
    getCategories(),         // 获取所有分类列表及计数
    getReviewCandidates(count, categories),
    getNewCandidates(count, categories),
  },

  // === 测验引擎 ===
  quiz: {
    initDailyTask(),              // 选词 + 生成N×2道题 + 随机打乱
    getCurrentQuestion(),         // 获取当前题目（含题型标识）
    submitAnswer(answer),         // 统一提交（自动判断英选中/中输英）
    skipQuestion(),               // 跳过当前题（移到队尾）
    markMastered(wordId),         // 已掌握：移除该词所有题目 + 补充新词 + 维护 wordIds
    nextQuestion(),               // 移动到下一题
    getResults(),                 // 获取本轮成绩（按单词聚合）
    getWrongWords(),              // 获取错词列表
    saveState(),                  // 保存进度（防中断）
    restoreState(),               // 恢复进度
  },

  // === UI 渲染 ===
  ui: {
    switchTab(tabName),
    renderWordBank(),
    renderQuiz(),
    renderStats(),
    renderSettings(),
    showToast(msg),
    showConfirm(msg) -> Promise<boolean>,
  },

  // === 初始化 ===
  init() {
    // 加载数据 → 渲染UI → 绑定事件
  }
};
```

---

## CSS 设计要点

- CSS 自定义属性：`--primary`, `--success`, `--danger`, `--bg`, `--card-bg`, `--text`, `--border-radius`
- 移动端视口：`viewport: width=device-width, initial-scale=1.0`
- 安全区域适配：`env(safe-area-inset-bottom)` 用于底部 Tab
- 触摸友好：按钮最小 44×44px，间距充足
- 卡片阴影 + 圆角，简洁现代风格
- 动画：答题反馈（抖动红色/弹跳绿色）、页面切换、进度条
- 深色模式支持（可选，后续迭代）：`prefers-color-scheme: dark`

## iOS Safari 适配要点（关键）

### 视口与安全区
- `<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no, viewport-fit=cover">`
- 底部 Tab 使用 `padding-bottom: env(safe-area-inset-bottom)` 避免被 iPhone 底部横条遮挡
- 顶部使用 `padding-top: env(safe-area-inset-top)` 适配刘海屏

### 触摸与交互
- 所有可点击元素 `min-height: 44px; min-width: 44px;`（Apple HIG 标准）
- 点击高亮：`-webkit-tap-highlight-color: transparent;`（自定义样式替代）
- 按钮添加 `touch-action: manipulation;` 避免 300ms 延迟
- 输入框 `font-size: 16px` 以上防止 iOS 自动缩放
- 滚动容器添加 `-webkit-overflow-scrolling: touch;` 实现惯性滚动

### 视觉适配
- 使用 `-webkit-appearance: none;` 重置表单元素（按钮、输入框在 Safari 中的默认样式）
- 安全区 CSS 变量需同时提供 fallback：`padding-bottom: 20px; padding-bottom: env(safe-area-inset-bottom, 20px);`
- iOS Safari 对 `backdrop-filter` 支持有限，优先用半透明背景色替代毛玻璃效果
- `position: fixed` + `100vh` 在 Safari 中有兼容问题（地址栏折叠影响视口高度），底部导航使用 `position: sticky` 或 JS 动态计算高度

### 存储
- localStorage 在 Safari 隐私模式下可能不可用，需 try-catch 包裹所有 localStorage 操作
- 如果 localStorage 不可用，降级为内存存储（本次会话有效）+ 提示用户导出数据

### 字体
- 中文使用系统默认字体栈：`-apple-system, BlinkMacSystemFont, "PingFang SC", "Helvetica Neue", sans-serif`
- 英文单词使用等宽/清晰字体，方便辨认拼写

### 图标
- 全部使用 Emoji 代替 SVG/Font 图标，避免加载外部资源，且 iOS 上渲染效果好
- 如：📖 单词库、🎯 背单词、📊 统计、⚙️ 设置、✅ 正确、❌ 错误、🔇 已掌握、⏭️ 跳过

---

## 内置单词：心理学专业词汇 JSON

以 JSON 数组形式内嵌在 HTML 的 `<script>` 标签中，作为初始数据加载到 localStorage（如果用户没有已有数据）。

**词汇量目标：约 2,500-3,000 个心理学核心专业术语**，覆盖 15 个分类，参考 The Penguin Dictionary of Psychology 和 APA Dictionary of Psychology。

### 文件大小评估
- 3,000 词 × 平均 ~150 字符/条 JSON ≈ **450-600KB**（原始 JSON）
- HTML + CSS + JS 框架 ≈ 50KB
- 总文件大小 ≈ **500-700KB**
- 在手机上通过文件或局域网打开，加载时间 < 1 秒，完全可接受
- 如果未来需要压缩，可考虑将 JSON 单独放在外部文件按需 fetch

### JSON 格式
```json
[
  {
    "id": "psy_001",
    "english": "behaviorism",
    "chinese": "行为主义",
    "category": "心理学流派与理论",
    "mastery": 0,
    "correctCount": 0,
    "incorrectCount": 0,
    "lastReviewed": null,
    "createdAt": 1718000000000
  }
]
```

### 各分类示例词汇（节选）

| 分类 | 示例词汇 |
|------|---------|
| 心理学流派与理论 | behaviorism 行为主义, cognitivism 认知主义, psychoanalysis 精神分析, humanism 人本主义, structuralism 结构主义, functionalism 功能主义, Gestalt psychology 格式塔心理学, existential psychology 存在主义心理学, positive psychology 积极心理学, eclecticism 折中主义 |
| 研究方法与统计 | hypothesis 假设, variable 变量, independent variable 自变量, dependent variable 因变量, confounding variable 混淆变量, correlation 相关, causation 因果, ANOVA 方差分析, meta-analysis 元分析, replication 可重复性, randomization 随机化, double-blind 双盲, ethnography 民族志, qualitative/quantitative 定性/定量 |
| 认知心理学 | perception 知觉, attention 注意, selective attention 选择性注意, divided attention 分配性注意, memory 记忆, working memory 工作记忆, long-term memory 长时记忆, encoding 编码, retrieval 提取, schema 图式, priming 启动, chunking 组块, metacognition 元认知, cognitive map 认知地图 |
| 感觉与知觉 | sensation 感觉, perception 知觉, absolute threshold 绝对阈限, difference threshold 差别阈限, sensory adaptation 感觉适应, psychophysics 心理物理学, Gestalt principles 格式塔原则, figure-ground 图形-背景, depth perception 深度知觉, visual illusion 视错觉, synesthesia 联觉, proprioception 本体感觉 |
| 学习与记忆 | classical conditioning 经典条件作用, operant conditioning 操作性条件作用, reinforcement 强化, punishment 惩罚, extinction 消退, spontaneous recovery 自然恢复, habituation 习惯化, sensitization 敏感化, observational learning 观察学习, forgetting curve 遗忘曲线, interference 干扰, amnesia 遗忘症 |
| 情绪与动机 | emotion 情绪, mood 心境, affect 情感, arousal 唤醒, intrinsic motivation 内在动机, extrinsic motivation 外在动机, empathy 共情, emotional intelligence 情绪智力, anhedonia 快感缺失, alexithymia 述情障碍, drive reduction 驱力降低, homeostasis 稳态 |
| 人格心理学 | personality 人格, trait 特质, temperament 气质, extraversion 外向性, neuroticism 神经质, openness 开放性, agreeableness 宜人性, conscientiousness 尽责性, self-efficacy 自我效能感, locus of control 控制点, self-actualization 自我实现, defense mechanism 防御机制 |
| 社会心理学 | conformity 从众, obedience 服从, compliance 顺从, attribution 归因, fundamental attribution error 基本归因错误, stereotype 刻板印象, prejudice 偏见, discrimination 歧视, cognitive dissonance 认知失调, bystander effect 旁观者效应, social loafing 社会懈怠, groupthink 群体思维 |
| 发展心理学 | attachment 依恋, secure attachment 安全型依恋, strange situation 陌生情境, scaffolding 脚手架, zone of proximal development 最近发展区, object permanence 客体永久性, conservation 守恒, egocentrism 自我中心, puberty 青春期, identity crisis 同一性危机, theory of mind 心理理论 |
| 变态与临床心理学 | depression 抑郁症, major depressive disorder 重性抑郁障碍, anxiety disorder 焦虑障碍, generalized anxiety disorder 广泛性焦虑障碍, panic disorder 惊恐障碍, phobia 恐惧症, agoraphobia 广场恐惧症, OCD 强迫症, PTSD 创伤后应激障碍, schizophrenia 精神分裂症, bipolar disorder 双相障碍, personality disorder 人格障碍, comorbidity 共病, DSM-5 精神障碍诊断与统计手册, cognitive behavioral therapy 认知行为疗法, psychotherapy 心理治疗 |
| 神经科学与生物心理学 | neuron 神经元, synapse 突触, axon 轴突, dendrite 树突, action potential 动作电位, neurotransmitter 神经递质, dopamine 多巴胺, serotonin 血清素, norepinephrine 去甲肾上腺素, GABA γ-氨基丁酸, glutamate 谷氨酸, amygdala 杏仁核, hippocampus 海马体, prefrontal cortex 前额叶皮层, hypothalamus 下丘脑, EEG 脑电图, fMRI 功能性磁共振成像, Broca's area 布洛卡区, Wernicke's area 韦尼克区 |
| 心理测量与评估 | psychometrics 心理测量学, intelligence quotient 智商, standardization 标准化, norm 常模, percentile 百分位数, Likert scale 李克特量表, reliability 信度, validity 效度, test-retest reliability 重测信度, internal consistency 内部一致性, construct validity 结构效度, criterion validity 效标效度, factor analysis 因素分析, MMPI 明尼苏达多项人格量表, Rorschach test 罗夏墨迹测验 |
| 心理药理学 | psychopharmacology 心理药理学, SSRI 选择性血清素再摄取抑制剂, SNRI 血清素去甲肾上腺素再摄取抑制剂, agonist 激动剂, antagonist 拮抗剂, dopamine hypothesis 多巴胺假说, placebo 安慰剂, placebo effect 安慰剂效应, tolerance 耐受性, withdrawal 戒断, dependence 依赖, neurotransmitter 神经递质 |
| 词根词缀 | psych- 心理/精神, -ology 学科/研究, cogn- 认知/知道, neur- 神经, percept- 感知, affect- 情感, -phobia 恐惧, -mania 躁狂/狂热, a-/an- 缺乏/无, hyper- 过度/高于, hypo- 不足/低于, -genic 产生/引起, somat- 身体, path- 疾病/痛苦 |
| 其他与跨学科 | placebo 安慰剂, bias 偏差, heuristics 启发式, mindfulness 正念, resilience 心理韧性, artificial intelligence 人工智能, linguistics 语言学, psycholinguistics 心理语言学, evolutionary psychology 进化心理学, forensic psychology 司法心理学, health psychology 健康心理学, sports psychology 运动心理学, consciousness 意识, free will 自由意志, nature vs nurture 先天与后天 |

---

## 实现顺序（7个阶段）

### 阶段 1：骨架搭建 + 心理学词汇 JSON
- HTML 结构（Tab 导航 + 4个内容区）
- CSS 基础样式（移动端布局、主题变量、Tab 样式）
- JS 初始化框架（命名空间、storage 模块、data 管理）
- **整理心理学专业词汇 JSON**（约 2,500-3,000 词，按 15 个分类，参考 Penguin Dictionary of Psychology + APA Dictionary），内嵌于 HTML
- localStorage 加载/保存（首次加载自动导入内置词库）
- 注意：词汇量较大（~600KB JSON），确保页面加载流畅，JSON 数据以紧凑格式存储

### 阶段 2：单词库模块
- 单词列表渲染（卡片式，显示分类标签和掌握度）
- 搜索过滤功能（中/英文）
- **分类筛选标签栏**（横向滚动标签，带计数）
- 添加新词（模态框/form，可选分类）
- 编辑/删除单词
- 空状态处理

### 阶段 3：设置模块
- 每日目标设置（步进器）
- 复习比例滑块
- **分类筛选**（多选标签，限定背词范围）
- 数据导出/导入（JSON 文件）
- 重置数据（二次确认）

### 阶段 4：背单词测验 — 选题与题目生成
- 每日任务初始化：选词 + 生成 N×2 道题 + Fisher-Yates 随机打乱
- 英选中干扰项生成（同分类优先）
- 题目队列管理和状态持久化

### 阶段 5：背单词测验 — 答题交互
- 英选中模式 UI（4选1卡片按钮）
- 中输英模式 UI（输入框 + 校验）
- 题型标签切换 + 进度条
- 答题反馈动画（绿色弹跳/红色抖动 + 显示正确答案）
- 跳过功能
- 完成页面和成绩单（按单词聚合展示）
- 错词重新加入队列

### 阶段 6：统计模块
- 连续打卡天数计算
- 累计学习数据统计
- 掌握度分布展示（按分类拆分）
- 简易柱状图（本周/本月学习量）

### 阶段 7：打磨优化
- 中断恢复（测验中关闭页面再打开自动恢复）
- 动画润色（页面切换、卡片翻转等）
- 边界情况处理（词库为空、目标大于词库、分类无词等）
- 移动端真机测试调整（iOS Safari / Android Chrome）

---

## 验证方式

1. 页面标题/顶部栏显示「东官的单词本」
2. 在桌面 Chrome 打开 HTML 文件，使用 DevTools 移动端模拟器测试
3. 验证首次加载自动导入心理学词库
3. 单词库：搜索、分类筛选、添加/编辑/删除单词流程完整
4. 设置每日目标 → 开始测验，验证题目随机打乱（同一单词两道题不在相邻位置）
5. 英选中和中输英两种题型均正确判分
6. 完成一轮测验后查看成绩单和错词回顾
7. 统计页面数据正确（打卡天数、掌握度分布、柱状图）
8. 导出数据 → 重置 → 导入数据，验证数据完整性
9. 测验中途关闭页面 → 重新打开 → 自动恢复答题进度
10. 在 iPhone Safari 真机上测试：底部安全区、滚动流畅度、输入框缩放、地址栏折叠影响
11. 测试"已掌握"功能：答题中跳过某个词 → 验证 mastery 变为 5 → 验证替补词加入 → 验证目标词数不变
12. localStorage 异常场景：Safari 隐私模式下降级为内存存储
