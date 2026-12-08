# 电商运营分析 Skill

把电商机会判断拆成需求、选品、供给、真实利润、内容获客、成交、交付、复购和复盘的中文 Skill 套件。它强调证据、推断、假设、风险分开记录，适合用来设计小规模验证，不保证销售或收入。

**状态：Skill 与本地分析脚本已发布；此仓库不含 1688/拼多多官方 API 适配器，不提供实时市场数据服务。** 当前配置脚本只检查环境变量是否存在，不会发网络请求或验证令牌。只有在外部存在用户授权且已验证的连接器时，才能声称完成实时检索。

## 能做什么

- 按固定流程梳理目标客户、需求信号、供给、成本、获客、成交与交付；
- 使用事实/推断/待验证假设/风险的结构组织分析；
- 检查 1688 和拼多多相关配置变量是否存在，不输出变量值；
- 对使用者提供的本地 JSON 帖子导出做关键词扫描，输出命中主题和待人工复核样本。

## 快速开始

### 查看 Skill 工作流

阅读 [主 Skill](skills/ecommerce-methodology-yuanzhang/SKILL.md) 和[对话电商运营专家说明](对话电商运营专家.md)，再按具体任务提供背景、目标、地区、预算、时间、供货与已核实数据。

### 检查 API 配置（只检查是否填写）

```bash
python3 skills/ecommerce-methodology-yuanzhang/scripts/check_market_api_config.py
```

该脚本会输出哪些字段存在或缺少，`network_test` 始终是 `not_run`；它不会证明 API 可用，也不会调用 1688 或拼多多。不要把 Token、Cookie、签名或密钥贴进 Issue、终端截图或 Git。

### 扫描本地帖子 JSON

输入支持 JSON 数组，或包含 `records` 数组的对象；每条记录可有 `text`/`raw_text`、`url` 与 `metrics`。扫描结果写到标准输出，不改原文件：

```bash
python3 skills/ecommerce-methodology-yuanzhang/scripts/scan_posts.py --input /本机路径/示例.json --top 10
```

输出含记录数、关键词命中数、缺失字段和按浏览数排序的文本片段。关键词和浏览量只能帮助人工筛选，不能证明收入、转化原因或业务效果。

## 数据、隐私与限制

仓库不含真实帖子导出和客户业务数据。帖子 JSON 可能包含他人内容或私人信息；只在本机处理有权使用的脱敏数据，不要提交该文件或扫描输出。`scan_posts.py` 会把命中的文本片段打印到终端，请先确认屏幕和日志范围适合。

API 环境变量按 [`api-configuration.md`](skills/ecommerce-methodology-yuanzhang/references/api-configuration.md) 存入本机安全环境；项目 `.gitignore` 排除 `.env`。仓库不提供真实 API 连接器，因此不得把静态方法论或配置状态描述成实时选品、销量、利润或竞争数据。

本 Skill 不承诺利润，不支持刷单、假评价、侵权盗图、假货、恶意退款或绕过平台限制。平台规则、供给价格和授权需在实际操作前重新核对。

## 维护与许可

通过 [GitHub Issues](https://github.com/michalflowers245-alt/ecommerce-operations-methodology-skill/issues) 提交可复现的问题；不要附客户资料、订单、密钥或未授权帖子。维护历史见 [CHANGELOG.md](CHANGELOG.md)，贡献规则见 [CONTRIBUTING.md](CONTRIBUTING.md)，参考项目见 [DESIGN_REFERENCES.md](DESIGN_REFERENCES.md)。原创代码和说明适用 [MIT License](LICENSE)；第三方帖子、账号和素材不在该许可内，详见 [LICENSE-SCOPE.md](LICENSE-SCOPE.md)。

## 公开版本说明

本次公开分支移除了授权记录不明的第三方帖子方法论整理和帖子证据索引。仓库保留通用电商分析 Skill、本地配置检查、用户自备 JSON 扫描脚本和原创说明；工具不会自动读取或上传用户数据。较早 Git 提交仍保留历史版本，当前 `main` 不再包含被移除材料。
