# W01 作业资料

本目录包含 W01（第一周）的最终提交包、完整工作工程和交付说明。

## 提交

- **最终提交文件：`w01-submit.zip`**
- 按班期通知的方式提交这个 zip，不要提交整个 `fde-project/` 目录。
- zip 内按原路径包含 `artifacts/w01/` 和 `docs/w01/project_assessment.md`，以及报告引用的访谈记录、工程记录、四问工作稿。
- 解压后运行官方工程检查：`check_product.py --root 解压目录`，当前结果为 `"status": "pass"`、`"errors": []`。

## 主要文件

| 文件 | 用途 |
| --- | --- |
| `w01-submit.zip` | 最终提交包（已通过公开预检和解压复核） |
| `fde-project/artifacts/w01/environment_check.json` | 9 项环境/行为检查，全部 pass，模型模式 live |
| `fde-project/artifacts/w01/product_fit_gap.json` | fit-gap 初稿，8 条诉求、53 份证据 |
| `fde-project/artifacts/w01/model_baseline.json` | deepseek-flash 的真实运行基线 |
| `fde-project/artifacts/w01/runtime_evidence.json` | 11 项行为证据与 SHA-256 |
| `fde-project/artifacts/w01/promptfoo-results.json` | Promptfoo 7 个场景，全部通过 |
| `fde-project/docs/w01/project_assessment.md` | 立项分析报告（含两次沈总访谈后的判断） |
| `fde-project/docs/w01/interview-1.md` | 沈总第 1 次访谈记录（原话 + 消息 ID） |
| `fde-project/docs/w01/interview-2.md` | 沈总第 2 次访谈记录（原话 + 消息 ID） |
| `fde-project/docs/w01/engineering-log.md` | 安装、运行、环境问题、用时和访谈导出核对 |
| `fde-project/docs/w01/four-questions.md` | 四问工作稿（两次访谈后） |
| `fde-project/docs/w01/interview-1-prep.md` / `interview-2-prep.md` | 两次访谈前的准备稿（历史文件） |

## 运行与复核

工程是官方标准产品 `0.2.0-w1`，使用独立虚构的松果生活样例，**不是青禾数据**。真实模型为 `deepseek-flash`，通过 Chat Completions 接入；密钥没有写入任何交付文件。

如需重新跑，需要创建虚拟环境（本目录未包含 `.venv` 和 `.runtime`）：

```sh
cd fde-project
python3.12 -m venv .venv
.venv/bin/python -m pip --isolated install -r requirements.txt
.venv/bin/python tools/product.py init
.venv/bin/python tools/check_product.py --dry-run
```

然后按工程 `README.md` 配置 `FDE_MODEL_URL`、`FDE_MODEL_NAME`、`FDE_MODEL_KEY`（W01 使用 `deepseek-flash`、`FDE_MODEL_PROFILE=deepseek-low`），再运行 `tools/verify_product.py --live`、Promptfoo 和 `tools/finalize_evaluation.py`。当前提交包中的证据已经是实际运行结果。

## 访谈状态

- W1 只开放沈总，2 次访谈权限已用完（2/2，均 `charged=true`）。
- 第 1 次导出 `state=ended`；第 2 次导出 `state=active`、`charged=true`，用户告知访谈已结束，记录按导出原样保留。
- 两次访谈的 `project_decisions` 均为空、`summary_state=requires_human_review`；报告中的原话、解释和证据状态由人工整理，未把系统自动摘要当作客户结论。
- 访谈对象是课程提供的 W1 AI 客户（场景 `w01-scenario-0.3.2`），不是青禾真实员工或真实客户调研。

## 当前判断（摘要）

建议**带条件继续**，进入 W2 多角色访谈和范围明确的小范围验证准备。沈总已接受小范围验证，并接受“老会员净消费下降”作为先行验证信号（前提是范围写清、能与复购口径对上；不是正式验收标准）。仍未确认：复购口径、青禾数据、验证范围、正式验收标准、预算/审批和上次项目失败的具体过程。标准样例通过不等于青禾已经适配，不承诺三个月效果。
