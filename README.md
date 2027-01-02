<h1 align="center"><img src="assets/cover.png" alt="DSH 对话标记 · 再长的对话，也能回到那一句。" width="100%"></h1>

<p align="center">
  <strong><a href="https://github.com/lanche0915/dsh-plugin-conversation-bookmarks/releases/latest/download/dsh-plugin-conversation-bookmarks.zip">↓ 下载 DSH 对话标记 1.4.2</a></strong>　 ·　 <a href="#install">三步安装</a>　 ·　 <a href="GUIDE.md">使用手册</a>　 ·　 <a href="https://github.com/lanche0915/conversation-bookmarks">Codex 和 ZCode 版</a>
</p>

**给 DeepSeek Harness 的长对话加一层可回看的笔记。** 选中一句话，写下为什么在意。下次点摘录回到原文，或把几轮回答里的线索摆到同一张白板上。

**1.4.2 更新 · 在画布上看见最新划线和想法**

- 重新打开「整理思绪」，未改写的摘录和编号跟随当前划线。取消划线后，普通卡片腾出位置，改写过或连过线的卡片继续保留。
- 有想法的摘录下方会显示一张浅黄色折角便签。点击小灯泡展开全文，按 Esc 收起。便签只在插件中显示，不写入 Obsidian 白板。

## 「整理思绪」· 从两句摘录到一个可验证的猜想

![在整理思绪里，把图书馆的两条观察连到一个猜想，再分出验证方法和试行方案。](assets/board.png)

“靠窗的座位坐满了”和“楼上还有不少空位”分散在两轮回答里。标记这两句话，打开「整理思绪」，它们就成了两张独立卡片。再补一张自己的猜想，拖线连到验证方法。**原文和标记都保持原样。**

- **手动画关系。** 双击空白新建，拖动卡片边缘的圆点连线。实线、虚线、单向和双向箭头都能选。也能框选、分组、改色、撤销和重做。
- **离线也能画。** 点右侧书签 → 底部齿轮 →「功能指南」。启用整理思绪后可仅存当前客户端，或在支持目录授权的窗口选择文件夹。
- **交给 Obsidian 继续编辑。** 授权仓库根目录后，双方可以读写同一份 `.canvas`。新建目录需先在 Obsidian 中打开一次。如果窗口不支持目录授权，可从画布右上角导出文件。

[下载示例白板](https://raw.githubusercontent.com/lanche0915/dsh-plugin-conversation-bookmarks/main/assets/library.canvas) · [存储与接入说明](GUIDE.md#整理思绪与-obsidian) · [查看 1.4.2 发布说明](https://github.com/lanche0915/dsh-plugin-conversation-bookmarks/releases/tag/v1.4.2)

## 回到原文，也带走当时的想法

![选中文字，切换高亮颜色，写下想法，跨对话跳回原文，再导出 Markdown](assets/demo.gif)

<p align="center"><sub>16 秒演示 · 使用模拟对话，展示早期版本的标记和导出流程</sub>　<a href="assets/sample.md">查看演示导出的笔记 ↗</a></p>

| 想做什么 | 在对话里这样做 |
| --- | --- |
| 留住一句结论 | 选中文字，点书签。用七种颜色区分结论、疑问和待办。需要上下文时，点「标记这段」。 |
| 记住自己的判断 | 点灯泡写想法。再次选中高亮里的插句，可用「省略」精简摘录。 |
| 回到另一次讨论 | 在「全部对话」里点摘录，自动打开原会话并加载历史。按轮折叠，或点顶部白色拉手回到第一轮。 |
| 让图表跟着原话走 | 打开框选截图，一条摘录可以追加多张图。预览时按方向键翻页。 |
| 带走一份完整笔记 | 点「保存为 Markdown」，让摘录、想法和内嵌图片按对话分组，放进同一份文件。 |

<details>
<summary><strong>查看截图功能</strong> · 从框选到保存</summary>

选中一句话，点剪刀，拖出要保留的范围。按 Esc 可取消。下次点「已保存截图」就能重新查看。

![在模拟对话中框选要保留的区域](assets/capture.png)
![标记面板里可以找到已保存的图片](assets/captured.png)

</details>

<a id="install"></a>

## 三步安装

**1 · 下载并解压**　[下载 dsh-plugin-conversation-bookmarks-1.4.2.zip](https://github.com/lanche0915/dsh-plugin-conversation-bookmarks/releases/download/v1.4.2/dsh-plugin-conversation-bookmarks-1.4.2.zip)，解压到准备长期保留的文件夹。带版本号和不带版本号的插件 ZIP 内容相同，任选一个即可。GitHub 自动生成的 `Source code` 压缩包只包含项目介绍和演示文件。

**2 · 添加本地插件**　进入解压后能直接看到 `package.json` 的那一层文件夹，复制地址栏里的完整路径。打开 DeepSeek Harness，依次点 **插件 → 添加插件**，把路径粘贴进输入框。

<details>
<summary>在哪里粘贴路径？展开查看 DSH 界面</summary>

![DSH 添加插件对话框，第一行输入框可填写本地目录路径](assets/add.png)

例如，若清单在 `D:\Plugins\dsh-plugin-conversation-bookmarks\package.json`，就填写 `D:\Plugins\dsh-plugin-conversation-bookmarks`。只填目录，去掉两端引号。

</details>

**3 · 启用并试用**　核对插件名 `dsh-plugin-conversation-bookmarks`，点「安装」并启用。从左侧会话列表打开一个对话，在主对话区选中自己提问里的一句话，点击「引用文本」旁的书签，就能保存第一条标记。

> [!TIP]
> 装好后没看到书签？先在「已安装」中检查「对话标记」是否启用。仍未显示时，等正在执行的任务结束，完全退出 DSH 后重新打开。安装后请保留解压目录。

## 哪些文字可以标记？

**在主对话区选中文字，看到「引用文本」旁的书签就能标记。**

- **从左侧列表打开的对话可以标记。** 侧栏里直接显示的嵌入式子对话暂不支持。
- **回复生成时，仍能标记提问和前面可以引用的内容。** 正在输出的文字要等 DSH 允许引用后再选。
- **同一正文块可以跨段选，不同消息要分开标记。** 比如，先标记提问，再标记回答。之后可以在「整理思绪」里把两张卡片连起来。

## 使用前了解这三点

- **兼容性**　1.4.2 已在 DSH `0.4.0-rc.2` Windows 桌面版和 Web 版用模拟对话测试。无需另开调试端口或启动独立助手。其他版本尚未验证。
- **本地存储**　插件自身不调用模型。标记与截图保存在当前客户端或浏览器中，设备之间不会自动同步。清除应用数据前请导出笔记和白板。直接保存到仓库的白板可能随仓库同步。导出的 Markdown 用于阅读，无法直接导回。分享前请检查里面的原文和截图。
- **定位与截图**　原文变更或删除后可能无法定位。截图由页面渲染生成，外部图片、视频或复杂排版可能显示不全。

<details>
<summary>升级、卸载与文件校验</summary>

升级前先导出重要笔记。若装有旧版，在 DSH 插件管理中停用并卸载旧插件，再按上面的步骤安装。暂时不用时可以只停用插件，界面上的控件和高亮会随之隐藏。

在下载目录中打开 PowerShell，运行以下命令。

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath .\dsh-plugin-conversation-bookmarks-1.4.2.zip
```

v1.4.2 安装包的 SHA-256 为 `2f01b5dd225a53fd742c6d5b7898555ed2f2d2799272ed29f0b2d7f323b0a992`。

</details>

---

**兰彻** · [版本说明](https://github.com/lanche0915/dsh-plugin-conversation-bookmarks/releases/tag/v1.4.2) · [第三方许可](THIRD-PARTY.md) · [DeepSeek Harness 官网](https://www.deepseek.com/zh/harness/)

## 插件使用与授权

**个人和企业内部均可免费安装、使用。** 分享时请发[官方发布页](https://github.com/lanche0915/dsh-plugin-conversation-bookmarks/releases/latest)，请勿转载 ZIP。公开仓库提供说明与演示，插件开发源码未公开。允许学习已公开部分、修改自用，不授权散布改版或将插件集成到商业产品。商业合作须事先取得书面授权。

[软件许可全文](./LICENSE) · [商业授权](./COMMERCIAL.md) · [素材许可](./ASSETS-LICENSE.md) · [第三方组件](./THIRD-PARTY.md)
