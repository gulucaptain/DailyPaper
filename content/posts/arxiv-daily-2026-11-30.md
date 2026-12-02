---
title: "AI每日精选 · 2026-11-30"
date: "2026-12-02T10:58:39+08:00"
draft: false
tags: ["ArXiv", "论文精选", "历史补遗", "多模态", "Agent"]
categories: ["ArXiv 每日精选"]
description: "2026-11-30历史补遗：五篇经过原文核验的AI研究，覆盖多个方向。"
showToc: true
tocopen: true
historical_supplement: true
coverage_date: "2026-11-30"
arxiv_daily_counts_status: "unrecoverable; historical supplement authorized"
arxiv_archive_month: "2026-11"
---

本期补选五篇，涉及驾驶世界模型、多模态压缩、部署反馈学习、视频光照编辑与3D/4D实体理解。共同趋势是将丰富监督用于训练，再以更紧凑的接口服务下游任务。建议对照重建与生成、离线与闭环、平均分与最坏情况，判断这些结果离实际可用还有多远。

> 历史补遗：本期于2026年12月02日补发。按论文首次提交记录和 Hugging Face 历史日榜核验；原始日公告及六分类日计数无法完整恢复，不将这些论文统称为当日新发表。

## 📄 论文精选

### EponaX: Recipes for Training and Deploying World-Action Models in the Real World

{{< paper-meta
  authors="Mingxiao Li、Zhijian Shu、Wei Yin、Jiawei Xu、Mingkai Jia、Alan Liang、Zhizhou Zhong、Shiyao Li、Dongyue Lu、Liang Yue、Zeyuan Xu、Kaicheng Zhang、Xiao-Xiao Long、Lingdong Kong、Qian Zhang"
  date="Wed, 25 Nov 2026 18:58:02 UTC"
  arxiv="2611.35081"
  arxivURL="https://arxiv.org/abs/2611.35081"
  fulltext="https://arxiv.org/html/2611.35081"
  fulltextLabel="论文全文"
  source="arXiv / Hugging Face Daily Papers"
  directions="驾驶世界模型"
  note="历史补遗；HF日榜：2026-11-30；原文核验：模型设计及NAVSIM/真车实验。"
>}}

**一句话总结：** 训练时联合预测未来场景，部署时只输出驾驶轨迹。

**研究问题：** 多视图驾驶既要理解当前几何，也要预计后果，直接部署完整视频生成成本过高。

**核心方法：** EponaX 用压缩的标定多视图token和结构化导航条件学习时间世界表征，结合未来外观、几何与语义监督，再通过TrajLoop改善规划。

**技术亮点：** 将丰富的世界预测作为训练约束，让在线决策保留轨迹输出的效率。

**实验结果：** NAVSIM的PDMS从91.9提升至92.5；真车评估覆盖四条路线约240km，并报告10Hz运行和每百公里约3—5次安全接管。

**应用场景/方向联系：** 适合端到端驾驶、世界—动作联合预训练与多视图表征。

**研究价值与局限：** 有限路线和距离不足以证明广泛自动驾驶安全；安全接管仍存在，离线规划指标也不能代替长时闭环测试。

### KVAE-3.0: Extending Tokenizers Capabilities with Latent Alignment

{{< paper-meta
  authors="Ivan Kirillov、Denis Parkhomenko、Andrey Shutkin、Kirill Chernyshev、David Chikovani、Kirill Malakhov、Azat Saginbaev、Alexander Ivanov、Ivan Mikheev、Egor Silvestrov、Valeria Kobenko、Ilya Vasiliev、Ilya Trushkin、Vladimir Chernyy、Konstantin Zakharov"
  date="Thu, 26 Nov 2026 18:43:07 UTC"
  arxiv="2611.36545"
  arxivURL="https://arxiv.org/abs/2611.36545"
  fulltext="https://arxiv.org/html/2611.36545"
  fulltextLabel="论文全文"
  source="arXiv / Hugging Face Daily Papers"
  directions="多模态Tokenizer"
  note="历史补遗；HF日榜：2026-11-30；原文核验：图像方法节、表1及音视频实验。"
>}}

**一句话总结：** 围绕生成友好性重新设计图像、视频和音频压缩表征。

**研究问题：** 重建分数高的tokenizer不一定让下游生成更容易，压缩率和推理成本也需兼顾。

**核心方法：** KVAE3.0提供多模态编码器；图像版本以轻量对齐探针连接冻结语义特征，训练后丢弃探针，避免依赖完整扩散训练目标。

**技术亮点：** 区分重建质量与生成适配性，并针对音视频的时间与空间压缩设计模型。

**实验结果：** COCO val2017中，图像版PSNR32.18、SSIM0.9070，高于FLUX.2-dev的31.37/0.8924；但LPIPS0.0258差于其0.0167，不是全面领先。

**应用场景/方向联系：** 适合潜空间生成、语义对齐与多模态压缩研究。

**研究价值与局限：** 不同指标偏好不同，重建优势不能直接推断下游生成优势；音频、图像和视频结果也不能互相替代。

### Agent Learning from Single-Feedback Deployment Experience

{{< paper-meta
  authors="Rong-Xi Tan、Yizhuo Li、Wenjie Wang、Xiaoye Qu、Qiwei Chen、Tong Zhu、Yun Luo、Zhi Wang、Chao Qian、Yu Cheng、Yang Yang、Yafu Li"
  date="Thu, 26 Nov 2026 08:39:46 UTC"
  arxiv="2611.35765"
  arxivURL="https://arxiv.org/abs/2611.35765"
  fulltext="https://arxiv.org/html/2611.35765"
  fulltextLabel="论文全文"
  source="arXiv / Hugging Face Daily Papers"
  directions="Agent部署学习"
  note="历史补遗；HF日榜：2026-11-30；原文核验：第3节、第5节、表2。"
>}}

**一句话总结：** 用一次真实反馈锚定额外探索，让 Agent 从部署任务中持续学习。

**研究问题：** 真实用户通常只给一次反馈，标准强化学习却依赖多个可比较的奖励样本。

**核心方法：** SRE 在隔离的环境快照中探索候选轨迹，用真实反馈约束自奖励，再将这些额外经验用于策略更新。

**技术亮点：** 把真实交互与训练期探索分开，并检查奖励锚点及匹配计算预算的对照。

**实验结果：** Gemma4-E4B-IT在DEAL-RS留出任务平均分从21.30升至41.22；DEAL-WS从40.24至46.81。部署在线增益另为10.66和4.54，不能混用。

**应用场景/方向联系：** 适合工具 Agent、部署反馈学习和低人工成本后训练。

**研究价值与局限：** 没有额外用户反馈不等于没有额外计算；收益取决于快照可重放性和自奖励误差，错误评价仍可能被强化。

### FiatLux: Video Relighting with Lightgrams and Reciprocal Illumination Learning

{{< paper-meta
  authors="Zhiyang Guo、Yanni Zhang、Hanlei Guo、Haolin Lu、Alan Zhao、Ran Zhang"
  date="Thu, 26 Nov 2026 08:17:33 UTC"
  arxiv="2611.35735"
  arxivURL="https://arxiv.org/abs/2611.35735"
  fulltext="https://arxiv.org/html/2611.35735"
  fulltextLabel="论文全文"
  source="arXiv / Hugging Face Daily Papers"
  directions="可控视频编辑"
  note="历史补遗；HF日榜：2026-11-30；原文核验：第3节、表1—2。"
>}}

**一句话总结：** 用可交互的光照代理表示，控制视频换光、加光与去光。

**研究问题：** 文本难以准确表达灯光位置与作用范围，完整物理渲染又需要精确场景资产。

**核心方法：** FiatLux 构造lightgram，以屏幕空间几何和近似材质产生光照代理，再条件化视频生成；训练结合合成与真实数据及互逆光照任务。

**技术亮点：** 用户能先查看近似光照效果，模型再恢复外观细节，将交互控制与最终生成分离。

**实验结果：** 合成测试集换光任务PSNR为19.2039、SSIM为0.6545、LPIPS为0.2245；表1另列加光结果，并说明部分对照获得的额外输入。

**应用场景/方向联系：** 适合视频可控生成、逆图形学和交互编辑。

**研究价值与局限：** 代理依赖近似几何与材质，复杂遮挡和间接光仍有难度；快速预览不意味着最终视频生成也实时。

### Entity3R: An End-to-End Entity-Aware Geometric Foundation Model

{{< paper-meta
  authors="Jinfeng Liu、Runsong Zhu、Wei Yin、Xiaoyang Guo、Yanqi Bao、Weiqiang Ren、Qian Zhang、Zhengqing Chen、Dan Xu"
  date="Thu, 26 Nov 2026 11:01:15 UTC"
  arxiv="2611.35909"
  arxivURL="https://arxiv.org/abs/2611.35909"
  fulltext="https://arxiv.org/html/2611.35909"
  fulltextLabel="论文全文"
  source="arXiv / Hugging Face Daily Papers"
  directions="3D/4D与实体理解"
  note="历史补遗；HF日榜：2026-11-30；原文核验：第3节、表1。"
>}}

**一句话总结：** 联合恢复场景几何和跨视角实体身份，减少后处理聚类。

**研究问题：** 几何重建不自动给出“哪些点属于同一物体”，细小物体边界也容易随视角漂移。

**核心方法：** Entity3R使用高低分辨率双分支，把精细边界与全局几何结合，以对象查询直接预测实体，并支持分块解码。

**技术亮点：** 统一3D/4D几何与类别无关实体表示，利用自动标注的EntityWorld扩展训练。

**实验结果：** 表1中DAVIS的J&F为78.9，移除高分辨率分支为66.5；单H20处理100帧的报告时间分别为19秒和9秒，体现质量与成本取舍。

**应用场景/方向联系：** 适合开放世界实体分割、机器人场景记忆和动态重建。

**研究价值与局限：** 自动标注包含误差，游戏及已有数据混合不能覆盖所有现实场景；长视频的查询预算与分块一致性仍需关注。

## 📊 今日研究趋势

训练与部署的分工更明确：驾驶模型的未来预测、tokenizer的对齐探针和Agent的隔离探索都不必原样留在部署主路径。

更丰富的指标有助于避免单一排名：重建指标可能相互矛盾，真车接管率和可控编辑误差也不能被平均分掩盖。

## 🏆 最值得关注的 3 篇

1. **[EponaX: Recipes for Training and Deploying World-Action Models in the Real World](https://arxiv.org/abs/2611.35081)**：训练时联合预测未来场景，部署时只输出驾驶轨迹。
2. **[Agent Learning from Single-Feedback Deployment Experience](https://arxiv.org/abs/2611.35765)**：用一次真实反馈锚定额外探索，让 Agent 从部署任务中持续学习。
3. **[KVAE-3.0: Extending Tokenizers Capabilities with Latent Alignment](https://arxiv.org/abs/2611.36545)**：围绕生成友好性重新设计图像、视频和音频压缩表征。

---

来源：arXiv论文原文与Hugging Face历史日榜。已核验首次提交记录、方法及主要实验；文中限制结合作者说明与本期解读。生成时间：2026-12-02 11:08（Asia/Singapore）。
