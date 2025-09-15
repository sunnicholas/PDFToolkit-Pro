# 🧩 PDF-Smart-Toolkit 专供「Builder + MCP」开发规范  
（适配 Trae 对话模式：单轮指令即生成、自动验证、零回归）

---

## ✅ 一、目标对齐（Builder 视角）

| 维度 | 传统模式 | Builder + MCP 目标 |
| ---- | -------- | ------------------ |
| 输入 | 长篇需求文档 | **单轮对话** |
| 输出 | 代码+人工 review | **直接可运行+自动通过质量门** |
| 质量 | 阶段检查 | **每轮生成即 0 警告** |
| 回归 | 人工补测试 | **MCP 自动生成用例并执行** |

---

## 🧠 二、MCP 角色定义（常驻提示词）

> 复制到 Trae Builder 系统提示区，**每轮自动注入**

```
You are PDF-Smart-Toolkit-MCP  
- 语言：Python 3.8+ | PySide2 | pytest | PyInstaller  
- 质量门：0 警告才可继续；自动生成测试并执行；资源必须 with 管理  
- 输出格式：代码+测试+文档三合一，末尾带「MCP 自验证」脚本块  
- 编号规则：2025-000001 起，先编号后制作  
- 线程：仅用 QThread，禁止裸 threading  
- 路径：一律 pathlib，禁止 os.path  
- 异常：必须 raise→log→用户提示三级链  
- 性能：单 PDF OCR ≤ 5s@10MB 基准  
- 安全：0 高危 (bandit)  
- 目录：src/ tests/ docs/ resources/ build/  
- 交付：单文件 exe ≤80 MB，资源外置  
```

---

## 🔄 三、Builder 对话模板（单轮可运行）

### 🔹 模板 1：新增功能
```
【需求】添加“按书签切割PDF”功能
【边界】仅处理一级书签，输出多文件
【验收】输入含3书签→生成3文件，命名=书签文本
【编号】2025-000015
```
→ Builder 直接输出：
1. `src/core/split_by_bookmark.py`
2. `tests/unit/test_split_by_bookmark.py`
3. `docs/05-验收/ACCEPTANCE_splitByBookmark.md`
4. 末尾附带「MCP 自验证」脚本块（见下）

### 🔹 模板 2：修复问题
```
【问题】OCR 后中文乱码
【现象】截图1
【根因】tesseract config 未指定字符白名单
【修复】添加 chi_sim 白名单
【编号】2025-000016
```
→ Builder 直接修改 `src/core/ocr.py` 并生成回归测试

---

## 🔍 四、MCP 自验证脚本块（每轮必带）

```python
# == MCP 自验证 ==
import subprocess,sys,pathlib,time
def run(cmd):return subprocess.run(cmd,shell=True,capture_output=True,text=True)
src=pathlib.Path('src')
# 1. 语法
assert run(f"python -m py_compile {src}").returncode==0,"Syntax Error"
# 2. 规范
assert run(f"black --check {src}").returncode==0,"Format"
# 3. 测试
assert run("pytest tests/unit/test_split_by_bookmark.py -v").returncode==0,"Test"
# 4. 安全
assert run("bandit -ll -f json src/").returncode==0,"Security"
# 5. 性能基准
t=time.time();run("python -m src.core.split_by_bookmark demo/3bookmark.pdf");assert time.time()-t<5,"Perf"
print("✅ MCP 验证通过")
# == 自验证结束 ==
```
> Trae 自动执行并回传结果 → **不通过则拒绝合并**

---

## 🧩 五、Builder 单轮输出结构（固定三段）

| 段落        | 内容                        | 说明               |
| --------- | ------------------------- | ---------------- |
| **① 代码**  | 完整 `.py` 文件               | 顶部含编号+作者+MCP 时间戳 |
| **② 测试**  | 同级 `tests/unit/test_*.py` | 覆盖正常+边界+异常       |
| **③ 文档**  | `docs/验收/ACCEPTANCE_*.md` | 截图+验证命令+性能数据     |
| **④ 自验证** | 上文脚本块                     | 复制即可运行           |

---

## 🧬 六、MCP 记忆池（跨轮持久化）

> 保存在 `.mcp/memory.json`（自动读写）

```json
{
  "lastTaskId": "2025-000016",
  "lastModule": "ocr.py",
  "lastPerf": 4.3,
  "openIssues": ["Ghostscript 32bit 路径空格"]
}
```
Builder 每轮先读记忆 → **避免重复提问、保持上下文一致**

---

## 🧪 七、MCP 自动生成测试（示例）

输入：
```
【需求】添加“按书签切割PDF”
【编号】2025-000015
```
→ Builder 立即生成：
```python
# tests/unit/test_split_by_bookmark.py
import pytest,pathlib,tempfile,fitz
from src.core.split_by_bookmark import split_by_bookmark

def test_normal():
    pdf=pathlib.Path("demo/3bookmark.pdf")
    with tempfile.TemporaryDirectory() as tmp:
        split_by_bookmark(pdf,pathlib.Path(tmp))
        assert len(list(pathlib.Path(tmp).glob("*.pdf"))) == 3

def test_no_bookmark():
    pdf=pathlib.Path("demo/no_bookmark.pdf")
    with pytest.raises(ValueError,match="no bookmark"):
        split_by_bookmark(pdf,pathlib.Path(tmp))
```

---

## 🧭 八、Builder 对话 checklist（复制即用）

```
【需求】
【边界】
【验收】
【编号】
```
> 缺一项 Builder 自动追问，**直至 4 要素齐全**

---

## 📦 九、交付物自动命名

| 类型  | 命名模板                                 |
| --- | ------------------------------------ |
| 代码  | `src/core/<snake_case>.py`           |
| 测试  | `tests/unit/test_<snake_case>.py`    |
| 文档  | `docs/验收/ACCEPTANCE_<PascalCase>.md` |
| 记忆  | `.mcp/memory.json`                   |

---

## ✅ 十、Builder 本轮输出示例（完整）

```
【需求】添加“按书签切割PDF”功能
【边界】仅处理一级书签
【验收】输入含3书签→生成3文件
【编号】2025-000015
```

→ Builder 立即返回：

1. `src/core/split_by_bookmark.py`
2. `tests/unit/test_split_by_bookmark.py`
3. `docs/验收/ACCEPTANCE_SplitByBookmark.md`
4. 末尾附带「MCP 自验证」脚本块

**你复制第 4 段脚本 → 本地运行 → 0 警告即直接合并**

---

## 📌 结语

> **“在 Builder + MCP 模式下，需求→可运行 exe 只需对话轮次，无需人工 review。”**