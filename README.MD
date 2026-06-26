

# 小码 MiniMD

一款即开即用、好看、智能的 Markdown 编辑器。

MiniMD 面向经常阅读、整理、修改 Markdown 文件的人。它不要求你先建立知识库，也不规定文档应该放在哪里。打开一个 `.md` 文件，阅读、修改、保存，文档仍然留在本地，归你所有。

![小码 MiniMD 主界面](README_assets/hero.png)

## 为什么做 MiniMD

Markdown 正在成为人与 AI 之间交换信息的常用格式。标题、列表、链接、图片、表格和代码，都可以保存在一个简单、开放的文本文件里。

AI Agent 经常把工作结果保存为 `.md` 文件，提示词、知识资料、项目文档和 Skill 也越来越多地使用 Markdown 编写。我们需要一种足够简单、漂亮、顺手的方式来打开它。

![Markdown 与 AI 文档](README_assets/markdown-format.png)

## 核心特点

- 即开即用：不需要建立知识库，不绑定固定文件夹。
- 所见即所得：标题、加粗、图片、表格会以排版后的形式呈现。
- 本地文件优先：文档保存在本地，编辑后安心保存。
- 侧边栏导航：集中显示大纲和图片，点击即可跳转到对应位置。
- 图片整理：一键整理文档中的图片，重新命名并保存到对应文件夹。
- AI 写作：接入你自己的模型 API，用 AI 辅助写作、修改、续写和校审。

## 打开就能写

MiniMD 适合处理一份随手下载、AI 生成、临时修改或正在写作中的 Markdown 文件。新建或打开文件，写作、修改，保存。

![打开并编辑 Markdown](README_assets/open-and-edit.gif)

## 好看的编辑体验

MiniMD 支持不同背景色和文字主题色。两侧侧边栏可以按需展开或收起；收起侧边栏时，就是一个纯净的 Markdown 阅读和写作空间。

![浅色主题](README_assets/theme-light.png)

![深色主题](README_assets/theme-dark.png)

## 不用记语法

Markdown 是纯文本，但直接用普通文本编辑器打开时，满屏的井号、星号、方括号和链接地址，很容易打断阅读。

MiniMD 会把 Markdown 以更接近最终文档的方式显示出来。标题就是标题，加粗就是加粗，图片和表格也会出现在它们应该出现的位置。你仍然得到标准 Markdown 文件，只是不用一直盯着语法符号。

普通文本编辑器：

![Markdown 源文件](README_assets/markdown-source.png)

小码 MiniMD效果：

![MiniMD 渲染效果](README_assets/markdown-rendered.png)


## 优雅地定位内容

长文档中，找到某一段内容会变得困难。MiniMD 会把文档中出现的大纲和图片集中在侧边栏，点击标题或图片即可跳转到正文中的对应位置。

![侧边栏定位内容](README_assets/navigation.gif)

## 一键整理图片

Markdown 文件里的图片可能来自在线链接、本地文件或临时素材，路径容易散落、丢失、命名混乱。MiniMD 可以读取并渲染这些图片，也可以一键整理文档中的所有图片，按照顺序重新命名，并统一保存到对应文件夹中。

![整理图片](README_assets/image-organizer.png)

## AI 写作能力

MiniMD 不捆绑任何 AI 模型。你可以使用自己惯用的模型 API，在右侧边栏呼出 AI 对话，让它参与写作过程。

### AI 聊天，插入答案

讨论结构、追问答案、梳理逻辑，也可以只是问一句：“接下来还能写些什么？”遇到合适的回答，可以一键插入正文。

![AI 聊天](README_assets/ai-chat.gif)

### 原地修改文字

修改文字时，不必在编辑器和 AI 聊天中来回复制。选中文字，就能直接原地召唤 AI，让它扩写、删减、润色、翻译或改变语气。

![AI 原地修改](README_assets/ai-inline-edit.gif)

### 写不下去时给点灵感

在句末输入召唤字符或者按下快捷键，AI 会根据当前上下文继续联想。按下 `Tab` 接受，按下 `Esc` 放弃。

![AI 续写](README_assets/ai-autocomplete.gif)

### AI 校审纠错

错别字、近义词误用、词语搭配不当，人名、机构名、专有名词前后不一致，以及明显病句和中英文标点误用，都可以交给 AI 扫描并定位。

![AI 校审](README_assets/ai-proofreading.png)

## 运行环境

- macOS 原生应用
- 支持标准 Markdown 文件
- Windows 版本正在开发中



