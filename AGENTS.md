# AGENTS.md - 塔防战纪

## 项目概览
基于原生 Three.js 的3D塔防网页游戏，纯前端单页应用，无需构建步骤。

## 技术栈
- Three.js r160 (CDN引入)
- 原生 JavaScript (ES6+)
- CSS3 (响应式布局)
- Web Audio API (音效合成)
- localStorage (最高记录存储)

## 目录结构
```
├── index.html          # 主页面 + UI结构
├── server.js           # Node.js 静态文件服务器
├── styles/main.css     # 全局样式（响应式、UI面板、动画）
├── js/
│   ├── config.js       # 游戏常量配置（塔/怪/波次/地图参数）
│   ├── core.js         # 音效管理器(SoundManager) + 粒子系统(ParticleSystem)
│   ├── map.js          # 地图生成(MapManager) - S形路径、网格、建造区
│   ├── towers.js       # 防御塔系统 - 箭塔/火炮塔/寒冰塔 + 建造/升级
│   ├── monsters.js     # 怪物AI - 小怪/重甲/Boss + 沿路径寻路
│   ├── projectile.js   # 弹道系统 - 追踪/命中/爆炸
│   ├── wave.js         # 波次管理(WaveManager)
│   ├── economy.js      # 经济系统(EconomyManager)
│   ├── input.js        # 输入控制(InputManager) - 鼠标/触屏/缩放
│   ├── ui.js           # UI管理(UIManager) - DOM面板交互
│   └── game.js         # 主游戏循环(Game) - Three.js场景 + 模块协调
├── DESIGN.md           # 设计规范
└── .coze               # 部署配置
```

## 模块依赖关系
config.js → core.js → map.js → towers.js → monsters.js → projectile.js → wave.js → economy.js → input.js → ui.js → game.js

## 关键设计决策
- 全局命名空间 `window.TD`，所有模块通过 `var TD = window.TD` 访问
- 地图为固定20x12网格，S形路径从左侧出生点到右侧基地
- 怪物沿预设航点移动，无动态寻路
- 防御塔自动锁定射程内最前方怪物
- 音效使用 Web Audio API 合成，无需外部音频文件
- 粒子使用简单球体Mesh，非实例化渲染

## 游戏配置调整
修改 `js/config.js` 中的参数：
- `TOWERS.*.cost` - 塔造价
- `TOWERS.*.damage` - 塔伤害
- `MONSTERS.*.hp` - 怪物血量
- `STARTING_GOLD` - 初始金币
- `TOTAL_WAVES` - 总波数
- `PATH_WAYPOINTS` - 路径航点
