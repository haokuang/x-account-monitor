---
name: x-account-monitor
description: 监控14位AI领域KOL的X账号动态，搜索最近2天的帖子并整理成报告
---

# X 账号动态监控

这个 skill 用于搜集以下 14 位 X 账号最近 2 天的最新动态。

## 监控账号列表

### 殿堂级大佬（11位）
1. @bourneliu66 - 小排老师 - vibe coding 启蒙导师
2. @Khazix0918 - 卡兹克 - AI领域入门引路人
3. @vista8 - 乔木 - GitHub仓库和实战内容大户
4. @dotey - 宝玉 - 中文AI圈顶流，硅谷播客解读
5. @dontbesilent12 - don哥 - 自媒体的神
6. @oran_ge - 橘子 - listenhub创始人
7. @lifesinger - 玉伯 - Youmind创始人
8. @lxfater - 铁锤 - 中文第一神贴作者
9. @xiaohu - 小互 - AI热点追踪最快
10. @yetone - 纯粹技术专家，claude code作者
11. @op7418 - 歸藏 - 顶级AI设计作品

### 同路人（3位00后）
12. @gkworkspace - 温总 - 最牛同龄人
13. @Leobai825 - 天策哥 - 行动派天花板
14. @Zesee - Rachel姐 - 00年老板

## 执行步骤

### 第1步：计算日期范围
计算过去2天的日期范围：
- to_date: 今天是 2026-02-23
- from_date: 2天前是 2026-02-21

### 第2步：分批搜索
由于 x_search 最多允许 10 个账号，需要分两批：

**第一批（10个账号）：**
- bourneliu66, Khazix0918, vista8, dotey, dontbesilent12, oran_ge, lifesinger, lxfater, xiaohu, yetone

**第二批（4个账号）：**
- op7418, gkworkspace, Leobai825, Zesee

### 第3步：调用 xAI API

使用以下 curl 命令（需要设置你的 XAI_API_KEY）：

```bash
# 第一批
curl -s https://api.x.ai/v1/responses \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $XAI_API_KEY" \
  -d '{
    "model": "grok-4-1-fast-reasoning",
    "input": [{"role": "user", "content": "搜索这10个X账号最近2天的帖子，列出每个账号最新的1-2条动态概要"}],
    "tools": [{"type": "x_search", "allowed_x_handles": ["bourneliu66", "Khazix0918", "vista8", "dotey", "dontbesilent12", "oran_ge", "lifesinger", "lxfater", "xiaohu", "yetone"], "from_date": "2026-02-21", "to_date": "2026-02-23"}]
  }'

# 第二批
curl -s https://api.x.ai/v1/responses \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $XAI_API_KEY" \
  -d '{
    "model": "grok-4-1-fast-reasoning",
    "input": [{"role": "user", "content": "搜索这4个X账号最近2天的帖子，列出每个账号最新的1-2条动态概要"}],
    "tools": [{"type": "x_search", "allowed_x_handles": ["op7418", "gkworkspace", "Leobai825", "Zesee"], "from_date": "2026-02-21", "to_date": "2026-02-23"}]
  }'
```

### 第4步：整理输出

将结果整理成以下格式输出：

## X 账号最新动态（日期）

### 殿堂级大佬

| 账号 | 昵称 | 动态概要 |
|-----|------|---------|
| @bourneliu66 | 小排老师 | [动态内容] |
| @Khazix0918 | 卡兹克 | [动态内容] |
| ... | ... | ... |

### 同路人

| 账号 | 昵称 | 动态概要 |
|-----|------|---------|
| @gkworkspace | 温总 | [动态内容] |
| ... | ... | ... |

### 无动态账号
列出最近2天没有发布内容的账号

## 注意事项

- 每次搜索会消耗约 $5-7 xAI credits
- 如果某个账号没有帖子，标注为"无最近动态"
- 输出时带上相关帖子的 X 链接
- 如果 API 返回错误，检查 API key 是否有效
