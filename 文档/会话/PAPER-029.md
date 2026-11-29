# 营销补贴第 17 批论文精读

2026-11-29 从[第 17 批待读清单](../../知识库/阅读/营销补贴待读论文.md#剩余论文分批建议)接续。范围是 P85 Engagement CLV、P86 Embedding CLV、P87 Freemium CLV、P88 Seq2Seq CLV、P90 订阅获客与留存价值。完成条件沿用固定原文、中文正文、精读含关键作者图、问题比较、双向检索及两库远端校验。主目录分叉并有共享文件改动，沿用上轮公开发布副本，其基线为远端 main 的 6b88a04。

## 原文

- P85 KDD 2016 正文 10 页，会议官网下载 PDF 与 Crossref 题录的题名、作者、DOI、页数吻合。快照 SHA-256 为 `7b817649560d9c655f0d663756a59ea7054a6b5b56e03a94c2da48c9f7cdf296`。已定位两阶段森林、六类购买群、季节性及事件触发和无事件衰减。待译文和图文精读。 [会议页面](https://www.kdd.org/kdd2016/subtopic/view/an-engagement-based-customer-lifetime-value-system-for-e-commerce)
- P86 已取 arXiv v3 的 10 页作者版与同版 LaTeX，脚本自动识别的模板不是论文主文件。手工确认主文件为 main.tex，正文由 body.tex 引入。 [采用原文](https://arxiv.org/abs/1703.02596v3)
- P87 HICSS 2018 正文 10 页。ScholarSpace 下载的 PDF 与机构 API 登记字节数 595155、MD5 `961c994c2c8d2cf01a23e30a8226c25c` 一致。快照 SHA-256 为 `d9a089adb8627fb72e6d1923316b2f494df70d73e8ec0310d44c98a0b8ef0b21`。馆藏标注 CC BY-NC-ND 4.0。待译文和图文精读。 [馆藏记录](https://hdl.handle.net/10125/50002)
- P88 已核对 Bauer 与 Jannach（2021）的 Crossref 题录和作者摘要，ACM PDF 与正文直链出现 403，OpenAlex 暂无其他全文地址。摘要确认将时序卷积加入编码器–解码器 RNN，并与 GBM 特征模型做 Stacking。 [DOI](https://doi.org/10.1145/3441444)
- P90 已核对 Badri 与 Tran（2022）的 ACM 题录和摘要，ACM 直链出现 403，作者所在机构研究站点暂未返回全文。摘要区分在订阅与未订阅状态的价值，并用 Markov 模型估计后者。 [DOI](https://doi.org/10.1145/3485447.3512058)

## Embedding CLV

8 页译本逐页渲染目视。远程 LuaLaTeX 出现旧 ACM 类与 amssymb 的 `Bbbk` 重定义，已用本机 LuaLaTeX、可用 UTF-8 locale、Songti SC 与原 BBL 编译。核对 11 图、2 表 26 个数值、式 (1)–(3)、25 条参考文献、原版权声明及中文字体内嵌和 ToUnicode。第 8 页保留最后一条英文参考文献。精读插入 6 张作者原图，补充跨期向量热启动，并标明式 (1)、式 (2) 和负样本限制三处解读边界。 [精读](../../来源/SRC-EMBEDDING-CLV/阅读笔记.md) · [知识页](../../知识库/问题/新客价值怎样预测零值和长尾金额.md#用购买前的浏览行为补充客户表示)

P86 两份 PDF 已从私有 Releases 认证下载。下载校验使用授权 API 分段重组，逐段校验范围，最后核对全文件大小、PDF 类型及完整 SHA-256，临时核验文件已清理。

P86 私有附件目录已同步 main，提交 `7d42b3c`，408 份正式 PDF 与 Releases 对账一致。

P86 公开主线提交 `7759399`，CI 46218885166 成功。私有 CI 46218734757 成功。

## Engagement CLV

采用 KDD 官网的 10 页 PDF。以 LuaLaTeX 重排 13 页中文 PDF，前 12 页为摘要、§1–7、脚注、参与度公式、6 图图题与 3 张表，末页保留 19 条英文参考文献。逐页目视检查，核对三表 78 个数据项、六幅原图、CJK 字体内嵌和 ToUnicode。精读用同一位一次购买者解释参与度、两阶段金额读出和触发重算，嵌入作者图 1、2、4。 [精读](../../来源/SRC-ENGAGEMENT-CLV/阅读笔记.md)

## ACM 原文续接

ACM 自由访问文章的 eReader 下载控件取得 P88 的出版版 37 页和 P90 的出版版 9 页。严格解析、核对题名/作者/DOI/页数并冻结原字节。P88 SHA-256 `7808b87609a533d44091b6cf1f8007f281511cf86a8fc2788b90831090a166e3`，P90 SHA-256 `1aab00d07702ce06ff2bbad6319d6d1fd7f01d92eda8af91b43b30c11bac9558`。三篇 P87、P88、P90 的完整中文译文、精读与两库同步待完成。

P85 原译件均以认证 API 实际下载，核对完整 SHA-256 并清理临时核验件。私有主线提交 `e38b6bf`，410 份正式 PDF 与 Releases 对账一致。
