# Art-Books

艺术史刷题（ArtHistoryQuiz）的私有规范化书目仓库。每个书目包含：

- `book-package.json`：`arthistory.book-package/1` 规范的书目包（目录、知识点、题目、答案与逐条引用）
- `cover.jpg`：书目封面
- `images/`：随书目打包的压缩配图（最长边 1280px，JPEG q80）

## 目录结构

```text
index.json                                  # 分类与书目索引（App 在线书库读取）
books/<category>/<book-id>/book-package.json
books/<category>/<book-id>/cover.jpg
books/<category>/<book-id>/images/*.jpg
docs/                                       # 书目包规范与知识点提取流程
```

## 当前收录

### 中国美术史（`chinese-art-history`）

- **《中国美术简史》新修订本** — 中央美术学院美术史系中国美术史教研室 编著，中国青年出版社 2010；346 题 / 134 个知识点 / 33 章；包路径 `books/chinese-art-history/cn-art-brief/book-package.json`

### 外国美术史（`world-art-history`）

- **《外国美术简史》彩插增订版** — 中央美术学院人文学院美术史系外国美术史教研室 编著，中国青年出版社 2014；136 题 / 40 个知识点 / 8 章；包路径 `books/world-art-history/world-art-brief/book-package.json`

## 发布与更新

1. 使用 `tools/build_art_books.py` 生成/校验书目包后，将对应目录提交到 `books/<category>/<book-id>/`。
2. 更新 `index.json` 中该书的版本号、题量、知识点数量与难度指数。
3. 答案以不透明的选项 ID 存储，App 每次作答都会重新打乱选项显示顺序；请勿把选项字母写进题干或答案。
4. 新增书籍前请阅读 `docs/book-package-format.md` 与 `docs/KNOWLEDGE_EXTRACTION_WORKFLOW.md`。
