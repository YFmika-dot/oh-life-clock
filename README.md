# Resident Life & World Clock / 居民生活与世界时钟

[English](#english) · [中文](#中文)

## English

A source-patch extension for [OpenHistoria](https://github.com/Open-Historia/open-historia). This is an independently maintained extension; it requires the upstream game and the preceding feature modules.

### Features

- Minute-resolution time jumps and persistent local scene history.
- Resident needs, work schedules and routine activities, including archived residents.
- Narrative catch-up, memory preservation and resident tracking.
- Long skips use detailed routines for the final two days and coarse elapsed time for earlier periods.

### Installation

1. Clone upstream OpenHistoria and check out the exact base commit `b3239b5ee20600e62dd7c930047d92c0b504942d` on a fresh development branch.
2. Clone and apply the prerequisite repositories in the order shown below. For each module, run `git am /path/to/module/patches/*.patch` from the game checkout (apply files in numerical order).
3. Apply this module in the same way. Install upstream dependencies with `npm ci`; follow upstream instructions to run or build the game.
4. Run the relevant tests from the game checkout.

Prerequisites: [oh-living-core](https://github.com/YFmika-dot/oh-living-core) → [oh-divine-powers](https://github.com/YFmika-dot/oh-divine-powers) → [oh-avatar-interaction](https://github.com/YFmika-dot/oh-avatar-interaction) → [oh-map-detail](https://github.com/YFmika-dot/oh-map-detail)

```bash
node --test src/runtime/residentLife.test.js src/runtime/livingWorld.test.js src/runtime/encounterTime.test.js src/runtime/divineEncounter.test.js src/runtime/divineSociety.test.js
```

### Status

Experimental, source-level integration. The patches target the pinned upstream revision. Newer upstream revisions may require conflict resolution.

## 中文

这是面向 [OpenHistoria](https://github.com/Open-Historia/open-historia) 的独立源码补丁扩展。运行时依赖原版游戏及前置功能模块。

### 功能

- 分钟级时间跳跃与持久现场历史。
- 居民需求、工作日程、日常活动及归档居民持续生活。
- 生活叙事补记、记忆保存与居民追踪。
- 长时间跳跃精细模拟最后两天，更早时段记录概括式经过时间。

### 安装

1. 克隆原版游戏，在独立开发分支检出基准提交 `b3239b5ee20600e62dd7c930047d92c0b504942d`。
2. 按下列顺序克隆前置模块，在游戏源码目录执行 `git am /path/to/module/patches/*.patch`，按文件编号依次应用补丁。
3. 同样应用本模块，执行 `npm ci` 安装依赖，并根据原版说明运行或构建。
4. 在游戏源码目录执行上方测试命令。

前置模块：[oh-living-core](https://github.com/YFmika-dot/oh-living-core) → [oh-divine-powers](https://github.com/YFmika-dot/oh-divine-powers) → [oh-avatar-interaction](https://github.com/YFmika-dot/oh-avatar-interaction) → [oh-map-detail](https://github.com/YFmika-dot/oh-map-detail)

### 开发状态

实验性源码集成，补丁基于固定的上游版本。更新上游时可能需要处理合并冲突。

## Patch order / 补丁顺序

- `10-da2fd98.patch` — fix: commit local encounters to the canonical world clock
- `11-736d612.patch` — feat: minute resolution timeline jumps for divine worlds
- `12-1db475c.patch` — feat: synchronize local time and persistent resident lives

## License / 许可证

AGPL-3.0-or-later, subject to the upstream license and notices. / 遵循上游 AGPL-3.0-or-later 许可证与版权声明。 See [LICENSE](LICENSE).
