# 爆款封面复刻出图 Skill

这个仓库提供一个可直接安装到 Codex 的 Skill，用来做两类事：

1. 参考一张爆款封面图，生成同结构的新封面
2. 复用你自己已经沉淀过的历史封面风格，再生成新封面

仓库默认不包含任何用户私有人像素材、参考封面素材、历史复刻记录。安装后需要用户自己配置。

## 仓库结构

- `SKILL.md`：Skill 主流程
- `agents/openai.yaml`：Skill 卡片信息
- `assets/avatar/`：放用户自己的人像参考图
- `assets/reference-covers/`：放每次复刻用到的参考封面图
- `references/avatar-profile.md`：记录固定人像规则
- `references/style-library.md`：沉淀可复用的历史风格索引
- `references/replication-records/`：保存每次复刻记录

## 使用顺序

### 第 1 步：安装 Skill

可以用 Codex 的 `skill-installer` 从 GitHub 安装，目标目录建议保持为：

```text
~/.codex/skills/video-cover-from-reference
```

安装后重启 Codex。

### 第 2 步：配置固定人像

把你自己的两张参考图放到下面两个路径：

- `assets/avatar/face-reference-closeup.png`
- `assets/avatar/body-reference-halfbody.png`

然后补全：

- `references/avatar-profile.md`

这里要写清楚你的脸部特征、发型、肤色、气质限制，以及后续如果换头像时的更新规则。

### 第 3 步：第一次复刻

第一次没有历史风格库时，直接给 Skill 一张新的参考封面图。

推荐用法：

```text
使用 $video-cover-from-reference，我给你一张参考封面图，再给你一段视频文案。先拆参考图，给我 5 个标题候选，我确认后再出图。
```

第一次跑完后，你需要把这次复刻的结果沉淀到：

- `assets/reference-covers/`
- `references/replication-records/`
- `references/style-library.md`

### 第 4 步：复用历史风格

当你已经有历史风格记录后，可以直接说：

```text
使用 $video-cover-from-reference，复用我之前的某个封面风格，先给我 5 个标题候选，再出图。
```

Skill 会先读：

1. `references/style-library.md`
2. 对应的 `references/replication-records/*.md`
3. 记录里关联的参考封面图和提示词

然后再生成新的封面。

## 人像配置规则

- 仓库不附带任何真实人像
- 默认人物必须优先使用用户自己的固定人像
- 如果用户没有配置人像，Skill 应该先要求用户补齐素材再继续
- 如果用户更新了新头像，直接替换 `assets/avatar/` 里的两张图，并同步更新 `references/avatar-profile.md`

## 复刻记录规则

每次“按参考图复刻”的任务结束后，建议至少记录这些内容：

- 记录名称
- 日期
- 参考图文件名
- 5 个标题候选
- 最终选中的标题
- 参考图拆解提示词
- 复刻结构摘要
- 最终生图提示词
- 主色与辅助色
- 是否使用固定人像
- 是否适合沉淀为历史风格

可以直接复用：

- `references/replication-records/TEMPLATE.md`

## 隐私与开源边界

这个仓库刻意不提交以下内容：

- 用户真实头像图
- 用户自己的封面参考图
- 用户已经跑出来的历史复刻记录

`.gitignore` 已经默认忽略这些运行期资产，避免二次提交时把私有内容传上去。

## 验证清单

安装完成后，至少确认下面几件事：

1. Codex 能识别 `$video-cover-from-reference`
2. `assets/avatar/` 两张图已经放好
3. `references/avatar-profile.md` 已补全
4. 第一次给参考图时，Skill 会先拆图、给 5 个标题，再出图
5. 没有历史记录时，Skill 不会假装可以“复用旧风格”

## 许可证

默认使用 MIT。
