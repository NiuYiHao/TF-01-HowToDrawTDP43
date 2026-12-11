# 如何画TDP-43图片？

背景痛点：没有TDP43体系的逻辑清晰的图版

pipeline：

1. 上传Data
2. 求解它。数据在哪里下载，项目的依赖（比如如何部署），如何跑通，会产出哪些文件，最后的图片是怎样的。
3. 使用 [**scientific-python/cookie**](https://github.com/scientific-python/cookie) 完成**环境初始化、目录改造与核心代码基础设施**
4. **研发与实验管线**：

   1. 在项目根目录新建 `configs/default.yaml`。把所有数据路径、随机种子、模型超参数集中管理，**严禁在 Python 代码里写死数字或路径**。
   2. 在 Notebook 里快速试错，但把核心逻辑沉淀在 `src/`，并用配置文件驱动端到端流水线。
   3. 编写顺序流水线脚本（`scripts/`）：为了保证实验可复现，将整个计算流程拆解为**按数字编号的独立脚本**放在 `scripts/` 下。每个脚本只做一件事，并把中间结果保存到 `data/processed/` 或 `results/`：
   4. 第 4 步：并行构建Demo Data与单元测试：生成 data/demo/，编写核心算法测试（`tests/test_analysis.py`），收工前执行质检与版本保存：

      ```
      ruff check --fix .   # 自动格式化代码、清理未使用的 import
      pytest               # 确保新写的代码没有破坏原有功能
      git commit -am "feat: implement core analysis pipeline"
      ```
   5. 项目检查 Pipeline：**检查配置与路径**、**检查模块化与导入**、**检查顺序流水线**、**检查 Demo 数据与单元测试**、**检查代码规范、测试与 Git 状态**
5. 上传求解后的分子轨迹
6. 画图

## 首次提交

建立了README后，

```Shell
git init
git add .
git commit -m "first commit"
git branch -M main
git remote add origin <你的仓库地址>
git push -u origin main
```

## 登录问题：用 GitHub 官方工具 gh 一键网页登录

1. 安装 `gh`（在 PowerShell 运行）：

```powershell
winget install --id GitHub.cli -e --source winget
```

2. 重开一个 PowerShell 窗口，运行：

```powershell
gh auth login
```

按提示一路选 `GitHub.com` → `HTTPS` → `Login with a web browser`，在弹出的网页里点确认授权。

3. 授权完成后，回到项目目录再运行：

```powershell
git push -u origin main
```

## 在本地做了修改，想要同步到github？

以后每次你在本地改了文件，想同步到 GitHub 上，只需要跑这 **3 句固定口诀**：

```Shell
git add .
git commit -m "这里写一句你改了什么"
git push
```
