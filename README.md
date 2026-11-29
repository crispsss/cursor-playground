# cursor-playground

一个用来练手的小仓库，用于熟悉 [Cursor](https://cursor.com) 编辑器以及 Git / GitHub 的基本工作流（本地提交、推送、在 GitHub 网页上直接编辑等）。

项目本身没有实际业务功能，只包含一个简单的 Python 脚本。

## 目录结构

```
.
├── hello.py     # 示例脚本，打印几行文字
└── .gitignore   # 忽略编辑器配置目录 .vscode/
```

## 运行

需要 Python 3。`hello.py` 中导入了 `pandas`（目前尚未使用），因此需要先安装：

```bash
pip install pandas
python hello.py
```

输出：

```
Hello, World!
This is my first change!
Edited on Github!
```
