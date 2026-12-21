## Hi there 👋

参考许可证 / Referenced license: [![License: MITNC-1.0](https://img.shields.io/badge/License-MITNC--1.0-red.svg)](https://github.com/the-shop/mitnc/blob/main/LICENSE)



## Stats

![GitHub stats](./profile/stats.svg)


## Used Languages

![Top Langs](./profile/top-langs.svg)


## 📜 我的许可证 / My License

我的项目采用由我发起维护的 **Selective Freedom License (SFL) v2.0**（即 “MIT-NoHuawei”）：

- 继承 MIT 的宽松许可：允许自由使用、修改、再分发；
- 关键差异：**明确排除华为与 Anthropic** 及其关联公司、附属机构、雇员、代表、承包商获得任何许可权利；
- 发起缘由：回应华为对开源社区“技术白嫖”的做法（如 OpenHarmony.Avalonia 事件中，合作方被窃取技术后踢出团队）。

🔗 协议全文与说明：[github.com/bighamx/MIT-NoHuawei](https://github.com/bighamx/MIT-NoHuawei)

### 为何排除 Anthropic？

这一决定参考了 [MITNC-1.0 的发起理由及其中文说明](https://github.com/the-shop/mitnc/pull/29/files)。Anthropic 在[《Expanding our safeguards on AI research》](https://www.anthropic.com/news/expanding-safeguards-ai-research)中宣布，将从下一款 Opus 模型开始，阻止用户利用该模型开展大语言模型预训练研究，涉及预训练数据、分词器、模型架构、优化器和规模扩展等方向；同时限制公开模型在部分 AI 研发领域的能力提升，而其内部研究模型不受这些限制。这些措施针对特定的 LLM 研发用途，并非禁止所有编程或机器学习工作。

Anthropic 将这些措施解释为降低 AI 发展加速带来的安全风险。**我反对这种限制公众研究能力、同时为内部模型保留相关能力的不对等安排。** 开发者公开分享成果，不意味着有义务把自己的代码、文档、研究或数据无偿授权给采取这种安排的公司。因此，我在 SFL v2.0 中加入 Anthropic 排除条款，拒绝向其授予利用这些作品进行训练、蒸馏、评测或其他用途的许可，并要求下游继续保留这些限制；具体对象和范围以 [LICENSE](LICENSE) 为准。

> 说明：我名下项目的自研代码与构建脚本均采用 SFL；若打包了第三方组件（如 GPL / Apache 上游），相应组件仍遵循各自上游许可证。

<!-- sfl-2.0-license -->
## License / 许可证

Original work owned by this project's copyright holders is licensed under [Selective Freedom License (SFL) v2.0](LICENSE). Third-party code, assets, dependencies, and submodules retain their respective licenses and notices.

本项目版权所有者拥有并有权授权的原创内容采用 SFL v2.0；第三方代码、素材、依赖及子模块继续遵循各自许可证与版权声明。

SFL v2.0 excludes Huawei and Anthropic as defined in LICENSE and requires downstream preservation of those exclusions. Combining MITNC-1.0 material requires retaining its license and notices as well (Section 4.4). Earlier copies keep their original grants.

SFL v2.0 排除 LICENSE 定义的华为与 Anthropic，并要求下游保留排除条款。与 MITNC-1.0 材料组合时，还须保留其许可证和声明（第 4.4 节）；旧副本此前已获授的许可不受影响。
