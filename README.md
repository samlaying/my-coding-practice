# 我的 Coding 实践

个人 coding 实践的沉淀与归档：竞品调研、GitHub 项目分析、可复用经验。

## 三处存档（保持同步）

| 位置 | 说明 |
|---|---|
| 本地 | 本仓库（Obsidian vault 内的 git 工作副本，源 of truth） |
| GitHub | `samlaying/my-coding-practice`（公开备份 + 可分享） |
| 飞书 | 云文件夹「我的coding 实践」+ 多维表格索引 |

> 同步方向：**本地 → GitHub**（`git push`）、**本地 → 飞书**（lark-drive / lark-markdown）。
> 注意：这与 `wiki/` 下其他 4 个 repo 的 `export.sh`（飞书 → 本地）方向相反。

源码参考：`/Users/sam/03-Code`。

## 目录结构

| 文件夹 | 说明 |
|---|---|
| `竞品调研/` | 对标产品调研：定位 / 功能 / 差异化 / 商业模式 / 可借鉴点 |
| `github项目分析/` | 开源项目分析：解决问题 / 架构 / 代码质量 / 能否复用 / 实践记录 |

## 使用方式

1. 新建一篇分析：复制对应文件夹下的 `_template.md` → 重命名为 `<对象名>.md`
2. 填写（没调研 / 没测的留空或标「待补」，**绝不脑补**）
3. `index.md` 里加一行；飞书多维表格里加一行
4. 提交并同步：`git push`（→ GitHub）+ 飞书侧同步（→ 云文件夹）
