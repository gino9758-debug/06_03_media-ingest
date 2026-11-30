# media-ingest

影音素材入库 - 06_03_media-ingest（新素材下载、预检、分拣归位）

## 这个技能做什么

影音素材采集与增量入库。负责把新素材（手机/相机/网盘新增）接进主库：下载增量到 00_待整理、按归位规则分拣入库、特殊格式（livp/RAW/heic）归位、旧格式视频转码为 mp4、增量预检（与库内已有文件比对）。

## 什么时候会触发

- 新照片/新视频导入
- 手机增量
- 素材收集
- 下载网盘素材
- 00_待整理
- 格式归位
- livp 拆包
- RAW 归位
- 旧视频转码
- 转码失败重试
- 月份-事件目录整理

## 安装

把本仓库整个目录放进你的 agent 技能目录（agent 读取 `SKILL.md` 的目录）：

```
<你的技能目录>/
└── media-ingest/
    ├── SKILL.md
    └── ...
```

常见位置：Claude Code 的 `~/.claude/skills/`，豆包 Agent 模式的 `.user_skills/`。放好后重开一轮对话即可被识别。

## 目录结构

```
media-ingest/
  ├── references/
  │   └── ingest-workflow.md
  ├── .gitignore
  ├── LICENSE
  ├── README.md
  ├── SKILL.md
  └── repo-name.txt
```

## 说明

- `references/`：细则与模板，`SKILL.md` 会按需引用。

## 使用

不需要记命令：在对话里描述任务，agent 命中 `SKILL.md` 里的触发条件后会自动按其中流程执行。
也可以直接点名使用本技能。

## 许可

MIT
