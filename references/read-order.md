# 读源码的顺序

按序打开。五句已经能答就停。不要通读仓库，不要先看 star。

1. 许可文件。没有许可就写明没有，再决定要不要继续。
2. README 只取三样：它声称的一件事、安装命令、入口指向。广告句不作依据。
3. 清单和入口，命中一种就停，不每种都读：
   - skill：`SKILL.md`，以及它点名要执行的 `scripts/`
   - Node：`package.json` 的 `bin`、`main`、`scripts`（尤其 `preinstall` / `install` / `postinstall`），以及锁文件在不在
   - Python：`pyproject.toml` 或 `setup.py` / `setup.cfg` 的入口，加上依赖文件
   - Go / Rust：`cmd/` 或一个 `main`，加上 `go.mod` / `Cargo.toml`
   - 单文件 CLI：那个文件里的参数解析和子命令分发
4. 从入口往下跟一层。只看输入、输出、网络、写文件、写外部 API。不跟进框架内部。
5. 拿介绍里最主要的一个功能，在源码里搜实现。搜不到就记「介绍与源码不一致」。
6. 在已打开的文件里搜这些词，只记命中的文件和它在做什么：`api_key`、`token`、`secret`、`postinstall`、`curl`、`eval`、`subprocess`、`child_process`、`os.system`。没有命中就写没有。
