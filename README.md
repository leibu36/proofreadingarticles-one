[README-中英对照.md](https://github.com/user-attachments/files/36479429/README-.md)
# proofreadingarticles-one
proofreading articles
# REDINGME / 读我

本 Skill 依靠大模型对文字的理解，各个大模型理解能力有差异，建议同时用三到四个大模型进行审校，核实完全部问题后，再人工校对一遍。

This skill relies on the large language model's understanding of text. Models differ in comprehension, so we recommend running three to four models for review at the same time; after all issues are confirmed, do one final human proofreading pass.

使用方法：复制粘贴后发送到大模型聊天窗口，聊天窗口会弹出提示，等待上传稿件，直接上传稿件就行，中途窗口就不要再干别的事了。

**How to use:** copy and paste the content into the model's chat window; the window will prompt you to upload a manuscript. Just upload the manuscript directly, and do nothing else in the window while it runs.

解决常见错别字问题，还有姓名乱跳等常见错误。解决大模型到三千字就出现注意力分散的问题。抱歉，我的英语水平很差，所以我用豆包制造翻译了这个 skill，希望大家有能力继续优化这个 skill，让大模型对语义的理解更深入。另外我认为大模型最终会用全世界的象形文字，合成一种新文字，作为新时代的语言（我的胡言乱语）。

It catches common typos and recurring errors such as inconsistent names. It addresses the model's loss of focus after around 3,000 characters. Sorry, my English is poor, so I used Doubao to translate this skill. I hope those who can will keep optimizing it so models can grasp meaning more deeply. I also believe models may eventually combine the world's ideographic scripts into one new writing system as the language of a new era (my rambling).

## 重要：目前还没解决的边界 / Important: Unsolved Limits

如实说，以下几点 skill 现在兜不住，不要高估：

Honestly, the skill cannot cover the following points now; don't overestimate it:

- 只查前后一致，不查事实真伪：职务是否在任、数字是否准确，模型无法核验，除非给信源。

  Checks internal consistency only, not factual truth: whether a title is current or a figure is accurate cannot be verified without a source.

- 提法判断仍靠模型内置知识：还没有外挂 terms.md 对照表（机构全称、民族宗教规范称谓、会议政策提法），这是兜底信息来源差错最缺的一块料。

  Wording judgment still relies on built-in model knowledge; there is no external `terms.md` reference table (full organization names, standard ethnic/religious titles, standard phrasing of major meetings and policies). This is the biggest missing safeguard against factual-source errors.

- 置信度口径未细化：高／中／低各是什么判定条件，目前没有写成可执行标准，多模型比对时还不可比。

  Confidence levels are not defined in detail: what counts as High/Medium/Low is not yet an executable standard, so results are not comparable across models.

- 引语禁改区、待核清单、多模型结果归一化：这几项是前面梳理出的缺口，尚未写进规则。

  Protected quotation zone, verification list, and multi-model result normalization: these gaps were identified earlier but are not yet written into the rules.

- 图片、表格里的文字：读不到就等于没校，需要人工把关键信息贴成文字。

  Text in images and tables: unreadable text counts as unproofread; key information must be pasted in as text manually.

一句话概括：这套 skill 解决的是“读得粗、看不见前文、编得出幻觉、定位不准、标准乱、废话多”这六类模型老毛病；它解决不了“事实对不对、提法准不准”这类需要外部依据才能判断的问题。

In one sentence: this skill fixes six recurring model weaknesses — rough reading, missing earlier context, fabricated hallucinations, poor location, inconsistent standards, and filler. It cannot solve questions that need external evidence, such as whether a fact is true or whether the wording is correct.

## 次要：技能简介 / Secondary: Brief Introduction

1. 按篇幅自动分流：2500 字及以下走短路径，单份稿连读三遍；超过 2500 走长路径，切块后三遍分离。分流由脚本按实际字符数判定，不靠人工估算。

   **Auto-routing by length:** up to 2,500 characters take the short route, a single three-pass read; over 2,500 take the long route, chunked with three separated passes. The script decides by actual character count, not human guess.

2. 三遍分离，各遍只盯一个目标。

   **Three separated passes, one focus each:**
   - 第一遍字面：错别字、多漏字、词序、空格标点；
     Pass 1, wording: typos, missing/extra words, word order, spacing and punctuation;
   - 第二遍记性：人名、职务、机构写法前后是否一致；
     Pass 2, consistency: whether names, titles and organizations read the same throughout;
   - 第三遍对照：数字事实、时间线、常识术语、提法合规。
     Pass 3, facts and usage: numbers, timeline, common usage and terminology, standard phrasing.

   三遍边界是硬边界，某遍报出不属于它的维度，条目作废。

   The passes are hard-bounded: an entry raised by the wrong pass is void.

3. 条目字段固定，可直接进编辑流程：`[四字维度] 第N段“原文片段” -> 修改建议（因：原因）[必改/建议][严重程度：X/10][置信度]`，每条都带位置、原文、改法、依据、处置、分数、可信度。

   **Fixed entry fields ready for editorial workflow:** `[Dimension] Para N "original fragment" -> revision (reason: cause) [Must-fix/Suggestion] [Severity: X/10] (Confidence)`. Each entry carries location, original, revision, basis, disposition, score and confidence.

4. 双轴分级：处置轴——必改／建议；分数轴——8-10／5-7／1-4 三段。通用错误锁死为必改、9—10 分，不许降档。

   **Two-axis grading:** disposition axis — Must-fix / Suggestion; score axis — three bands 8–10 / 5–7 / 1–4. General errors are locked Must-fix, 9–10, and must not be downgraded.

5. 机器兜底，不靠模型自觉：切块、段号编号由脚本完成；条目回原稿比对，抓幻觉、改写、段号错位；统计数字必须自洽（必改＋建议＝错误），对不上重算。

   **Machine safeguards, not model goodwill:** chunking and paragraph numbering are done by script; entries are matched against the source to catch hallucinations, rewrites and numbering errors; statistics must reconcile (Must-fix + Suggestion = Errors), and anything mismatched is recalculated.

6. 补上分段最大盲区：抽取人物、机构、数字、专名四张清单做全篇横向比对，专门解决“块里看不见前文”的一致性问题。

   **Closing the biggest chunking blind spot:** four lists (People, Organizations, Numbers, Terms) are extracted and compared across the whole article, solving consistency issues where chunks cannot see earlier context.

7. 可移植：一份纯文本通用版能直接进其他模型；完整包带脚本，适合能跑 Python 的环境。

   **Portable:** a plain-text universal version works directly in other models; the full package includes scripts for Python environments.

> （注：部分内容由豆包 AI 生成）
