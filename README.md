# LingChat 默认游戏数据

本仓库是 [LingChat](https://github.com/Stellar-Moon-Team/LingChat) 引擎的**默认游戏数据**：随安装包分发的内置角色、剧本、背景与环境音。

## 目录结构

```
characters/   内置角色（立绘 avatar/、设定 settings.yml、关系 relations.yml）
scripts/    
  内置剧本（按角色组织：story_config.yaml、Chapters/、Assets/）
backgrounds/  通用背景图
ambients/     环境音效
```

## 许可与署名

除非文件另有说明，本仓库全部内容采用 **CC BY-NC-SA 4.0**（署名 - 非商业性使用 - 相同方式共享）授权，版权归 **Stellar-Moon-Team** 所有。

你可以自由地复制、分发、改编本仓库内容用于**非商业**目的，但必须：

- **署名（BY）**：注明来自 Stellar-Moon-Team 的 LingChat 默认数据，并链接到本仓库；
- **非商业（NC）**：不得用于商业目的；
- **相同方式共享（SA）**：改编后须以 CC BY-NC-SA 4.0 继续分发。

完整条款见 [LICENSE](LICENSE)。

> 注意：打包了本数据的 LingChat 安装包整体仍受上述非商业条款约束。将默认素材用于任何商业分发前，请单独取得授权或替换为你自己拥有权利的资源。

## 使用方式（开发者）

本仓库的二进制资源（图片、音频）通过 **Git LFS** 存储。直接 `git clone` 只会拿到指针文件，需要安装 git-lfs 才能获取真实内容：

请优先使用镜像地址，与主仓基本上无差异（中国大陆访问更快）：

```bash
git clone https://www.modelscope.cn/datasets/lingchat-research-studio/LingChat-data-mirror
# 若已克隆出指针，补拉真实文件：                                                       git lfs pull                                                                           ```

需要提交 pr 时在 remote 添加 github 主仓地址即可

> 注：引擎侧的 `scripts/prepare-game-data.mjs` 会优先从镜像、回退从 GitHub 自动拉取本仓库到 `data/game_data`，开发者无需手动执行上述步骤。
