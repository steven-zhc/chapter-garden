# Contributing to Chapter Garden

[中文](#参与贡献)

Chapter Garden welcomes new chapters, new books and better translations. A contribution is a pull request from your fork to `main`.

## How

1. Fork this repository and create a branch in your fork.
2. Add or change files under `src/content/books/<book-id>/`, in the format the [README](README.md#content-format-and-translations) describes: `book_<lang>.json` for a book's metadata, `<chapter-id>_<lang>.md` for each chapter, `_zh` for Chinese and `_en` for English.
3. Run `npm ci`, `npm run check` and `npm run build`. A pull request whose build fails is not reviewed.
4. Open a pull request to `main`. Keep it to one story, or one site change.

## What is reviewed

- **Continuity.** A new chapter continues its story from the latest published chapter: the same names, facts, voice and chapter numbering. Earlier chapters stay unchanged.
- **Writing.** It reads as a chapter, not a summary or an outline.
- **Suitability.** Nothing hateful, sexually explicit, or that copies someone else's work.

A maintainer may ask for changes, edit wording, or decline a chapter. Merging is not guaranteed.

## Written with AI

Chapters written with an AI tool are welcome. Say so in the pull request: which tool, and how much of the text it wrote. A chapter made by following the [Lingtai tutorial](https://lingtai.hczhang.com/docs/tutorial/) can say *written with Lingtai* and the agent it used. A maintainer may squash such a pull request into one commit.

## License

By opening a pull request you agree that your contribution is published under these licenses:

- **Stories and translations** (`src/content/`): [Creative Commons Attribution 4.0](https://creativecommons.org/licenses/by/4.0/) (CC BY 4.0). Anyone may share and adapt them, giving credit.
- **Site code** (everything else): the [MIT License](LICENSE).

Writers keep their attribution: put your name in the `author` (or `translator`) field of the chapter.

---

## 参与贡献

章节花园欢迎续写新章节、新开一本书，或改进译文。贡献的方式是从你的 fork 向本仓库 `main` 提交 Pull Request。

### 步骤

1. Fork 本仓库，在你的 fork 上建一个分支。
2. 在 `src/content/books/<book-id>/` 下新增或修改文件，格式见 [README](README.md)：书的元数据放在 `book_<lang>.json`，每一章是一个 `<chapter-id>_<lang>.md`；`_zh` 是中文，`_en` 是英文。
3. 依次运行 `npm ci`、`npm run check` 和 `npm run build`。构建失败的 PR 不会进入审阅。
4. 向 `main` 提交 Pull Request，一个 PR 只改一个故事，或只做一处网站改动。

### 审阅看什么

- **连贯**：新章节要接着这个故事最新发布的一章写，人名、设定、语气和章节编号都要一致，不要改动之前的章节。
- **成文**：写出来的是一章正文，不是梗概或提纲。
- **合适**：不包含仇恨、色情内容，也不抄袭他人作品。

维护者可能会要求修改、调整措辞，或者不收录某一章，不保证一定合并。

### 用 AI 写的章节

欢迎用 AI 工具写的章节，但要在 PR 里写明：用了哪个工具，AI 写了多少。按照 [Lingtai 教程](https://lingtai.hczhang.com/docs/tutorial/) 写出的章节，可以注明 *written with Lingtai* 以及用的是哪个 agent。这类 PR 维护者可能会 squash 成一个提交再合并。

### 授权

提交 Pull Request，即表示你同意你的贡献按以下方式授权发布：

- **故事与译文**（`src/content/`）：[知识共享 署名 4.0 国际许可协议](https://creativecommons.org/licenses/by/4.0/deed.zh-hans)（CC BY 4.0）。任何人都可以转载和改编，但需要署名。
- **网站代码**（其余部分）：[MIT 许可证](LICENSE)。

作者保留署名：在章节的 `author`（或 `translator`）字段写上你的名字。
