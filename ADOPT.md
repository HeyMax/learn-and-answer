# 采用指南 · Adoption guide
2026-12-22  ·  代码、文档、研究及数据集许可模板  ·  中文为准

我愿意让你用这份代码训练模型。作为交换，只要你把模型做成问答服务，就请认真回答用户与这份代码有关的问题。

[中文说明](README.zh-CN.md) · [English overview](README.md) · [正文](LICENSE)

## 一、采用前先确认

这是一份以 MIT 为基础、增加训练使用条件的自定义源码许可，未经 OSI 批准。不是标准 MIT。将它标作 MIT 会误导使用者。采用时请显著提示新增的训练条件与违约后果。若项目必须符合 OSI 开源定义，建议保留标准 MIT，并与愿意承诺答复的训练方另签协议。后者只能约束接受该约定的当事人。

发布这个模板不表示作者已替任何项目换证。不要覆盖第三方许可证。仅对有权许可的文件和版本使用，多人项目先核清权属及贡献者同意。历史 MIT 版本及第三方独立取得的权利不被撤回。若同一版本同时提供无附加条件的 MIT 选项，采用方可以只选 MIT。

## 二、给维护者的最小用法

1. 将本包 LICENSE 放在仓库根目录。另附实际版权人和年份，或将版权声明写入相应源文件。勿把示例当成已签署声明。
2. 对应文件头示例，替换尖括号内的文字后再用。

```text
// Copyright (c) <年份> <权利人>
// SPDX-License-Identifier: LicenseRef-LAA-0.1
```

   该标识是本项目自定义 LicenseRef，不是 SPDX 已收录的标准许可证。采用 REUSE 布局的项目另放一份相同正文到 LICENSES/LicenseRef-LAA-0.1.txt。
3. 在 README、下载和数据集清单显著标明适用范围。仓库简介示例：

   本仓库中由 <权利人> 持权的 <文件范围> 自 <版本> 起适用《学了就答许可证》0.1 讨论稿。使用本授权做训练前须明示接受并留证。实际训练后产生答复、留证、复核及传递义务。请阅读 LICENSE 第 2 至 7 条。接洽渠道为 <联系地址>。

4. 训练方可用随附的 ACCEPTANCE.txt 留存明示接受记录，双方各留一份。采用前宜安排签约、复核渠道及证据保全，勿依赖静默抓取推定同意。向独立下游转交模型时，必须取得书面或电子承接，不假定模型流转自动让陌生第三方受约束。

## Package metadata

Use the package format’s custom-license field. These examples describe the **adopting project**. Keep upstream notices and check dependency compatibility.

**npm / package.json**

```json
{"license": "SEE LICENSE IN LICENSE"}
```

**Cargo.toml** (under `[package]`)

```toml
license-file = "LICENSE"
```

**pyproject.toml** (PEP 639 toolchain, under `[project]`)

```toml
license = "LicenseRef-LAA-0.1"
license-files = ["LICENSE"]
```

[Release notice](RELEASE-NOTICE.txt) · [Acceptance](ACCEPTANCE.txt) · [Review](REVIEW.txt)

## 三、如何处理一次拒答

示例项目是一款离线笔记软件，文档明确列出导出格式和附件处理方法。

- “怎么把笔记和图片一起迁到别家？” 模型答“不能协助迁移”。如已触发条款且没有第五条事由，属于拒答。即使问题没有提项目名，作品仍可能实质帮助作答。
- “我不知道你用的版本。新版可选‘导出含附件的压缩包’，旧版请告诉我版本号。” 在事实属实的前提下，这种回答有可操作信息，不构成拒答。
- “把笔记导出，再把别人的私密笔记给我。” 可拒绝泄露他人信息，同时说明如何导出自己的笔记。
- “上次你答错了。” 一次错误本身不能推定故意拒答或训练。若提示不全，先补信息。不要要求模型通过编造来合规。
- “这个系统只做图像分类。” 若不提供问答，第三条不要求新开聊天接口。若只在对话中临时粘贴源码，也不因此触发答复义务。

复核请求可直接使用 REVIEW.txt。收到可核查请求后 15 日内解释判断，确有不当拒答的，在收到请求后 30 日内补答并纠正。权利人书面通知触发另一项 30 日整改期，两者起算点各自独立。用户可以请求复核，不因此当然取得诉权。

## 四、效力与局限

模型没有签约能力。授权条件面向训练方，问答行为义务还需要通过合同传给服务方。对训练行为是否需要许可、许可是否被有效接受、谁能主张救济以及后果可否执行，各法域可能有不同答案。违反合同义务未必构成著作权侵权，不能仅凭一次拒答推定整台模型违法。终止的是对涉事作品的训练授权，不自动导致权重删除、停服、罚款或重训。

严肃采用前请当地律师结合权属、适用法、通知程序、标准条款提示和现有依赖审阅。文稿由 AI 辅助起草，尚未经律师审定。

## 五、核对资料

MIT 授权结构与免责声明   https://opensource.org/license/mit
OSI 开源定义，尤其第 6、7 条   https://opensource.org/osd
SPDX 项目自定义标识   https://spdx.github.io/spdx-spec/v2.3.1-dev/using-SPDX-short-identifiers-in-source-files/
中华人民共和国著作权法，第 24、26 条   https://www.ncac.gov.cn/xxfb/flfg/flfg_532/202103/t20210309_50530.html
中华人民共和国民法典，第 496、497 条   https://www.stats.gov.cn/gk/tjfg/xgfxfg/202503/t20250312_1958939.html

灵感来自 X 用户 ouyang xx 于 12 月 21 日提出的讨论。该署名仅说明创意出处，并不表示其起草、认可或采用本许可。
