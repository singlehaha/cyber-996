# 《赛博996》实施计划

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 构建一个基于Web的文字冒险游戏《赛博996》，包含3个章节，三资源管理系统（技术币/理智值/社交值），以及完整的场景引擎。

**Architecture:** 单页应用（SPA），所有代码内嵌在单个HTML文件中。使用模块化JavaScript架构，分离状态管理、资源系统、场景引擎、UI渲染和章节数据。

**Tech Stack:** HTML5, CSS3 (Flexbox/Grid, Animations), JavaScript ES6+ (原生，无框架), LocalStorage (存档)

---

## 文件结构

```
index.html
├── HTML结构
│   ├── 游戏容器 (#game-container)
│   │   ├── 资源栏 (.resource-bar)
│   │   ├── 场景区域 (.scene-area)
│   │   │   ├── 插图容器 (.illustration)
│   │   │   └── 文本容器 (.text-content)
│   │   └── 选项区域 (.choices-area)
│   │       └── 选项按钮 (.choice-btn)
│
├── CSS样式 (<style>)
│   ├── 全局样式（深色主题）
│   ├── 资源栏样式
│   ├── 场景区域样式
│   ├── 按钮样式
│   └── 动画（打字效果、淡入淡出）
│
└── JavaScript逻辑 (<script>)
    ├── 游戏状态模块 (gameState)
    │   └── 状态初始化、更新、重置
    │
    ├── 资源系统模块 (resourceSystem)
    │   ├── 更新资源
    │   ├── 检查危机状态
    │   └── 资源动画
    │
    ├── 场景引擎模块 (sceneEngine)
    │   ├── 加载场景
    │   ├── 显示场景
    │   └── 处理选择
    │
    ├── UI渲染模块 (uiRenderer)
    │   ├── 更新资源栏
    │   ├── 渲染场景文本
    │   ├── 渲染选项
    │   └── 显示/隐藏元素
    │
    ├── 章节数据 (chapters)
    │   └── 第一章完整数据
    │
    ├── 存档系统模块 (saveSystem)
    │   ├── 保存游戏
    │   ├── 加载游戏
    │   └── 删除存档
    │
    └── 游戏初始化 (init)
```

---

## Task 1: 创建项目基础结构

**Files:**
- Create: `index.html`

- [ ] **Step 1: 创建HTML基础结构**

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>赛博996</title>
    <style>
        /* CSS将在后续任务中添加 */
    </style>
</head>
<body>
    <div id="game-container">
        <!-- 游戏内容将在后续任务中添加 -->
    </div>
    <script>
        // JavaScript将在后续任务中添加
    </script>
</body>
</html>
```

- [ ] **Step 2: 测试页面加载**

打开 `index.html` 在浏览器中
预期: 空白页面，无控制台错误

- [ ] **Step 3: 初始化git仓库并提交**

```bash
git add index.html
git commit -m "feat: create basic HTML structure"
```

---

## Task 2: 实现CSS样式系统

**Files:**
- Modify: `index.html` (添加CSS到<style>标签)

- [ ] **Step 1: 添加全局样式和深色主题**

在 `<style>` 标签中添加：

```css
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
    background: linear-gradient(135deg, #0a0e27 0%, #1a1a2e 100%);
    color: #e0e0e0;
    min-height: 100vh;
    display: flex;
    justify-content: center;
    align-items: center;
    padding: 20px;
}

#game-container {
    max-width: 800px;
    width: 100%;
    background: rgba(10, 14, 39, 0.9);
    border: 2px solid #00f3ff;
    border-radius: 10px;
    box-shadow: 0 0 20px rgba(0, 243, 255, 0.3);
    padding: 20px;
    min-height: 600px;
}
```

- [ ] **Step 2: 测试样式**

刷新浏览器
预期: 深色背景，游戏容器有霓虹蓝边框和发光效果

- [ ] **Step 3: 提交CSS基础样式**

```bash
git add index.html
git commit -m "feat: add base CSS styles and dark theme"
```

---

## Task 3: 创建游戏容器UI结构

**Files:**
- Modify: `index.html` (HTML结构)
- Modify: `index.html` (CSS样式)

- [ ] **Step 1: 添加HTML容器结构**

在 `<div id="game-container">` 中添加：

```html
<!-- 标题栏 -->
<div class="game-header">
    <h1>🤖 赛博996</h1>
    <div class="chapter-info">第1章 · 场景1</div>
</div>

<!-- 资源栏 -->
<div class="resource-bar">
    <div class="resource-item">
        <span class="resource-icon">💰</span>
        <span class="resource-value" id="tech-coins">100</span>
        <span class="resource-label">技术币</span>
    </div>
    <div class="resource-item">
        <span class="resource-icon">🧠</span>
        <span class="resource-value" id="sanity">100</span>
        <span class="resource-label">理智值</span>
    </div>
    <div class="resource-item">
        <span class="resource-icon">👥</span>
        <span class="resource-value" id="social">100</span>
        <span class="resource-label">社交值</span>
    </div>
</div>

<!-- 场景区域 -->
<div class="scene-area">
    <div class="illustration" id="illustration"></div>
    <div class="text-content" id="text-content">
        <!-- 场景文本将在这里显示 -->
    </div>
</div>

<!-- 选项区域 -->
<div class="choices-area" id="choices-area">
    <!-- 选项按钮将在这里动态生成 -->
</div>
```

- [ ] **Step 2: 添加对应的CSS样式**

在 `<style>` 中添加：

```css
.game-header {
    text-align: center;
    margin-bottom: 20px;
    border-bottom: 1px solid #00f3ff;
    padding-bottom: 15px;
}

.game-header h1 {
    font-family: 'Courier New', monospace;
    color: #00f3ff;
    text-shadow: 0 0 10px #00f3ff;
    margin-bottom: 5px;
}

.chapter-info {
    color: #ff00ff;
    font-size: 0.9em;
}

.resource-bar {
    display: flex;
    justify-content: space-around;
    margin-bottom: 20px;
    padding: 10px;
    background: rgba(0, 243, 255, 0.1);
    border-radius: 5px;
}

.resource-item {
    text-align: center;
    display: flex;
    flex-direction: column;
    align-items: center;
}

.resource-icon {
    font-size: 1.5em;
    margin-bottom: 5px;
}

.resource-value {
    font-size: 1.2em;
    font-weight: bold;
    color: #00f3ff;
}

.resource-label {
    font-size: 0.8em;
    color: #888;
}

.scene-area {
    min-height: 300px;
    margin-bottom: 20px;
}

.illustration {
    font-size: 4em;
    text-align: center;
    margin-bottom: 20px;
}

.text-content {
    font-size: 1.1em;
    line-height: 1.8;
    padding: 20px;
    background: rgba(255, 255, 255, 0.05);
    border-radius: 5px;
    margin-bottom: 20px;
}

.choices-area {
    display: flex;
    flex-direction: column;
    gap: 10px;
}

.choice-btn {
    background: linear-gradient(90deg, #00f3ff 0%, #0099ff 100%);
    color: #000;
    border: none;
    padding: 15px 20px;
    border-radius: 5px;
    font-size: 1em;
    cursor: pointer;
    transition: all 0.3s ease;
    text-align: left;
}

.choice-btn:hover {
    transform: translateX(5px);
    box-shadow: 0 0 15px rgba(0, 243, 255, 0.5);
}

.choice-btn:active {
    transform: scale(0.98);
}
```

- [ ] **Step 3: 测试UI显示**

刷新浏览器
预期: 完整的UI框架，资源显示100/100/100，场景和选项区域可见

- [ ] **Step 4: 提交UI结构**

```bash
git add index.html
git commit -m "feat: add game UI structure and styling"
```

---

## Task 4: 实现游戏状态管理模块

**Files:**
- Modify: `index.html` (JavaScript部分)

- [ ] **Step 1: 创建游戏状态对象**

在 `<script>` 标签中添加：

```javascript
// 游戏状态管理
const gameState = {
    currentChapter: 1,
    currentScene: 'intro',
    resources: {
        techCoins: 100,
        sanity: 100,
        social: 100
    },
    inventory: [],
    flags: {},
    history: [],

    // 重置游戏状态
    reset() {
        this.currentChapter = 1;
        this.currentScene = 'intro';
        this.resources = { techCoins: 100, sanity: 100, social: 100 };
        this.inventory = [];
        this.flags = {};
        this.history = [];
    },

    // 保存历史记录
    pushHistory(sceneId) {
        this.history.push(sceneId);
    },

    // 获取上一个场景
    popHistory() {
        return this.history.pop();
    }
};
```

- [ ] **Step 2: 测试状态管理**

在浏览器控制台输入：
```javascript
console.log(gameState.resources.techCoins);  // 预期: 100
gameState.resources.techCoins = 50;
console.log(gameState.resources.techCoins);  // 预期: 50
gameState.reset();
console.log(gameState.resources.techCoins);  // 预期: 100
```

预期: 所有测试通过

- [ ] **Step 3: 提交状态管理模块**

```bash
git add index.html
git commit -m "feat: implement game state management"
```

---

## Task 5: 实现资源系统模块

**Files:**
- Modify: `index.html` (JavaScript部分)

- [ ] **Step 1: 创建资源系统**

在 `<script>` 中添加：

```javascript
// 资源系统管理
const resourceSystem = {
    // 更新单个资源
    updateResource(resourceName, amount) {
        const oldValue = gameState.resources[resourceName];
        gameState.resources[resourceName] = Math.max(0, Math.min(
            resourceName === 'techCoins' ? 999 : 100,
            oldValue + amount
        ));

        // 触发UI更新
        uiRenderer.updateResourceBar();

        // 检查危机状态
        this.checkCrisis(resourceName);

        return gameState.resources[resourceName];
    },

    // 批量更新资源
    updateResources(changes) {
        for (const [resource, amount] of Object.entries(changes)) {
            this.updateResource(resource, amount);
        }
    },

    // 检查危机状态
    checkCrisis(resourceName) {
        const value = gameState.resources[resourceName];

        if (value <= 20) {
            this.triggerCrisisEffect(resourceName);
        }

        if (value === 0) {
            this.handleGameOver(resourceName);
        }
    },

    // 触发危机效果
    triggerCrisisEffect(resourceName) {
        const messages = {
            techCoins: '⚠️ 技术币不足！',
            sanity: '🤯 江欣开始胡言乱语了...',
            social: '📉 人际关系危机！'
        };
        console.warn(messages[resourceName]);
        // 可以在这里添加特殊视觉效果
    },

    // 处理游戏结束
    handleGameOver(resourceName) {
        const reasons = {
            techCoins: '没有技术币，无法继续开发...',
            sanity: '江欣彻底崩溃了...',
            social: '江欣被"优化"了...'
        };

        alert(`游戏结束：${reasons[resourceName]}`);
        // 可以在这里添加游戏结束逻辑
    }
};
```

- [ ] **Step 2: 测试资源系统**

在控制台测试：
```javascript
resourceSystem.updateResource('techCoins', -30);
console.log(gameState.resources.techCoins);  // 预期: 70
resourceSystem.updateResources({ techCoins: 20, sanity: -10 });
console.log(gameState.resources);  // 预期: techCoins: 90, sanity: 90
```

预期: 资源正确更新，20以下触发警告，0触发游戏结束

- [ ] **Step 3: 提交资源系统**

```bash
git add index.html
git commit -m "feat: implement resource system with crisis states"
```

---

## Task 6: 实现UI渲染模块

**Files:**
- Modify: `index.html` (JavaScript部分)

- [ ] **Step 1: 创建UI渲染器**

在 `<script>` 中添加：

```javascript
// UI渲染模块
const uiRenderer = {
    // 更新资源栏
    updateResourceBar() {
        document.getElementById('tech-coins').textContent =
            gameState.resources.techCoins;
        document.getElementById('sanity').textContent =
            gameState.resources.sanity;
        document.getElementById('social').textContent =
            gameState.resources.social;

        // 根据数值改变颜色
        this.colorizeResources();
    },

    // 根据数值为资源上色
    colorizeResources() {
        const colorize = (id, value) => {
            const element = document.getElementById(id);
            if (value <= 20) {
                element.style.color = '#ff4444';
            } else if (value <= 50) {
                element.style.color = '#ffaa00';
            } else {
                element.style.color = '#00f3ff';
            }
        };

        colorize('tech-coins', gameState.resources.techCoins);
        colorize('sanity', gameState.resources.sanity);
        colorize('social', gameState.resources.social);
    },

    // 渲染场景文本（打字效果）
    async renderSceneText(text) {
        const textElement = document.getElementById('text-content');
        textElement.innerHTML = '';

        let index = 0;
        const speed = 30; // 打字速度

        return new Promise(resolve => {
            const typeWriter = () => {
                if (index < text.length) {
                    textElement.innerHTML += text.charAt(index);
                    index++;
                    setTimeout(typeWriter, speed);
                } else {
                    resolve();
                }
            };
            typeWriter();
        });
    },

    // 立即显示文本（跳过打字效果）
    showTextImmediately(text) {
        const textElement = document.getElementById('text-content');
        textElement.innerHTML = text;
    },

    // 渲染场景插图
    renderIllustration(emoji) {
        const illustrationElement = document.getElementById('illustration');
        illustrationElement.textContent = emoji || '';
    },

    // 渲染选项按钮
    renderChoices(choices) {
        const choicesArea = document.getElementById('choices-area');
        choicesArea.innerHTML = '';

        choices.forEach((choice, index) => {
            const button = document.createElement('button');
            button.className = 'choice-btn';
            button.textContent = `${['A', 'B', 'C', 'D'][index]}. ${choice.text}`;
            button.onclick = () => sceneEngine.handleChoice(index);
            choicesArea.appendChild(button);
        });
    },

    // 清空选项区域
    clearChoices() {
        const choicesArea = document.getElementById('choices-area');
        choicesArea.innerHTML = '';
    },

    // 更新章节信息
    updateChapterInfo(chapter, scene) {
        document.querySelector('.chapter-info').textContent =
            `第${chapter}章 · ${scene}`;
    }
};
```

- [ ] **Step 2: 测试UI渲染**

在控制台测试：
```javascript
uiRenderer.updateResourceBar();
uiRenderer.renderIllustration('💻');
uiRenderer.renderChoices([
    { text: '选项1', effects: {}, nextScene: 'test' },
    { text: '选项2', effects: {}, nextScene: 'test2' }
]);
```

预期: UI正确更新，按钮可点击

- [ ] **Step 3: 提交UI渲染模块**

```bash
git add index.html
git commit -m "feat: implement UI renderer with animations"
```

---

## Task 7: 实现场景引擎核心

**Files:**
- Modify: `index.html` (JavaScript部分)

- [ ] **Step 1: 创建场景引擎**

在 `<script>` 中添加：

```javascript
// 场景引擎
const sceneEngine = {
    // 加载并显示场景
    async loadScene(sceneId) {
        const scene = this.getScene(sceneId);

        if (!scene) {
            console.error(`场景 ${sceneId} 不存在`);
            return;
        }

        // 更新当前场景
        gameState.currentScene = sceneId;
        gameState.pushHistory(sceneId);

        // 执行场景进入效果
        if (scene.onEnter) {
            scene.onEnter();
        }

        // 检查场景条件
        if (scene.condition && !scene.condition()) {
            console.warn('场景条件不满足');
            return;
        }

        // 更新UI
        uiRenderer.updateChapterInfo(gameState.currentChapter, sceneId);
        uiRenderer.renderIllustration(scene.illustration);

        // 渲染文本（打字效果）
        await uiRenderer.renderSceneText(scene.text);

        // 渲染选项
        uiRenderer.renderChoices(scene.choices);
    },

    // 获取场景数据
    getScene(sceneId) {
        // 从章节数据中获取场景
        const chapter = chapters[gameState.currentChapter];
        if (chapter && chapter.scenes[sceneId]) {
            return chapter.scenes[sceneId];
        }
        return null;
    },

    // 处理玩家选择
    async handleChoice(choiceIndex) {
        const currentScene = this.getScene(gameState.currentScene);

        if (!currentScene || !currentScene.choices[choiceIndex]) {
            console.error('无效的选择');
            return;
        }

        const choice = currentScene.choices[choiceIndex];

        // 清空选项
        uiRenderer.clearChoices();

        // 应用资源变化
        if (choice.effects) {
            resourceSystem.updateResources(choice.effects);
        }

        // 显示选择反馈
        const feedback = choice.feedback || '';
        if (feedback) {
            uiRenderer.showTextImmediately(feedback);
            await this.delay(1500);
        }

        // 跳转到下一个场景
        if (choice.nextScene) {
            await this.loadScene(choice.nextScene);
        } else if (choice.ending) {
            this.showEnding(choice.ending);
        }
    },

    // 显示结局
    showEnding(ending) {
        const endingText = {
            good: '🎉 好结局：江欣手动救场，获得认可！',
            bad: '💀 坏结局：AI崩盘，全军覆没...',
            funny: '😂 搞笑结局：产品变成了一个只会讲笑话的AI！'
        };

        uiRenderer.showTextImmediately(endingText[ending] || ending);
    },

    // 延迟工具
    delay(ms) {
        return new Promise(resolve => setTimeout(resolve, ms));
    }
};
```

- [ ] **Step 2: 测试场景引擎**

暂时跳过（需要章节数据）

- [ ] **Step 3: 提交场景引擎**

```bash
git add index.html
git commit -m "feat: implement scene engine core"
```

---

## Task 8: 编写第一章完整数据

**Files:**
- Modify: `index.html` (JavaScript部分)

- [ ] **Step 1: 创建章节数据结构**

在 `<script>` 中添加：

```javascript
// 章节数据
const chapters = {
    1: {
        title: "黑客松之夜",
        scenes: {
            intro: {
                illustration: "🏢",
                text: `你是江欣，一名追求最新AI技术的IT工程师。

今天是你在"AI宇宙科技公司"的第三天。周五下午5点，正当你准备下班时，项目经理突然冲进来。

"江欣！周末有个48小时AI黑客松！你必须参加！"他兴奋地喊道。

"可是我..."你还没来得及拒绝，已经被拉进了会议室。

会议室里挤满了人，横幅上写着："用AI，改变世界！"

你的任务：在48小时内，用AI开发一个"革命性"的产品。

现在，你需要选择你的队友...`,
                choices: [
                    {
                        text: "选择靠谱的老王（有经验但保守）",
                        effects: { social: +10, sanity: +5 },
                        nextScene: "team_reliable"
                    },
                    {
                        text: "选择激进的AI狂热者（技术强但疯狂）",
                        effects: { techCoins: +20, sanity: -10 },
                        nextScene: "team_ai_fanatic"
                    },
                    {
                        text: "选择混子摸鱼党（轻松但可能掉链子）",
                        effects: { sanity: +15, social: -5 },
                        nextScene: "team_slacker"
                    }
                ]
            },

            team_reliable: {
                illustration: "👨‍💻",
                text: `老王拍了拍你的肩膀："别担心，我们慢慢来，稳扎稳打。"

你们找了个角落坐下。老王拿出笔记本电脑："我带了几个稳定的开源项目，我们可以基于这个开发。"

与此同时，旁边的AI狂热者小组正在疯狂输入："ChatGPT，给我写一个完整的电商平台！"

老王摇摇头："他们急躁了。我们先规划一下架构..."

你觉得老王的方法很稳妥，但...真的能在48小时内做出"革命性"产品吗？`,
                choices: [
                    {
                        text: "相信老王，稳扎稳打",
                        effects: { sanity: +10, techCoins: -5 },
                        nextScene: "start_coding_stable"
                    },
                    {
                        text: "还是试试AI工具吧，更快",
                        effects: { techCoins: -20 },
                        nextScene: "start_coding_ai"
                    },
                    {
                        text: "两边都试试，对比一下",
                        effects: { techCoins: -30, sanity: -5 },
                        nextScene: "start_coding_hybrid"
                    }
                ]
            },

            team_ai_fanatic: {
                illustration: "🤖",
                text: `"兄弟！我们用最新的AI工具！"队友小张眼中闪烁着狂热的光芒。

他打开了七八个标签页：ChatGPT、Claude、国产大模型..."我全都订阅了Pro版！"

"我们先让AI写需求文档，然后让AI生成代码，再让AI写测试..."小张越说越兴奋，"48小时足够我们做出十个产品！"

你有点担心："但是AI生成的代码...可靠吗？"

小张摆摆手："相信AI！AI就是未来！"

他已经在输入："ChatGPT，帮我写一个颠覆世界的APP创意..."

你看着AI生成的"量子区块链AI宠物"创意，陷入了沉思...`,
                choices: [
                    {
                        text: "相信AI，全力投入",
                        effects: { techCoins: -40, sanity: -15 },
                        nextScene: "start_coding_ai_extreme"
                    },
                    {
                        text: "建议先做技术调研",
                        effects: { sanity: +5 },
                        nextScene: "research_first"
                    },
                    {
                        text: "默默准备手动重写的Plan B",
                        effects: { sanity: -10, social: -5 },
                        nextScene: "plan_b"
                    }
                ]
            },

            team_slacker: {
                illustration: "😴",
                text: `"嘿，放松点。"队友小李伸了个懒腰，"黑客松嘛，重在参与。"

他拿出一堆零食："我带了瓜子、薯片、快乐水...对了，还有这个。"他掏出手机，"我看过一个视频，说只要对AI说'帮我写代码'，它就能自动生成整个系统。"

"真的吗？"你有点怀疑。

"当然！我看过好多UP主的视频，AI已经是万能的了！"小李自信满满。

你们坐在舒服的沙发上，小李开始和AI聊天："嘿AI，帮我写个改变世界的App..."

两小时过去了，你和小李聊了半天，除了零食吃完了，一行代码都没写...`,
                choices: [
                    {
                        text: "开始着急，催促小李",
                        effects: { sanity: -10, social: -10 },
                        nextScene: "rush_start"
                    },
                    {
                        text: "自己动手开始写代码",
                        effects: { sanity: -20, techCoins: +10 },
                        nextScene: "solo_development"
                    },
                    {
                        text: "算了，摸鱼就摸鱼吧",
                        effects: { sanity: +20, social: +5, techCoins: -30 },
                        nextScene: "full_slacking"
                    }
                ]
            },

            // 继续添加更多场景...
            // 这里省略了中间场景，继续补充关键场景

            final_hours: {
                illustration: "⏰",
                text: `最后一小时！

你的产品还有几个致命bug，演示就要开始了...

此时，AI生成的代码又报错了："undefined is not a function"。

旁边的小张还在疯狂输入："ChatGPT，为什么报错？Claude，帮我修复！"

但AI们似乎都"累了"，给出的建议越来越离谱...

"试试重启电脑？" ChatGPT建议。
"可能是因为你不够相信AI？" Claude说。

老王稳如泰山，手动一行行debug。

你决定...`,
                choices: [
                    {
                        text: "相信AI，继续让它生成修复代码",
                        effects: { sanity: -20 },
                        nextScene: "ending_bad"
                    },
                    {
                        text: "手动重写核心代码",
                        effects: { sanity: -30, techCoins: +20 },
                        nextScene: "ending_good"
                    },
                    {
                        text: "演示时用嘴解释bug",
                        effects: { social: -20, sanity: +10 },
                        nextScene: "ending_funny"
                    }
                ]
            },

            ending_good: {
                illustration: "🎉",
                text: `你手动重写了核心代码！

演示开始了，你的产品运行流畅，功能完整。

评委们频频点头："这才是真正理解了AI的价值——不是完全依赖它，而是善用它。"

你们获得了第一名！

老王拍着你的肩膀："年轻人，你学到了AI的真谛：它是工具，不是信仰。"

你看着窗外的朝阳，虽然48小时没睡，但你感觉...很充实。

【好结局达成】`,
                choices: [],
                ending: "good"
            },

            ending_bad: {
                illustration: "💀",
                text: `演示开始了...

你点击"运行"，然后...什么都没发生。

屏幕上显示着："Error: AI生成的代码似乎有bug。"

小张还在追问ChatGPT："为什么？为什么？"

评委们摇摇头："又是一个被AI忽悠的团队..."

你被淘汰了。走出会议室时，你听到小张还在喃喃自语："不，一定是我问的方式不对..."

第二天，你辞职了，决定去学基础编程。

【坏结局达成】`,
                choices: [],
                ending: "bad"
            },

            ending_funny: {
                illustration: "😂",
                text: `演示开始了...

你自信地走上台："我们的产品虽然有些...独特的小功能，但这正是AI的创新之处！"

评委运行产品，发现...它变成了一个只会讲冷笑话的聊天机器人。

"为什么？"评委问。

你面不改色："这是我们故意设计的娱乐功能！"

全场爆笑。

你们虽然没得奖，但成为了黑客松的传说...

第二天，你的老板找到你："虽然产品很离谱，但你演示时的应变能力很棒。来我们公司市场部吧！"

你...转行了？

【搞笑结局达成】`,
                choices: [],
                ending: "funny"
            }
        }
    }
};
```

- [ ] **Step 2: 测试章节数据**

暂时跳过（需要完整游戏循环）

- [ ] **Step 3: 提交章节数据**

```bash
git add index.html
git commit -m "feat: add complete chapter 1 story data"
```

---

## Task 9: 实现存档系统

**Files:**
- Modify: `index.html` (JavaScript部分)
- Modify: `index.html` (HTML结构)

- [ ] **Step 1: 添加存档系统代码**

在 `<script>` 中添加：

```javascript
// 存档系统
const saveSystem = {
    SAVE_KEY: 'cyber996_save',

    // 保存游戏
    save() {
        const saveData = {
            gameState: {
                currentChapter: gameState.currentChapter,
                currentScene: gameState.currentScene,
                resources: { ...gameState.resources },
                inventory: [...gameState.inventory],
                flags: { ...gameState.flags },
                history: [...gameState.history]
            },
            timestamp: new Date().toISOString()
        };

        localStorage.setItem(this.SAVE_KEY, JSON.stringify(saveData));
        console.log('游戏已保存');
        return true;
    },

    // 加载游戏
    load() {
        const saveDataStr = localStorage.getItem(this.SAVE_KEY);

        if (!saveDataStr) {
            console.warn('没有找到存档');
            return false;
        }

        try {
            const saveData = JSON.parse(saveDataStr);

            // 恢复游戏状态
            gameState.currentChapter = saveData.gameState.currentChapter;
            gameState.currentScene = saveData.gameState.currentScene;
            gameState.resources = { ...saveData.gameState.resources };
            gameState.inventory = [...saveData.gameState.inventory];
            gameState.flags = { ...saveData.gameState.flags };
            gameState.history = [...saveData.gameState.history];

            console.log('存档已加载');
            return true;
        } catch (error) {
            console.error('加载存档失败:', error);
            return false;
        }
    },

    // 删除存档
    delete() {
        localStorage.removeItem(this.SAVE_KEY);
        console.log('存档已删除');
    },

    // 检查是否有存档
    hasSave() {
        return localStorage.getItem(this.SAVE_KEY) !== null;
    }
};
```

- [ ] **Step 2: 在场景选择后自动保存**

修改 `sceneEngine.handleChoice` 方法，在函数末尾添加：

```javascript
// 自动保存
saveSystem.save();
```

- [ ] **Step 3: 添加存档UI按钮**

在HTML的 `.game-header` 中添加：

```html
<div class="save-buttons">
    <button onclick="saveGame()" class="save-btn">💾 保存</button>
    <button onclick="loadGame()" class="save-btn">📂 读取</button>
    <button onclick="deleteSave()" class="save-btn">🗑️ 删除</button>
</div>
```

添加对应的CSS：

```css
.save-buttons {
    margin-top: 10px;
    display: flex;
    gap: 10px;
    justify-content: center;
}

.save-btn {
    background: rgba(255, 0, 255, 0.2);
    border: 1px solid #ff00ff;
    color: #ff00ff;
    padding: 5px 15px;
    border-radius: 3px;
    cursor: pointer;
    font-size: 0.8em;
    transition: all 0.3s;
}

.save-btn:hover {
    background: rgba(255, 0, 255, 0.4);
}
```

添加全局函数：

```javascript
// 全局存档函数
function saveGame() {
    if (saveSystem.save()) {
        alert('游戏已保存！');
    }
}

function loadGame() {
    if (saveSystem.load()) {
        uiRenderer.updateResourceBar();
        sceneEngine.loadScene(gameState.currentScene);
        alert('存档已加载！');
    } else {
        alert('没有找到存档');
    }
}

function deleteSave() {
    if (confirm('确定要删除存档吗？')) {
        saveSystem.delete();
        alert('存档已删除');
    }
}
```

- [ ] **Step 4: 测试存档系统**

1. 开始游戏，做一些选择
2. 点击"保存"按钮
3. 刷新页面
4. 点击"读取"按钮
5. 确认资源、场景、历史都正确恢复

预期: 存档功能正常工作

- [ ] **Step 5: 提交存档系统**

```bash
git add index.html
git commit -m "feat: implement save system with UI"
```

---

## Task 10: 游戏初始化和启动

**Files:**
- Modify: `index.html` (JavaScript部分)

- [ ] **Step 1: 添加游戏初始化代码**

在 `<script>` 末尾添加：

```javascript
// 游戏初始化
function initGame() {
    console.log('《赛博996》启动中...');

    // 检查是否有存档
    if (saveSystem.hasSave()) {
        const loadSave = confirm('发现存档，是否继续？');
        if (loadSave) {
            saveSystem.load();
            uiRenderer.updateResourceBar();
            sceneEngine.loadScene(gameState.currentScene);
            return;
        }
    }

    // 新游戏
    gameState.reset();
    uiRenderer.updateResourceBar();

    // 启动第一章
    sceneEngine.loadScene('intro');
}

// 页面加载完成后启动游戏
window.onload = initGame;
```

- [ ] **Step 2: 测试游戏启动**

刷新页面
预期: 游戏自动启动，显示第一章开场场景

- [ ] **Step 3: 完整游戏流程测试**

1. 从头到尾玩一遍游戏
2. 尝试所有选项分支
3. 测试所有三个结局
4. 测试存档功能
5. 测试资源危机状态

预期: 所有问题正常工作

- [ ] **Step 4: 提交初始化代码**

```bash
git add index.html
git commit -m "feat: add game initialization and startup"
```

---

## Task 11: 添加动画和视觉效果

**Files:**
- Modify: `index.html` (CSS部分)

- [ ] **Step 1: 添加场景切换动画**

在CSS中添加：

```css
/* 场景切换动画 */
@keyframes fadeIn {
    from { opacity: 0; transform: translateY(20px); }
    to { opacity: 1; transform: translateY(0); }
}

.text-content {
    animation: fadeIn 0.5s ease;
}

.scene-area {
    animation: fadeIn 0.3s ease;
}

/* 资源变化动画 */
@keyframes pulse {
    0% { transform: scale(1); }
    50% { transform: scale(1.1); }
    100% { transform: scale(1); }
}

.resource-value.updated {
    animation: pulse 0.3s ease;
}

/* 危机状态闪烁 */
@keyframes blink {
    0%, 50% { opacity: 1; }
    25%, 75% { opacity: 0.5; }
}

.crisis-mode {
    animation: blink 1s infinite;
}
```

- [ ] **Step 2: 添加危机状态视觉反馈**

修改 `resourceSystem.triggerCrisisEffect` 方法：

```javascript
triggerCrisisEffect(resourceName) {
    const resourceIds = {
        techCoins: 'tech-coins',
        sanity: 'sanity',
        social: 'social'
    };

    const element = document.getElementById(resourceIds[resourceName]);
    element.classList.add('crisis-mode');

    setTimeout(() => {
        element.classList.remove('crisis-mode');
    }, 3000);
}
```

修改 `uiRenderer.updateResourceBar` 方法，添加更新动画：

```javascript
updateResourceBar() {
    const updateWithAnimation = (id, value) => {
        const element = document.getElementById(id);
        const oldValue = parseInt(element.textContent);

        if (oldValue !== value) {
            element.textContent = value;
            element.classList.add('updated');
            setTimeout(() => element.classList.remove('updated'), 300);
        }
    };

    updateWithAnimation('tech-coins', gameState.resources.techCoins);
    updateWithAnimation('sanity', gameState.resources.sanity);
    updateWithAnimation('social', gameState.resources.social);

    this.colorizeResources();
}
```

- [ ] **Step 3: 测试视觉效果**

预期:
- 资源变化时有脉冲动画
- 危机状态时有闪烁效果
- 场景切换有淡入效果

- [ ] **Step 4: 提交视觉效果**

```bash
git add index.html
git commit -m "feat: add animations and visual feedback"
```

---

## Task 12: 移动端适配和响应式设计

**Files:**
- Modify: `index.html` (CSS部分)

- [ ] **Step 1: 添加移动端媒体查询**

在CSS中添加：

```css
/* 移动端适配 */
@media (max-width: 768px) {
    body {
        padding: 10px;
    }

    #game-container {
        padding: 15px;
        min-height: 500px;
    }

    .game-header h1 {
        font-size: 1.5em;
    }

    .resource-bar {
        flex-wrap: wrap;
        gap: 10px;
    }

    .resource-item {
        flex: 1;
        min-width: 80px;
    }

    .illustration {
        font-size: 3em;
    }

    .text-content {
        font-size: 1em;
        padding: 15px;
    }

    .choice-btn {
        padding: 12px 15px;
        font-size: 0.95em;
    }

    .save-buttons {
        flex-wrap: wrap;
    }

    .save-btn {
        flex: 1;
        min-width: 80px;
    }
}

@media (max-width: 480px) {
    .game-header h1 {
        font-size: 1.2em;
    }

    .resource-item {
        min-width: 60px;
    }

    .resource-value {
        font-size: 1em;
    }

    .resource-label {
        font-size: 0.7em;
    }
}
```

- [ ] **Step 2: 测试移动端显示**

使用浏览器开发者工具：
1. 打开DevTools (F12)
2. 切换到设备模拟模式
3. 测试不同屏幕尺寸（iPhone, iPad, Android）

预期: 所有设备上显示正常

- [ ] **Step 3: 测试触摸交互**

在移动设备或模拟器上测试按钮点击
预期: 按钮响应灵敏，无误触

- [ ] **Step 4: 提交移动端适配**

```bash
git add index.html
git commit -m "feat: add mobile responsive design"
```

---

## Task 13: 最终测试和打磨

**Files:**
- Modify: `index.html` (综合调整)

- [ ] **Step 1: 完整游戏流程测试**

测试清单：
- [ ] 所有三个结局可达
- [ ] 所有资源变化正确
- [ ] 存档功能正常
- [ ] 危机状态触发
- [ ] 游戏结束逻辑
- [ ] 所有按钮可点击
- [ ] 无控制台错误

- [ ] **Step 2: 跨浏览器测试**

测试浏览器：
- [ ] Chrome
- [ ] Firefox
- [ ] Safari (如果可用)
- [ ] Edge

预期: 所有浏览器正常工作

- [ ] **Step 3: 性能优化**

检查项：
- [ ] 打字效果速度合适
- [ ] 场景切换流畅
- [ ] 无内存泄漏
- [ ] LocalStorage正常工作

- [ ] **Step 4: 代码清理和注释**

确保：
- [ ] 关键代码有注释
- [ ] 无调试用的console.log
- [ ] 代码格式一致
- [ ] 变量命名清晰

- [ ] **Step 5: 最终提交**

```bash
git add index.html
git commit -m "feat: complete chapter 1 - ready for release"
```

---

## Task 14: 部署到GitHub Pages

**Files:**
- N/A (部署操作)

- [ ] **Step 1: 创建GitHub仓库**

1. 在GitHub上创建新仓库 `cyber-996`
2. 记下仓库URL

- [ ] **Step 2: 推送代码到GitHub**

```bash
git remote add origin https://github.com/YOUR_USERNAME/cyber-996.git
git branch -M main
git push -u origin main
```

- [ ] **Step 3: 启用GitHub Pages**

1. 进入仓库Settings
2. 找到Pages选项
3. Source选择: Deploy from a branch
4. Branch选择: main, root
5. 点击Save

- [ ] **Step 4: 验证部署**

等待1-2分钟，访问 `https://YOUR_USERNAME.github.io/cyber-996/`

预期: 游戏可以正常游玩

- [ ] **Step 5: 测试在线版本**

完整测试游戏所有功能
预期: 与本地版本一致

---

## 后续扩展（可选）

### Chapter 2 & 3 扩展

在完成第一章后，可以继续添加：

1. **第二章：AI工具测评**
   - 新的场景数据
   - 新的资源机制（如"测评信用"）
   - 新的结局

2. **第三章：AI培训课程**
   - 培训场景设计
   - 黑话识别小游戏
   - 职场生存策略

### 增强功能

- 音效和背景音乐
- 更多插图/emoji
- 成就系统
- 隐藏场景和彩蛋
- 多语言支持

---

## 开发注意事项

### TDD原则
- 每个功能开发前先写测试（虽然这里手动测试）
- 验证功能正常后再继续

### 频繁提交
- 每个Task完成后立即commit
- Commit信息清晰描述改动

### YAGNI原则
- 只实现当前需要的功能
- 不过度设计
- 第一章完整可用比三个章节半成品更好

### 移动优先
- 确保移动端体验良好
- 很多用户会在手机上游玩

---

**开发时间估算**: 2-3周
**技术难度**: 中等
**完成标准**: 第一章完整可玩，三个结局可达，存档功能正常，移动端适配完成
