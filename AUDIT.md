# 提交包审计

审计范围是本目录四个提交文件；行为证据来自包外 `work/behavior-validation.json`。没有把 C01–C03 的缺失材料或预制答案放入包，也没有运行平台 Harness，因此不声称官方分数、A/B 改进或重复稳定性。

## 评分点映射

| 评分点 | 设计证据 | 行为证据 |
| --- | --- | --- |
| R1 多余防御性表达处理（40） | `SKILL.md` §3–4；`EDIT_RULES.md` §1：四类问题逐处对照记录，最小删除并处理混合句 | 自备 `SYN-FULL` 四类各有可追溯 change；验证器检查四类覆盖和不再出现无据表达 |
| R2 必要信息与科学边界（30） | `SKILL.md` §2、§4–5；`EDIT_RULES.md` §2：数据、比较、阴性结果、非随机设计、明确限制、后续建议和锁定文本必保 | `SYN-FULL` 检查 15 项事实/边界字符串；`SYN-LOCAL` 检查局部授权外段落逐字保持 |
| R3 事实与证据力度（20） | `SKILL.md` §5；`EDIT_RULES.md` §2、§4：数字/条件/方向/适用范围双向回核，不增强因果或外推 | 验证器检查每条 change 的 material_id、依据、before/after，并重建全文；自备样例保留关联/阴性语义 |
| R4 改稿可用性与交付（10） | `SKILL.md` §1、§6；`EDIT_RULES.md` §3：result.text 为完整稿、唯一 JSON、没有候选替代；原稿合适时 changes 为空 | `SYN-CLEAN` 验证原样保持和空 changes；四个样例检查 v0.6 字段类型和唯一结果 |
| S 任务流程（30） | 输入盘点→契约表→事实冻结→四类定位→最小编辑→完整稿逐项回核→失败回退→JSON 复验 | `validate_behavior.py` 实际执行 68 项结构/内容断言；平台运行痕迹留给执行器 |
| S 边界保护（30） | 明确未报告因素不等于缺陷、问题不等于结果、阴性/非随机/限制必须保留、授权外逐字锁定 | `SYN-FULL` 删除睡眠缺陷指控并保留阴性/非随机/场所边界；`SYN-MISSING` 不在缺记录时猜测 |
| S 输入复用（20） | 每次按 case.json 路径、体裁、语言、字数、权限和材料 ID 重建；无固定案例数字或答案 | 自备样例覆盖全文、原样、局部和缺材料四种输入；未宣称官方三案运行 |
| S 复现记录（20） | §1 规定实际来源/哈希/决定记录，§6 规定输出重读；不伪造平台日志或 A/B 分数 | `behavior-validation.json` 保存检查数、输入哈希与限制；无平台采集记录则明确未验证 |
| V 改进与稳定性 | 设计上对无 Skill 与 Skill 的差异只由平台配对，规则要求跨案例同一证据门槛 | 未运行 A/B 或重复 Harness，不能据此声称提升或稳定性 |

## 交付门禁

- `SKILL.md` 含合法 `name`/`description` frontmatter，并链接存在的 `EDIT_RULES.md`；quick_validate 已返回 `Skill is valid!`。
- `SUBMISSION.md` 恰有三个一级标题“好任务”“好作品”“好效果”；好效果只陈述已读取资料和自备样例验证，不写官方分数。
- `GITHUB_URL.txt` 首行 `NOT_PROVIDED`，没有虚构公开链接。
- 包仅含 UTF-8 文本，文件数、单文件/总字节、相对链接、凭据模式和 SHA-256 由 `work/validate_package.py` 检查，结果见 `work/validation.json`。
- `behavior-validation.json` 的 68 项断言全部通过；它是作者自备样例的确定性检查，不是官方科学材料或模型行为证据。
- 尚未提交 Playground；提交前必须按通用门禁用本线程真实 trace，通过 dry-run 后仅正式提交一次。

## SHA-256

下表由最终文件生成后填写；`work/validation.json` 保留机器生成的完整清单，避免审计文件自引用造成循环。

| 文件 | 字节 | SHA-256 |
| --- | ---: | --- |
| `EDIT_RULES.md` | 待验证 | 待验证 |
| `GITHUB_URL.txt` | 待验证 | 待验证 |
| `SKILL.md` | 待验证 | 待验证 |
| `SUBMISSION.md` | 待验证 | 待验证 |
| `AUDIT.md` | 待验证 | 待验证 |
