<h1 align="center"><img src="assets/cover.png" alt="DSH 对话标记 · 再长的对话，也能回到那一句。" width="100%"></h1>

<p align="center">
  <strong><a href="https://github.com/lanche0915/dsh-plugin-conversation-bookmarks/releases/download/v1.3.1/dsh-plugin-conversation-bookmarks-1.3.1.zip">⬇ 下载 v1.3.1 安装包</a></strong>　 ·　 <a href="#install">三步安装</a>　 ·　 <a href="GUIDE.md">使用手册</a>　 ·　 <a href="https://github.com/lanche0915/dsh-plugin-conversation-bookmarks/issues">反馈问题</a>
</p>

**DSH 对话标记** 是一款为 DeepSeek Harness 制作的第三方原生插件。读到值得留住的一句话，选中它，写下你为什么在意。下次准备汇报，点一下摘录，就能打开当时的对话，回到原文。

![操作演示。选择一句回答、切换高亮颜色、写下想法，从全部对话跳回另一段原文，最后导出 Markdown。](assets/demo.gif)

<p align="center"><sub>16 秒操作演示 · DSH 0.4.0-rc.2 Web 版 · 使用模拟对话</sub>　<a href="assets/sample.md">查看这次演示导出的笔记 ↗</a></p>

**1.3.1 更新**　标记面板会显示在固定按钮上方。同一轮对话里的文字和截图可以一起折叠，多图预览支持方向键翻页。

## 把一句话变成一条有来处的笔记

| 你想做什么 | 在对话里这样做 |
| --- | --- |
| 🟡 留住一句结论 | 选中文字，点书签。七色高亮可以区分结论、疑问和待办。想保留上下文，点「标记这段」。 |
| 💡 记住当时的想法 | 点灯泡写批注，按 Enter 保存。重新选中高亮的部分，还能把冗长的插句省略掉。 |
| 🔖 找回另一次讨论 | 点右侧书签，切到「全部对话」，点摘录就能跨会话定位。旧消息按需加载，滚动鼠标可中止。 |
| 📷 连图一起带走 | 在面板设置里开启框选截图，同一条标记可追加多张图，支持预览、缩放和另存 PNG。 |
| 📝 整理到 Obsidian | 选择当前或全部对话，点「保存为 Markdown」。原文、想法和内嵌图片按对话分组，保存在同一份文件里。 |

<details>
<summary><strong>查看截图功能</strong> · 从框选到保存</summary>

选中一句话，点剪刀，拖出要保留的范围。按 Esc 可取消。下次点「已保存截图」就能重新查看。

![在模拟对话中框选要保留的区域](assets/capture.png)
![标记面板里可以找到已保存的图片](assets/captured.png)

</details>

<a id="install"></a>

## 三步安装

**1 · 下载并解压**　[下载 dsh-plugin-conversation-bookmarks-1.3.1.zip](https://github.com/lanche0915/dsh-plugin-conversation-bookmarks/releases/download/v1.3.1/dsh-plugin-conversation-bookmarks-1.3.1.zip)，解压到准备长期保留的文件夹。请选发布页中这个带版本号的附件，GitHub 自动生成的 `Source code` 压缩包只包含项目介绍和演示文件。

**2 · 添加本地插件**　进入解压后能直接看到 `package.json` 的那一层文件夹，复制地址栏里的完整路径。打开 DeepSeek Harness，依次点 **插件 → 添加插件**，把路径粘贴进输入框。

<details>
<summary>在哪里粘贴路径？展开查看 DSH 界面</summary>

![DSH 添加插件对话框，第一行输入框可填写本地目录路径](assets/add.png)

例如，若清单在 `D:\Plugins\dsh-plugin-conversation-bookmarks\package.json`，就填写 `D:\Plugins\dsh-plugin-conversation-bookmarks`。只填目录，去掉两端引号。

</details>

**3 · 启用并试用**　核对插件名 `dsh-plugin-conversation-bookmarks`，点「安装」并启用。在主对话中选中一段已完成的回复，看到「引用文本」旁的书签和灯泡就可以开始了。

> [!TIP]
> 装好后没看到书签？先在「已安装」中检查「对话标记」是否启用。仍未显示时，等正在执行的任务结束，完全退出 DSH 后重新打开。安装后请保留解压目录。

## 使用前了解这三点

- **兼容性**　已在 Windows 桌面版 DSH `0.4.0-rc.2` 和 Web 版 `0.4.0-rc.1 / rc.2` 验证。无需另开调试端口或启动独立助手。其他版本尚未验证。
- **本地存储**　插件自身不调用模型。标记与截图保存在当前客户端或浏览器中，设备之间不会自动同步。清除应用数据前请导出。导出的 Markdown 用于阅读，无法直接导回。分享前请检查里面的原文和截图。
- **定位范围**　支持主对话中能引用的正文。正在生成的回复、侧栏嵌套对话和跨消息选区暂不支持。原文变更或删除后可能无法定位。截图由页面渲染生成，外部图片、视频或复杂排版可能显示不全。

<details>
<summary>升级、卸载与文件校验</summary>

升级前先导出重要笔记。若装有旧版，在 DSH 插件管理中停用并卸载旧插件，再按上面的步骤安装。暂时不用时可以只停用插件，界面上的控件和高亮会随之隐藏。

在下载目录中打开 PowerShell，运行以下命令。

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath .\dsh-plugin-conversation-bookmarks-1.3.1.zip
```

v1.3.1 安装包的 SHA-256 为 `866c70e1910f00b23cea92289b6aa758f3e7d61cdea3fcf904ab12b08eff40dc`。

</details>

---

**兰彻** · [版本说明](https://github.com/lanche0915/dsh-plugin-conversation-bookmarks/releases/tag/v1.3.1) · [第三方许可](THIRD-PARTY.md) · [DeepSeek Harness 官网](https://www.deepseek.com/zh/harness/)

## 插件使用与授权

**个人和企业内部均可免费安装、使用。** 分享时请发[官方发布页](https://github.com/lanche0915/dsh-plugin-conversation-bookmarks/releases/latest)，请勿转载 ZIP。公开仓库提供说明与演示，插件开发源码未公开。允许学习已公开部分、修改自用，不授权散布改版或将插件集成到商业产品。商业合作须事先取得书面授权。

[软件许可全文](./LICENSE) · [商业授权](./COMMERCIAL.md) · [素材许可](./ASSETS-LICENSE.md) · [第三方组件](./THIRD-PARTY.md)
