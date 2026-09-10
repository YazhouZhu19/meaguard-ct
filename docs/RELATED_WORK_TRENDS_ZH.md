# 2024–2026 图像增强技术趋势与 MeaGuard-CT 路线优化建议

> 检索窗口：2024-09-10 至 2026-09-10。为建立连续技术谱系，另保留少量 2024 年较早但直接影响后续工作的论文。
> 证据范围：CVPR、ICCV、ECCV、NeurIPS、ICML、MICCAI、WACV 等会议的官方论文页或论文集。
> 本文的“趋势”是基于代表性论文的技术归纳，不是完整文献计量结论。

## 1. 执行摘要

过去两年，image enhancement / restoration 的主线已从“使用更大的生成模型获得更锐利结果”转向以下组合：

1. **从纯噪声出发的多步生成，转向输入锚定的单步或少步恢复**；
2. **从隐式猜测退化，转向显式退化建模、设备条件和在线校准**；
3. **从文本 prompt，转向局部视觉提示、reference、扫描元数据和物理条件**；
4. **从全图重建，转向 residual、区域选择和未退化区域保护**；
5. **从 PSNR/SSIM 和视觉锐度，转向下游任务、测量、拓扑、幻觉和 risk–coverage**；
6. **从固定 blind spot，转向与真实噪声相关结构匹配的 mask、重采样、白化和跨尺度学习**；
7. **从“任何样本都必须增强”，转向可以早停、拒绝和回退的选择性恢复**。

对当前 MeaGuard-CT 的总体判断是：

> **总体方向正确，而且 candidate-and-verify、原生尺寸锁定、受保护小形变和 identity 分支，比单纯更换最新扩散模型更符合 2025–2026 年可信恢复的趋势。**

真正的短板不在于“生成模型还不够大”，而在于：

- blind guide 尚未针对 CT 重建域的空间相关、非平稳噪声建模；
- 外部生成器和 8-bit 外观载体难以形成可复现、可定量的主论文系统；
- width、gap、confidence 尚未真正参与最终形变；
- 当前保序行映射不等于二维拓扑保持或微分同胚；
- 最终候选缺少局部 raw veto、独立 evaluator 和严格优于 identity 的准入要求；
- “identity fallback”当前只表示不再 warp 生成候选，并不等于回退到可信 raw；
- 现有开发图数量不足，且缺少独立物理计量真值与幻觉测试集。

最推荐的顶会主线不是“我们提出了更强的 CT 去噪器”，而是：

> **Only Enhance What Can Be Verified：生成先验只提出增强候选；相关噪声感知的测量证据、可逆几何约束和独立风险验证共同决定哪些修改可以交付。**

---

## 2. 代表性论文与技术信号

### 2.1 输入锚定、少步生成与确定性恢复

| 论文 | 会议 | 技术信号 | 对本项目的意义 |
|---|---|---|---|
| [OSEDiff](https://proceedings.neurips.cc/paper_files/paper/2024/hash/a8223b0ad64007423ffb308b0dd92298-Abstract-Conference.html) | NeurIPS 2024 | 从低质量输入而非随机噪声启动，一步完成 Real-ISR，减少随机不确定性 | CT 应从 raw/guide/可信预恢复结果启动，不应从纯噪声重建整幅结构 |
| [IR-CM](https://proceedings.neurips.cc/paper_files/paper/2024/hash/8a18e17fd522d0b7080a00ebfda118f8-Abstract-Conference.html) | NeurIPS 2024 | 通过 consistency training/distillation 实现 1–2 步恢复 | 可以先训练 4–8 步可信教师，再蒸馏部署模型，不宜一开始强求一步 |
| [Resfusion](https://proceedings.neurips.cc/paper_files/paper/2024/hash/ebc62a3af9342eb4ebc728e5c5bc4cca-Abstract-Conference.html) | NeurIPS 2024 | 把 degraded-to-clean residual 纳入扩散过程，避免从白噪声开始 | 生成模块应预测受限残差，而不是重绘所有像素 |
| [Reversing Flow for Image Restoration](https://openaccess.thecvf.com/content/CVPR2025/html/Qin_Reversing_Flow_for_Image_Restoration_CVPR_2025_paper.html) | CVPR 2025 | 用连续归一化流确定性地反演退化，少于 4 步 | flow matching 适合作为低随机、短路径生成模块 |
| [Zero-Shot Restoration with Consistency Models](https://openaccess.thecvf.com/content/CVPR2025/html/Garber_Zero-Shot_Image_Restoration_Using_Few-Step_Guidance_of_Consistency_Models_and_CVPR_2025_paper.html) | CVPR 2025 | 改善初始化、反投影 guidance 与噪声注入，约 4 次 NFE | 少步与数据一致性可以兼容，速度不必以牺牲保真为代价 |
| [Residual Diffusion Bridge Model](https://openaccess.thecvf.com/content/CVPR2026/papers/Wang_Residual_Diffusion_Bridge_Model_for_Image_Restoration_CVPR_2026_paper.pdf) | CVPR 2026 | 用 residual 调制噪声注入，只恢复退化区域并保护完整区域 | 与当前 writable mask/central lock 高度一致，可升级为生成阶段的区域 residual routing |
| [One-Step Diffusion Transformer for Controllable Real-ISR](https://openaccess.thecvf.com/content/CVPR2026/html/Fang_One-Step_Diffusion_Transformer_for_Controllable_Real-World_Image_Super-Resolution_CVPR_2026_paper.html) | CVPR 2026 | 在一步模型中显式控制 fidelity–realism 权衡 | CT 中该控制量应由测量风险驱动，而不是由用户自由调节真实感 |

结论：**少步并不只是加速手段，它同时减少了随机生成对结构的漂移。** 对工业 CT，推荐 4–8 步的确定性 residual flow/bridge 作为第一版论文模型，稳定后再蒸馏到 1–2 步。

### 2.2 退化建模、视觉指令与多源条件

| 论文 | 会议 | 技术信号 | 对本项目的意义 |
|---|---|---|---|
| [Taming Generative Diffusion Prior for Universal Blind IR](https://proceedings.neurips.cc/paper_files/paper/2024/hash/25869dbf7682272357bc2cbbf860e1c8-Abstract-Conference.html) | NeurIPS 2024 | 在扩散过程中联合优化未知退化核 | 扫描核、噪声相关长度、模糊和伪影强度应成为可估计变量 |
| [DreamClear](https://proceedings.neurips.cc/paper_files/paper/2024/hash/6452474601429509f3035dc81c233226-Abstract.html) | NeurIPS 2024 | DiT、百万级数据构建和退化专家组合 | 顶会竞争 increasingly data-centric；工业 CT 更适合物理专家，而不是盲目增大 DiT |
| [Dual Prompting Image Restoration](https://openaccess.thecvf.com/content/CVPR2025/html/Kong_Dual_Prompting_Image_Restoration_with_Diffusion_Transformers_CVPR_2025_paper.html) | CVPR 2025 | 全局与局部视觉提示联合文本提示控制 DiT | CT prompt 应是结构图、噪声图、设备/剂量信息，而不是自然语言描述 |
| [Visual-Instructed Degradation Diffusion](https://openaccess.thecvf.com/content/CVPR2025/html/Luo_Visual-Instructed_Degradation_Diffusion_for_All-in-One_Image_Restoration_CVPR_2025_paper.html) | CVPR 2025 | 从标准视觉元素构造与语义无关的退化指令，在退化空间扩散 | 可以建立工业 CT 退化字典：Poisson、ring、stripe、scatter、beam hardening、motion 等 |
| [Feature Difference Instruction for Generic IR](https://openaccess.thecvf.com/content/CVPR2025/html/Wang_Adapting_Text-to-Image_Generation_with_Feature_Difference_Instruction_for_Generic_Image_CVPR_2025_paper.html) | CVPR 2025 | 用视觉语言模型提取退化/内容差异，并通过轻量 adapter 控制生成模型 | 表明“条件表示”比直接换 backbone 更重要；CT 应使用领域特征而非自然图像语义特征 |
| [FoundIR](https://openaccess.thecvf.com/content/ICCV2025/papers/Li_FoundIR_Unleashing_Million-scale_Training_Data_to_Advance_Foundation_Models_for_ICCV_2025_paper.pdf) | ICCV 2025 | 百万级真实成对数据、generalist + degradation specialists | 论文必须把数据采集、跨设备和真实退化覆盖写成贡献的一部分 |

结论：**退化条件正从一个任务标签升级为连续、空间化、多源的输入。** 对本项目，最合适的条件是局部噪声协方差/NPS、材料厚度、扫描设备、重建核、层纹结构图和风险图。

### 2.3 真实噪声与自监督 blind denoising

| 论文 | 会议 | 技术信号 | 对当前 guide 的挑战 |
|---|---|---|---|
| [Pseudo-Siamese Blind-spot Transformers](https://proceedings.neurips.cc/paper_files/paper/2024/hash/19305d2dbcc81c44d4a0120e7569856e-Abstract-Conference.html) | NeurIPS 2024 | 用长距离 directional attention 避免局部相关噪声泄漏 | 普通局部 U-Net 的 blind region 可能仍能从邻域预测重建噪声 |
| [Asymmetric Mask Scheme](https://www.ecva.net/papers/eccv_2024/papers_ECCV/html/3627_ECCV_2024_paper.php) | ECCV 2024 | 单 mask 训练、多 mask 推理，提高信息利用率 | 固定单一 4×4 mask 已不足以形成方法新意 |
| [TTT-MIM](https://www.ecva.net/papers/eccv_2024/papers_ECCV/html/1921_ECCV_2024_paper.php) | ECCV 2024 | test-time masked modeling 适应噪声分布漂移 | 当前逐图拟合方向合理，但需报告停止准则、时间和跨设备稳定性 |
| [SwinIA](https://openaccess.thecvf.com/content/WACV2025/html/Papkov_SwinIA_Self-Supervised_Blind-Spot_Image_Denoising_without_Convolutions_WACV_2025_paper.html) | WACV 2025 | 架构级 self-unaware attention，无需输入 masking | blind spot 已从遮挡技巧走向严格 J-invariant 架构 |
| [Zero-Shot Blind-spot Denoising via Implicit Neural Sampling](https://openaccess.thecvf.com/content/CVPR2025/html/Quan_Zero-Shot_Blind-spot_Image_Denoising_via_Implicit_Neural_Sampling_CVPR_2025_paper.html) | CVPR 2025 | 分析信号相关、噪声相关与可见集合风险；INR 重采样降低噪声相关 | 当前 4×4 周期 mask 必须用 CT residual autocorrelation 证明合理性 |
| [Generalized Recorrupted-to-Recorrupted](https://openaccess.thecvf.com/content/CVPR2025/html/Monroy_Generalized_Recorrupted-to-Recorrupted_Self-Supervised_Learning_Beyond_Gaussian_Noise_CVPR_2025_paper.html) | CVPR 2025 | 把无偏风险推广到 Poisson、Gamma、Binomial 等分布 | 若主张 Poisson，应使用与测量域兼容的统计目标，而非仅两个全局参数 |
| [Blind2Sound](https://openaccess.thecvf.com/content/ICCV2025/html/Liu_Blind2Sound_Self-Supervised_Image_Denoising_without_Residual_Noise_ICCV_2025_paper.html) | ICCV 2025 | adaptive re-visible、动态 Poisson-Gaussian 感知和 Cramer Gaussian regularization | 当前实现受其思想启发但不等价，必须正面对比，不能称为复现 |
| [Noise2VST](https://www.openaccess.thecvf.com/content/ICCV2025/papers/Herbreteau_Self-Calibrated_Variance-Stabilizing_Transformations_for_Real-World_Image_Denoising_ICCV_2025_paper.pdf) | ICCV 2025 | 从单张噪声图学习方差稳定变换，再调用冻结 Gaussian denoiser | 可考虑先做局部 VST/whitening，再进行自监督 guide 拟合 |
| [TM-BSN](https://openaccess.thecvf.com/content/CVPR2026/papers/Park_TM-BSN_Triangular-Masked_Blind-Spot_Network_for_Real-World_Self-Supervised_Image_Denoising_CVPR_2026_paper.pdf) | CVPR 2026 | blind-region 形状匹配真实 sRGB 噪声的相关几何，并蒸馏到轻量 U-Net | 关键思想是“噪声相关几何决定盲区几何”，不能直接照搬其菱形 mask 到 CT |
| [Next-Scale Prediction](https://openaccess.thecvf.com/content/CVPR2026/html/Shan_Next-Scale_Prediction_A_Self-Supervised_Approach_for_Real-World_Image_Denoising_CVPR_2026_paper.html) | CVPR 2026 | 跨尺度训练对解耦噪声去相关和高频细节保持 | 对薄层纹尤其重要：不能通过强 downsampling 换取去相关 |

结论：2026 年 blind denoising 的核心问题已经变为：

> **如何根据真实噪声协方差设计 blind region，同时不破坏可测的高频细结构。**

当前全局 Poisson-Gaussian 模型最多应称为 global signal-dependent variance approximation。Poisson 物理关系更自然地成立于探测计数或 pre-log projection domain；经过 log、滤波与反投影后，图像域噪声通常具有方向性、空间相关和非平稳性。

### 2.4 从感知恢复到任务与测量驱动

| 论文 | 会议 | 技术信号 | 对本项目的意义 |
|---|---|---|---|
| [UniRestore](https://unirestore.github.io/) | CVPR 2025 Highlight | 同时优化人类感知质量和分类/分割等机器任务效用 | 本项目应把层纹检测、缺陷检测和尺寸测量作为主任务，而不是附加指标 |
| [Exploiting Diffusion Prior for Task-driven IR](https://openaccess.thecvf.com/content/ICCV2025/papers/Kim_Exploiting_Diffusion_Prior_for_Task-driven_Image_Restoration_ICCV_2025_paper.pdf) | ICCV 2025 | 从 pixel-restored 图开始少步扩散，防止多余生成细节冲淡任务线索 | 支持“可信预恢复 + 温和生成”，并要求证明检测/测量收益 |
| [Anatomy-Aware LDCT Denoising](https://papers.miccai.org/miccai-2025/0066-Paper2266.html) | MICCAI 2025 | 以预训练视觉语义和对比学习保持组织结构，并验证下游多器官分割 | 工业 CT 的对应物是材料/层纹/缺陷感知损失与下游计量验证 |
| [All-in-One Medical IR with Latent Diffusion Codebook Prior](https://papers.miccai.org/miccai-2025/0058-Paper1126.html) | MICCAI 2025 | task-adaptive codebook 与 latent diffusion 处理 MRI/CT/PET 的不同缺失信息 | 提示异质任务需要 routing；但薄层结构不宜未经验证地使用强 VAE 压缩 |

结论：顶会论文必须证明“增强后测得更准或检得更稳”，而不能只证明“看起来更清楚”。

### 2.5 幻觉、数据一致性、拓扑与选择性拒绝

| 论文 | 会议 | 技术信号 | 对本项目的意义 |
|---|---|---|---|
| [Looks Too Good To Be True](https://proceedings.neurips.cc/paper_files/paper/2024/hash/2847d43f17410c5beb25b2736c3ae778-Abstract-Conference.html) | NeurIPS 2024 | 从理论上刻画感知质量与恢复不确定性的张力 | “更像干净图分布”并不自动意味着“更接近这个工件的真值” |
| [Hallucination Index](https://papers.miccai.org/miccai-2024/370-Paper3513.html) | MICCAI 2024 | 用分布距离评价生成式重建幻觉，并发现较温和的去噪强度可减小幻觉 | 应使用多候选/多扰动重建方差并允许早停 |
| [SITCOM](https://proceedings.mlr.press/v267/alkhouri25b.html) | ICML 2025 | 同时保持模型、观测和扩散轨迹的一致性 | 审计应从终图打分升级为阶段级一致性验证 |
| [DynamicDPS](https://papers.miccai.org/miccai-2025/0899-Paper4526.html) | MICCAI 2025 | 条件模型先生成，再以无条件先验和数据一致性修正；逐样本决定起始时间和步长 | 与 candidate-and-verify 接近；其审稿意见也说明简化 forward model、启发式 loss 和窄 OOD 会削弱可信度 |
| [HalluGen](https://openaccess.thecvf.com/content/CVPR2026/papers/Kim_HalluGen_Synthesizing_Realistic_and_Controllable_Hallucinations_for_Evaluating_Image_Restoration_CVPR_2026_paper.pdf) | CVPR 2026 | 构造可控类型/位置/严重度的 restoration hallucination，并证明常见图像指标会奖励锐利但错误的结构 | 应建立层纹新增/删除/融合/断裂、夹层变化和缺陷擦除的工业 CT 幻觉集 |
| [Learning Diffeomorphism for Medical Registration](https://openaccess.thecvf.com/content/CVPR2026/html/Matinkia_Learning_Diffeomorphism_for_Medical_Image_Registration_with_Time-Embedded_Architectures_Using_CVPR_2026_paper.html) | CVPR 2026 | 连续时间流与 semigroup regularization 促进可逆、近严格微分同胚配准 | geometry warp 应采用 identity-centered flow，并验证正 Jacobian 和逆一致性 |

结论：**PSNR、SSIM 和 LPIPS 仍然需要报告，但已不能承担安全证明。** 最新趋势是把测量一致性、结构真实性、轨迹稳定性、不确定性和拒绝行为一起评价。

---

## 3. 当前技术路线复盘

当前主要流程可以概括为：

```text
raw CT X
  -> per-image self-supervised blind guide B
external generated proposal A_tilde
  -> native-size lock -> appearance carrier A
B/raw -> layer measurement and ordered matching
A + geometric evidence -> bounded local coordinate warp
candidate audit -> corrected result or exact no-warp generation
```

### 3.1 与前沿趋势一致的部分

1. **生成与证据职责分离**
   把生成图限制为 appearance carrier，把 raw/guide 用于结构证据，优于直接把生成结果视为真值。

2. **输入锚定而非自由生成**
   最终结果由原生尺寸生成候选的小幅坐标运输得到，没有从纯噪声自由生成整幅最终图。

3. **区域保护与 residual 思维**
   writable mask、中央高亮区锁定、背景恢复和小位移限制符合“只修改必要区域”的趋势。

4. **candidate-and-verify**
   搜索多个形变强度并审计，与 iterative restore-assess-stop 的新方向一致。

5. **exact no-op 分支**
   不经过插值的 identity 候选是很好的软件安全属性，应成为论文核心，而不是实现细节。

6. **任务结构指标已经萌芽**
   中心、端点、FWHM、长度与 gap 工具为 measurement-aware restoration 提供了基础。

### 3.2 与前沿趋势相比的关键缺口

| 当前情况 | 问题 | 论文风险 |
|---|---|---|
| 固定 4×4 blind mask | 没有证明能隔离 CT 重建相关噪声 | blind guide 可能学习并保留噪声 |
| 两个全局 Poisson-Gaussian 参数 | 无法表示位置、方向、材料厚度和重建核相关噪声 | “物理噪声感知”主张站不住 |
| 生成低频参与 guide prior | guide 与 proposal 弱耦合 | verifier/guide 可能不再独立 |
| 外部生成器不在仓库 | 无法复现候选生成过程 | 不能把整体称为完整生成模型 |
| 生成候选先转 8-bit | 丢失原始强度精度 | 不能声称 HU/真实 16-bit 保持 |
| 最终 warp 主要用中心轨迹 | width/gap 未成为控制点 | 不能声称完整长宽/夹层约束 |
| confidence 只记录，不控制位移 | 低可信层纹仍可能参与 warp | 不确定性没有转化为动作 |
| 保序映射 + soft blend | 不证明二维正 Jacobian或量化后拓扑 | “topology-preserving”表述过强 |
| 全局 SSIM 与 ridge 指标主导准入 | 大量锁定背景会稀释局部错误 | 细层纹或小缺陷错误可能被放过 |
| width/endpoint 多为事后审计 | 候选已经选出才报告 | 审计不能真正保护结果 |
| 只要非零候选通过就优先于 identity | 不要求严格收益 | 可能执行没有必要的 warp |
| identity 是相对生成图的 no-warp | 生成图本身可能已有幻觉 | 不应称为“回退到原始可信图” |
| 固定 ROI / 单一布局 | 难以处理旋转、位移和不同构型 | 容易被视为针对单图规则工程 |
| 像素单位测量 | 无 voxel spacing/标定 | 无法形成可追溯物理尺寸结论 |

### 3.3 对当前路线的核心判断

不建议推翻现有路线，也不建议简单替换为当前最大的 DiT。应保留：

- 原生尺寸锁定；
- appearance / geometry / evidence 信息隔离；
- 生成后可审计的小形变；
- protected regions；
- exact no-op；
- 全流程 manifest。

需要升级的是每个“证据”与“准入”环节，而不是视觉风格。

---

## 4. 推荐的论文目标架构

建议将完整系统改写为：

```text
Acquisition / reconstructed CT
        |
        +--> Correlation-aware blind measurement guide
        |        |- local covariance / NPS
        |        |- adaptive blind-region bank
        |        `- measurement uncertainty
        |
        +--> Raw evidence re-measurement
        |
        `--> Native-resolution residual generator
                 |- deterministic 4–8 step flow/bridge
                 |- structure/risk condition maps
                 `- float/high-bit-depth output
                          |
                          v
           Evidence-Constrained Appearance Transport
                 |- boundary/width/gap/endpoint anchors
                 |- confidence-weighted displacement
                 |- protected regions
                 `- positive-Jacobian diffeomorphic flow
                          |
                          v
             Independent cascaded verifier
                 1. provenance/canvas/bit depth
                 2. measurement or re-degradation consistency
                 3. intensity/material consistency
                 4. local geometry and topology
                 5. uncertainty/stability
                 6. downstream measurement benefit
                          |
             +------------+-------------+
             |                          |
         ACCEPT                      ABSTAIN
      enhanced result         raw/guide for measurement
```

### 4.1 相关噪声感知 guide

从空白区、均匀材料区、重复扫描残差或仿真 residual 估计局部二维自相关和 NPS：

\[
K_p(\Delta x,\Delta y)=
\operatorname{Cov}[n(p),n(p+(\Delta x,\Delta y))].
\]

由相关长度和主方向选择 blind region：

\[
M_p=\mathcal M(K_p,\tau_{\rm corr}).
\]

推荐使用多尺度、多方向 mask bank，而不是唯一 4×4 phase。可加入局部 whitening：

\[
\widetilde X=W_pX,\qquad W_pK_pW_p^\top\approx I.
\]

re-visible loss 按局部方差/协方差逆加权，同时通过多 mask、多尺度和轻微输入扰动获得测量方差。

注意：TM-BSN 的菱形 blind spot 来自 sRGB demosaicing，不应直接照搬。论文创新应是 **CT reconstruction-correlation-shaped blind region**。

### 4.2 不确定性感知测量图

每个层纹节点：

\[
z_k=\{c_k(y),\ell_k(y),r_k(y),w_k(y),t_k,b_k,L_k,\Sigma_k,q_k\}.
\]

相邻层纹边：

\[
e_k=\{g_k(y),p_k(y),\text{adjacency},\Sigma_{e_k},q_{e_k}\}.
\]

其中 width、gap、endpoint 必须进入：

- generator condition；
- correspondence cost；
- warp control points；
- candidate hard admission；
- final report。

raw 在 guide 坐标附近独立复测；guide 提供目标，raw 只校准置信度与 veto，避免二者简单平均后同时偏离真实边界。

### 4.3 原生分辨率 residual generator

推荐采用像素空间或弱压缩多尺度 residual flow/diffusion：

\[
A=G_\psi(X,B,\mathcal G,R,d),
\]

其中 \(\mathcal G\) 是测量图栅格化条件，\(R\) 是风险图，\(d\) 是退化/设备描述符。

设计原则：

- 从 raw 或保真预恢复图出发，不从纯噪声出发；
- 只预测受限 residual；
- 4–8 步确定性 flow/bridge 为第一目标；
- 未退化区域 residual 强制为零；
- 直接输出 float32 或真正的高位深结果；
- 在 \(2200\times1600\) 原生网格上使用 overlap-consistent tile，不允许生成后改变长宽比；
- 若层纹只有数个像素宽，应避免未经验证的 8× VAE latent 压缩；
- 如果存在相邻切片，优先使用 2.5D condition，输出仍为中心切片。

建议损失不是单纯 perceptual loss，而是：

\[
\mathcal L_G=
\lambda_{\rm rec}\mathcal L_{\rm robust-rec}
+\lambda_{\rm freq}\mathcal L_{\rm NPS/MTF}
+\lambda_{\rm str}\mathcal L_{\rm measurement-graph}
+\lambda_{\rm top}\mathcal L_{\rm topology}
+\lambda_{\rm res}\lVert R_{\rm protected}\odot(A-X)\rVert_1.
\]

生成器仍应被视为 proposal producer；训练损失不能代替独立最终验证。

### 4.4 双边界微分同胚外观运输

把当前中心控制点扩展为每行双边界控制点：

\[
[\ell_1,c_1,r_1,\ldots,\ell_K,c_K,r_K],
\]

并加入上下端点、gap 和固定外围 anchor。令 \(u=\phi-\operatorname{id}\)，要求：

\[
\lVert u\rVert_\infty\le\delta,
\qquad
\det(I+\nabla u)>0,
\]

\[
u=0\quad\text{in protected regions},
\]

并验证 inverse consistency：

\[
\lVert\phi\circ\phi^{-1}-\operatorname{id}\rVert\le\epsilon_{\rm inv}.
\]

低置信节点的位移上限应更小：

\[
\delta_k=\delta_{\max}f(q_k),\qquad f'(q)>0.
\]

连续域正 Jacobian 仍不能自动保证离散量化后不产生融合/断裂，因此输出后还要重新提取结构图和拓扑审计。

### 4.5 独立级联 verifier

建议按硬门顺序验收，而不是把所有指标混成一个总分：

1. **来源/画布门**：尺寸、方向、位深、像素标定、文件哈希、mask 外逐码值一致；
2. **测量一致性门**：有 sinogram 时用 Poisson deviance/whitened reprojection residual；无投影时用明确标注为较弱的 re-degradation consistency；
3. **强度门**：分材料/区域的均值、动态范围、直方图与衰减值偏差；
4. **几何门**：中心、双边界、width、gap、endpoint、pitch、长度、ASSD/HD95；
5. **形变门**：最大位移、应变、负 Jacobian 比例、inverse error；
6. **拓扑门**：layer count、split/merge、连通分量、邻接图和 persistent topology；
7. **稳定性门**：候选间方差、输入扰动敏感性、guide 随机种子差异；
8. **收益排序**：只有通过前七门的候选才按去噪、可见性和下游测量收益排序。

如果任何硬门失败，其他视觉指标不能补偿。

### 4.6 三层输出状态

当前 “identity fallback” 必须重命名和分层：

- `CORRECTED`：生成候选与非零 warp 均通过全部证书，并相对 no-warp 有严格收益；
- `APPEARANCE_ONLY`：生成候选可用于查看，但没有可证明的几何校正收益，输出 no-warp generation；禁止把它解释为计量安全；
- `ABSTAIN_FOR_MEASUREMENT`：生成候选本身未通过结构/强度/稳定性门；不交付增强图用于测量，回到 raw/guide 和人工复核。

这样可以避免把“对生成图不再变形”误写成“系统已经回到可信原始输入”。

---

## 5. 可执行的优化优先级

### P0：不训练新生成器也应立即完成

1. 把 width、gap、endpoint、layer count 和 confidence 加入最终候选准入；
2. identity 与非零候选共同进行 Pareto 比较，非零候选必须严格优于 identity；
3. 把全局 SSIM 改为局部 layer-wise / endpoint-wise 审计；
4. 加入 raw final veto，而不是只在 guide 阶段参考 raw；
5. 区分 `APPEARANCE_ONLY` 和 `ABSTAIN_FOR_MEASUREMENT`；
6. 输出每条层纹的 before/after/error/confidence，而不只输出总体均值；
7. 建立新增、删除、融合、断裂、宽度漂移和缺陷擦除的 synthetic hard cases；
8. 加入实际导出 TIFF 的读回测试、像素标定与真正位深说明。

这些改动直接提高论文可信度，投入小于训练大生成器。

### P1：形成 MeaGuard-CT/Full 的核心方法

1. 实现 correlation-shaped blind-region bank 与局部 covariance/NPS guide；
2. 使 guide 默认与生成候选完全解耦，低频 proposal prior 仅作消融；
3. 构建双边界、gap、endpoint 和 uncertainty measurement graph；
4. 将 row-wise warp 升级为 identity-centered diffeomorphic flow；
5. 增加正 Jacobian、逆一致和量化后 topology hard certificate；
6. 用独立 evaluator 计算最终结构误差，避免同一测量器自证；
7. 用分组校准得到阈值，报告 risk–coverage 和 unsafe-accept。

### P2：完整生成模型与顶会实验

1. 增加开放、固定、可复现的 CT residual flow/bridge generator；
2. 直接输出 float/high-bit-depth，原生尺寸或可证明一致的 tiled inference；
3. 把 measurement graph 和 degradation descriptor 加入生成阶段；
4. 有投影数据时加入真正 forward consistency；没有时明确限定为 reconstructed-image-domain framework；
5. 加入 2.5D 邻层一致性；
6. 在多扫描器、多材料、多工件、不同剂量和重建核上验证；
7. 运行强生成、判别式、自监督与经典基线，并进行公平信息预算控制。

### P3：效率与部署

1. 将 4–8 步教师蒸馏到 1–2 步；
2. 把多 blind-region teacher 蒸馏到轻量 guide；
3. GPU 化局部测量、warp 和候选审计；
4. 依据风险动态选择候选数和迭代步数；
5. 完整记录时间、显存、吞吐、拒绝原因和人工复核成本。

---

## 6. 顶会论文叙事与文字润色

### 6.1 推荐标题

最有辨识度的标题：

> **Only Enhance What Can Be Verified: Measurement-Grounded Selective Generative Restoration for Industrial CT**

保留系统名的版本：

> **MeaGuard-CT: Measurement-Grounded Selective Generative Restoration with Diffeomorphic Verification**

如果没有原始投影、正 Jacobian 实现和校准实验，则应保守使用：

> **MeaGuard-CT: Geometry-Anchored Candidate-and-Verify Enhancement for Industrial CT**

### 6.2 推荐的一句话主张

不建议：

> We generate clean CT images while exactly preserving their geometry.

建议：

> We formulate industrial CT enhancement as selective restoration: a generative prior may propose appearance improvements, but only independently supported, geometrically admissible, and quantization-verified modifications are accepted.

中文：

> 我们将工业 CT 增强表述为选择性恢复问题：生成先验可以提出外观改善，但系统只接受得到独立测量证据支持、满足可逆几何约束并通过实际量化验证的修改。

### 6.3 推荐贡献组织

不要按代码模块罗列贡献，应形成四层因果链：

1. **Evidence**：针对 CT 重建相关噪声提取带不确定性的结构证据；
2. **Proposal**：使用原生分辨率、输入锚定的 residual generator 提出温和增强候选；
3. **Projection**：将候选投影到双边界、宽度、夹层、端点和拓扑约束的可行集合；
4. **Decision**：以独立 verifier 和校准后的 abstention 决定交付或拒绝。

### 6.4 推荐的论文创新点表述

完成 Full 版本后可以写：

1. 提出一个生成器无关的选择性恢复框架，将 appearance proposal 与 measurement evidence 严格隔离；
2. 提出相关噪声感知的工业 CT 测量图，显式表示层纹双边界、宽度、夹层、端点及其不确定性；
3. 提出 evidence-constrained diffeomorphic appearance transport，仅在可信区域执行有界、可逆的生成外观运输；
4. 提出量化感知的多轴 verifier 和分组校准拒绝机制，并建立计量/幻觉导向评测。

不能提前使用：

- `state-of-the-art CT denoising`；
- `hallucination-free`；
- `guaranteed geometry preservation`；
- `physics-informed`，除非使用真实 forward operator；
- `true 16-bit/HU-preserving`，除非生成链路保留并验证原始强度精度；
- `Blind2Sound implementation`；
- `topology-preserving`，除非实现正 Jacobian、逆一致和离散拓扑测试。

### 6.5 摘要逻辑

摘要建议严格采用五句结构：

1. **Problem**：生成增强可以改善工业 CT 可见性，但会改变细层结构，从而破坏计量；
2. **Gap**：现有恢复模型通常把感知质量和结构真实性交给同一生成器，也缺少可执行的拒绝机制；
3. **Method**：MeaGuard-CT 分离 proposal、measurement evidence 与 raw veto，并通过相关噪声感知 guide、测量图和可逆投影验证候选；
4. **Decision**：只有实际量化结果通过局部计量、拓扑、稳定性和下游任务证书才交付，否则显式 abstain；
5. **Evidence**：用跨设备独立真值和 hallucination hard cases 报告计量误差、缺陷检测和 risk–coverage。

实验完成前不要在摘要中预写 SOTA 或具体提升百分比。

---

## 7. 实验设计的必要升级

### 7.1 数据与划分

- 当前 7 张图只作为开发/回归集，不能进入最终测试；
- 按 scanner → batch → physical specimen → repeat/dose → slice 划分；
- 同一工件的所有切片、重复扫描和 patch 必须在同一 split；
- 需要 synthetic、paired/high-dose、traceable metrology 和 field OOD 四条数据轨道；
- 真实测量至少来自高剂量/重复平均、标准模体、显微截面、micro-CT 或 CMM 中的一种；
- 如果没有 sinogram，论文必须明确限定为 reconstructed-image-domain enhancement。

### 7.2 主基线

Blind guide：

- 当前 4×4 re-visible；
- SwinIA；
- Zero-Shot INR blind spot；
- Blind2Sound；
- TM-BSN；
- NSP；
- correlation-aware proposed guide。

Restoration：

- raw / BM3D / TV-TGV / 强判别式网络；
- direct generation；
- size-lock only；
- DiffBIR/OSEDiff/flow/bridge 中至少一个可复现开放生成方法；
- unconstrained optical flow/TPS；
- MeaGuard-CT/Base；
- MeaGuard-CT/Full；
- oracle geometry 上界。

公平原则：比较相同输入信息、相同训练数据、相同位深和相同原生尺寸；不能把自然图像预训练模型的外部数据优势隐去。

### 7.3 主指标

1. **噪声与成像**：RMSE/PSNR/SSIM、NPS、残差自相关、MTF/TTF、CNR、低对比可检测性；
2. **计量**：物理单位厚度 MAE、长度、端点、gap、pitch、曲率、重复性和 Bland–Altman；
3. **结构**：ASSD、HD95、layer count、split/merge、断裂、邻接图错误；
4. **幻觉**：伪层纹、漏层纹、缺陷擦除、假缺陷、intrinsic/extrinsic hard-case detection；
5. **安全**：unsafe-accept、safe-reject、fallback rate、coverage、AURC、分组 calibration；
6. **任务**：厚度测量误差、缺陷检测 FROC/AUC/recall；
7. **效率**：单图/整卷时间、显存、候选数量和能耗。

### 7.4 最关键的消融

- fixed 4×4 mask vs correlation-shaped mask bank；
- global PG vs local variance/covariance vs whitening；
- guide 与生成低频耦合关闭/开启；
- center-only vs +boundary vs +width/gap/endpoint；
- monotone row warp vs diffeomorphic flow；
- global SSIM guard vs local measurement verifier；
- heuristic confidence vs calibrated confidence；
- no fallback vs generation no-warp vs system abstention；
- floating-point audit vs actual export-depth audit；
- 2D vs 2.5D；
- one-step vs 4–8 step vs multi-step；
- generator seed/model variation。

---

## 8. 建议的论文拆分策略

当前方法包含两个本身都足以形成研究问题的方向：

### 推荐主论文：MeaGuard-CT

聚焦：measurement-grounded generative restoration、diffeomorphic projection、independent verifier 和 selective abstention。

盲去噪 guide 在该论文中应作为可替换 evidence extractor；可以采用 strongest available guide 加 CT correlation adaptation，但不必同时宣称发明全新的通用盲去噪框架。

### 可独立形成的第二篇论文：CorrBlind-CT

聚焦：重建域局部协方差、correlation-shaped blind region、covariance-aware re-visible、2.5D/投影一致性和工业 CT 噪声基准。

如果把两条线全部塞进一篇论文，容易出现模块过多、主贡献不聚焦、每个部分实验不足的问题。对于 CVPR/ICCV，推荐第一条作为主线；对于 NeurIPS/ICLR，若能给出自监督风险偏差或选择性保证的理论结果，第二条或二者的统一理论版本更合适。

---

## 9. 建议投稿定位

- **CVPR / ICCV**：最匹配。需要完整视觉方法、公开数据或强 benchmark、跨设备实验和清晰的 qualitative failure analysis。
- **NeurIPS / ICLR**：需要从工业特例上升为通用 measurement-sensitive restoration，并给出风险、投影或 selective guarantee 的理论分析。
- **MICCAI**：若转向医疗 CT/MRI 并具有临床/医学下游验证则合适；纯工业 CT 不是最自然的定位。
- **AAAI / IJCAI**：可接受系统性 AI 方法，但仍需要比工程规则更一般的方法论和多数据验证。

现阶段距离顶会的主要差距按重要性排序为：

1. 独立物理真值与跨设备数据；
2. verifier 的独立性和局部硬证书；
3. 真实高位深、开放且可复现的生成路径；
4. correlation-aware guide；
5. diffeomorphic/full-geometry projection；
6. 幻觉与选择性风险 benchmark；
7. 最后才是更大 backbone 和一步蒸馏。

---

## 10. 最终建议

### 应保留

- 当前“生成候选不是事实”的基本哲学；
- 原生尺寸处理；
- raw/guide/appearance 的职责隔离；
- 小位移、保护区和 provenance；
- candidate search、审计与 exact no-op；
- 面向层纹长度、宽度和夹层的任务目标。

### 应立即修改

- 把 width、gap、endpoint、confidence 从报告项改为准入项；
- 非零 warp 必须严格优于 no-warp；
- 增加局部 raw veto 和明确的 system abstention；
- 停止把 8-bit×257 称为真实 16-bit 恢复；
- 停止把保序行映射称为 topology-preserving；
- 用局部测量指标替换主导性的全局 SSIM。

### 应作为论文 Full 版本实现

- CT correlation-aware guide；
- 双边界/width/gap measurement graph；
- 原生高位深少步 residual generator；
- identity-centered diffeomorphic projection；
- independent cascaded verifier；
- calibrated selective fallback；
- 独立计量与幻觉 benchmark。

一句话总结：

> **这条路线不需要变成“更大的生成模型”，而需要变成“证据更独立、约束更完整、拒绝更可信、评测更接近真实测量”的生成恢复系统。**
