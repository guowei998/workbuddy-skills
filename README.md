# workbuddy-skills

WorkBuddy 本机技能（`~/.workbuddy/skills/`）的受控副本，用于换电脑后恢复。

## 目录

```
unslop/        UI 反 AI 味改造技能
```

## unslop

| 项 | 内容 |
| --- | --- |
| 用途 | 把「一眼 AI 生成」的界面改成有设计感、只属于该产品的界面 |
| 原作者 | Damir Sokolovsky（[@heydamir](https://x.com/heydamir), [heydamir.design](https://heydamir.design/unslop)） |
| 上游仓库 | https://github.com/heydamir/unslop |
| 许可 | CC BY 4.0 —— 使用、修改、商用均可，需保留署名并链回原仓库 |

本目录为上游 `skills/unslop/` 的逐字节副本（12/12 文件大小与上游一致），未作改动。

### 已知缺失

`references/refs/` 下 5 张 webp 参考图未纳入（约 1.2 MB 二进制）。补全方法：

```bash
git clone https://github.com/heydamir/unslop /tmp/unslop-upstream
cp -r /tmp/unslop-upstream/skills/unslop/references/refs/. ~/.workbuddy/skills/unslop/references/refs/
```

不影响审计与九道改造工序，只影响「看图取风格」那一步。

### 新电脑安装

**方式一：从本仓库（不含参考图）**

```bash
git clone https://github.com/guowei998/workbuddy-skills ~/workbuddy-skills
mkdir -p ~/.workbuddy/skills
cp -r ~/workbuddy-skills/unslop ~/.workbuddy/skills/
```

Windows PowerShell：

```powershell
git clone https://github.com/guowei998/workbuddy-skills $HOME\workbuddy-skills
New-Item -ItemType Directory -Force $HOME\.workbuddy\skills
Copy-Item -Recurse $HOME\workbuddy-skills\unslop $HOME\.workbuddy\skills\
```

**方式二：直接从上游（含参考图，推荐）**

```bash
git clone https://github.com/heydamir/unslop ~/unslop-upstream
cp -r ~/unslop-upstream/skills/unslop ~/.workbuddy/skills/
```

装好后重开一个 WorkBuddy 会话，技能列表才会刷新。

> 若网页上传时子目录被拍平（仓库根目录直接是 `SKILL.md`，没有 `unslop/` 文件夹），把整个仓库克隆成技能目录即可：
>
> ```bash
> git clone https://github.com/guowei998/workbuddy-skills ~/.workbuddy/skills/unslop
> ```

### 可选依赖

技能核心（审计 + 九道工序）零依赖。仅「故事视频」功能需要：

- Playwright：`npm install -D playwright && npx playwright install chromium`
- ffmpeg：能直接在 PATH 里调用即可
