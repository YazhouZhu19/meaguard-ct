# Only Enhance What Can Be Verified: Measurement-Grounded Selective Generative Restoration for Industrial CT

## 1. 本文首先解决什么问题

### 1.1 应用背景

工业 CT 图像常受到量子噪声、散射、重建核、条纹、运动以及低剂量采集等因素影响。噪声不仅降低层纹、夹层和缺陷边界的可见性，还会增加长度、宽度、间距和端点位置的测量方差。因此，图像增强既需要降低噪声和雾状伪影，也需要保留后续检测与计量所依赖的微细结构。

生成式恢复模型能够产生清晰、自然且高对比度的图像，但它优化的通常是像素误差、感知质量或目标分布匹配。这些目标并不保证增强结果中的每条边界都受到观测数据支持。模型可能在视觉上改善图像的同时，移动、增厚、缩短、连接或补绘薄层结构。对于普通视觉任务，这种变化有时可以接受；对于工业 CT 计量，它会直接改变被测对象。

因此，本文研究的不是一般意义上的“如何生成更清晰的 CT 图像”，而是：

> **在干净真值通常不可获得、重建噪声具有空间相关性、微细结构又承担计量意义的条件下，如何只接受那些得到独立测量证据支持的生成式增强，并在证据不足时主动拒绝交付？**

### 1.2 核心矛盾

本文聚焦以下四个相互关联的困难。

#### P1：感知改善不等于计量正确

更锐利、更平滑或更符合自然图像先验的结果，未必具有更准确的层纹长度、宽度和夹层距离。全局 PSNR、SSIM 或感知指标还可能被大面积背景主导，从而掩盖少数细边界的局部错误。

#### P2：真实结构与噪声来自同一个退化观测

实际使用时通常只有单次低质量重建图像，没有与其严格配准的干净真值。薄层纹和相关噪声都位于高频区域，强去噪容易删除真实结构，弱去噪又会把噪声误当作边界。由同一个生成器同时产生增强结果和验证证据，会形成自我验证。

#### P3：结构保持不能简化为尺寸一致或中心线对齐

输出分辨率与输入相同，并不代表几何结构相同；中心线对齐也不能保证左右边界、上下端点、层纹宽度和夹层宽度正确。缺少可逆性约束的局部 warp 还可能产生折叠、合并或断裂。

#### P4：传统恢复系统被迫对每一张图给出结果

当原图信噪比过低、结构证据互相冲突或生成结果不稳定时，系统仍然输出一张“最好看”的结果。这种 forced restoration 将模型不确定性隐藏在确定性图像中，不适合测量场景。

### 1.3 形式化定义

给定工业 CT 重建图像

\[
X\in\mathbb R^{H\times W},
\]

其未知理想图像记为 \(Y^*\)。设 \(\mathcal M(\cdot)\) 为与任务相关的测量算子，包含层纹双边界、长度、宽度、间距、端点和邻接关系；\(\mathcal T(\cdot)\) 表示离散拓扑；\(\mathcal Q(\cdot)\) 表示去噪、对比度和可见性收益。

普通恢复方法直接学习

\[
\widehat Y=G_\theta(X),
\]

但在没有 \(Y^*\) 的情况下，无法仅凭 \(\mathcal Q(\widehat Y)\) 判断 \(\mathcal M(\widehat Y)\) 是否可信。

本文把恢复改写为选择性决策：

\[
(\widehat Y,a,c)=F(X),
\]

其中 \(a\in\{\texttt{CORRECTED},\texttt{APPEARANCE\_ONLY},\texttt{ABSTAIN\_FOR\_MEASUREMENT}\}\) 是交付状态，\(c\) 是可审计证书。只有候选通过独立测量、强度、形变、拓扑和稳定性验证时，才进入 `CORRECTED`；其余状态均不得被解释为计量安全。

我们的目标不是无条件最大化视觉质量，而是在给定选择性风险上限 \(\varepsilon\) 时最大化可交付覆盖率：

\[
\max_F\;\mathrm{Coverage}(F)
=\mathbb E[\mathbb 1(a=\texttt{CORRECTED})]
\quad\text{s.t.}\quad
R_{\mathrm{sel}}(F)
=\frac{\mathbb E[\mathbb 1(a=\texttt{CORRECTED})
\mathcal L_{\mathrm{meas}}(\widehat Y,Y^*)]}
{\mathbb E[\mathbb 1(a=\texttt{CORRECTED})]+\eta}
\leq\varepsilon.
\]

由于部署时 \(Y^*\) 不可见，系统使用独立证据构造可计算的风险上界或校准代理，并在具有物理计量真值的验证集上校准其阈值。该定义把评价重点从“平均图像质量最高”转为“在明确覆盖率下，已接受样本的计量风险足够低”。

### 1.4 本文的研究问题

本文具体回答四个问题：

1. 如何从单幅含噪 CT 图像中提取不依赖生成候选、且带不确定性的微细结构证据？
2. 如何在利用生成先验去噪和增强的同时，把允许的外观变化限制在测量可行集合内？
3. 如何把结构一致性、不确定性和实际增强收益转化为可校准的接受或拒绝决策？
4. 在跨设备、材料和退化条件变化时，能否在给定计量风险上限下维持具有实用价值的自动交付覆盖率？

全文的核心可检验假设是：

> 在相同视觉增强质量下，局部测量验证与选择性拒绝能够显著降低大计量误差和拓扑失败；在相同计量风险上限下，生成候选能够比纯判别式恢复提供更高的可用覆盖率或缺陷可见性。

---

## 2. 核心思想

本文采用一个简单但严格的原则：

> **A generator may propose; only independent evidence may authorize.**

生成模型仅负责提出外观更清晰的候选，不拥有结构真值解释权。结构证据从原始观测及其相关噪声感知预恢复结果中独立提取；候选必须先投影到测量允许的几何集合，再通过独立 verifier。无法验证的增强不被用于计量。

本文中的 `verified` 是一个操作性、经校准的概念：候选通过与生成器解耦的观测证据、计量容差和拓扑检查，并且这些判据在 phantom、高剂量/多帧参考、micro-CT 或独立物理测量真值上完成校准。它不表示在单幅噪声输入上证明了不可观测的绝对真值。

这一区分产生三种角色：

- **Proposal**：生成模型回答“什么样的外观可能更清晰”；
- **Evidence**：原图和测量 guide 回答“哪些结构位置得到观测支持”；
- **Decision**：独立 verifier 回答“该候选是否足以安全交付”。

---

## 3. 提出的方法：MeaGuard-CT

给定输入 \(X\)，MeaGuard-CT 由三个顶层逻辑组成：测量证据构建、受约束的候选生成与投影、选择性验证与交付。实现上展开为五个因果连续的阶段：

\[
X
\xrightarrow{\text{evidence}}
(B,\mathcal G,\Sigma)
\xrightarrow{\text{proposal}}
A
\xrightarrow{\text{projection}}
\widetilde Y
\xrightarrow{\text{verification}}
(a,c)
\xrightarrow{\text{selection}}
Y_{\mathrm{out}}.
\]

这些阶段不是并列堆叠：证据阶段解决 P2，候选阶段回应 P1，投影阶段解决 P3，验证与选择阶段解决 P4。

### 3.1 相关噪声感知的独立测量证据

首先估计重建域中的局部噪声协方差或噪声功率谱：

\[
K_p(\Delta x,\Delta y)
=\operatorname{Cov}[n(p),n(p+(\Delta x,\Delta y))].
\]

系统依据相关长度和方向生成局部 blind-region bank，而不是对所有图像使用固定遮挡。相关噪声感知的自监督 guide \(B=D_\phi(X)\) 仅用于提高边界测量的稳定性，不直接充当最终输出。

在 \(B\) 上检测结构后，系统回到原始图像 \(X\) 的局部邻域重新测量并执行 raw veto。每条层纹表示为带不确定性的节点：

\[
z_k=\{\ell_k(y),r_k(y),c_k(y),L_k,w_k,t_k,b_k,q_k,\Sigma_k\},
\]

相邻层纹通过夹层宽度、pitch 和邻接关系构成边。由此得到完整测量图 \(\mathcal G\)，而不是只有中心线的一组控制点。

这一阶段回答：**哪些边界得到输入观测支持，以及证据有多可靠？**

### 3.2 原生分辨率、输入锚定的生成候选

生成器接收原图、guide、测量图栅格和退化条件：

\[
A=G_\theta(X,B,\operatorname{Raster}(\mathcal G),d,R).
\]

其中 \(d\) 表示设备、剂量、重建核及局部噪声描述，\(R\) 是允许修改的风险区域。生成器在输入原生网格和高位深域中预测受限残差，并以 4–8 步确定性 flow 或 diffusion bridge 生成候选。保护区域内残差被约束为零。

候选集合显式保留原始图、guide、无几何形变的生成结果和有限个投影结果：

\[
\mathcal C(X)=\{X,B,A,A\circ\phi_1,\ldots,A\circ\phi_K\}.
\]

其中 \(X\) 才是真正的观测安全基准；无形变的 \(A\) 只是 no-warp generation，不能被误称为回退到原始数据。\(B\) 用于辅助测量和人工复核，不自动作为定量强度真值。

生成目标同时约束稳健重建、频谱、测量图和保护区残差：

\[
\mathcal L_G=
\lambda_{\mathrm{rec}}\mathcal L_{\mathrm{robust}}
+\lambda_{\mathrm{freq}}\mathcal L_{\mathrm{NPS/MTF}}
+\lambda_{\mathrm{graph}}\mathcal L_{\mathrm{meas}}
+\lambda_{\mathrm{res}}\|R_{\mathrm{protected}}\odot(A-X)\|_1.
\]

这一阶段回答：**在不改变画布和可信区域的前提下，什么增强结果可能提高可见性？** 它只产生 proposal，不产生最终结论。

### 3.3 测量约束的微分同胚外观投影

生成候选 \(A\) 可能仍存在局部边界漂移。系统据此求解接近恒等映射的形变 \(\phi=\operatorname{id}+u\)：

\[
\phi^*=\arg\min_\phi
\mathcal L_{\mathrm{anchor}}(\phi(A),\mathcal G)
+\lambda_s\mathcal R_{\mathrm{smooth}}(\phi)
+\lambda_i\mathcal R_{\mathrm{inverse}}(\phi),
\]

满足

\[
\|u\|_\infty\leq\delta,
\qquad
\det(I+\nabla u)>0,
\qquad
u=0\;\text{in protected regions}.
\]

控制点包括双边界、中心线、上下端点和夹层关系。位移上限由证据置信度控制：低置信结构只允许更小变化。投影结果为

\[
\widetilde Y=A\circ\phi^*.
\]

连续域的正 Jacobian 之外，还在实际量化输出上重新检测连通性、层纹数量、split/merge 和邻接关系，避免插值与取整产生离散拓扑错误。

这一阶段回答：**如何把生成候选限制到由测量证据定义的可行几何集合中？**

### 3.4 与生成器解耦的级联验证

系统不使用一个可以相互补偿的综合分数，而采用顺序硬门：

1. 画布、方向、位深、像素标定和 provenance；
2. 投影或 re-degradation 数据一致性；
3. 分区域强度与材料一致性；
4. 双边界、长度、宽度、夹层、端点和 pitch；
5. 最大位移、应变、Jacobian 和逆一致性；
6. layer count、连通性、split/merge 与邻接拓扑；
7. 多随机种子、轻微输入扰动和 guide 重估下的稳定性；
8. 相对于 no-warp/identity 候选的严格增强收益。

任一硬门失败，视觉质量提升都不能补偿。非零形变只有在通过全部硬门，并以超过校准裕量的幅度优于 no-warp 候选时才能被接受。

这一阶段回答：**候选中的每项结构变化是否能够被独立证据验证？**

### 3.5 选择性交付

最终决策不是简单的成功或失败，而是三层输出：

- `CORRECTED`：生成与形变均通过全部证书，可按规定范围用于计量；
- `APPEARANCE_ONLY`：增强候选可用于观察，但没有足够证据支持结构校正，不得宣称计量安全；
- `ABSTAIN_FOR_MEASUREMENT`：候选未通过测量、强度、拓扑或稳定性验证，系统不交付增强图用于测量，转回 raw/guide 或人工复核。

阈值不在测试集上手工调整，而是在具有独立物理计量真值的数据上按扫描器、材料和缺陷类型分组校准。系统报告 selective risk–coverage 曲线，而不仅报告所有样本的平均图像质量。

这一阶段回答：**证据不足时，系统如何显式承认不知道？**

---

## 4. 统一目标

MeaGuard-CT 可以概括为受约束的候选选择。先定义可接受集合：

\[
\mathcal F(X)=\left\{Y\in\mathcal C(X):
\begin{cases}
d_{\mathrm{data}}(Y,X)\leq\tau_d,\\
d_{\mathrm{meas}}(\mathcal M(Y),\mathcal G)\leq\tau_m(\Sigma),\\
d_{\mathrm{top}}(\mathcal T(Y),\mathcal T(\mathcal G))=0,\\
J_{\min}(\phi)>0,\\
s_{\mathrm{stab}}(Y)\leq\tau_s,\\
\Delta\mathcal Q(Y,X)>\gamma.
\end{cases}
\right\}.
\]

当 \(\mathcal F(X)\neq\varnothing\) 时，在全部硬约束通过后才按视觉和下游任务收益选择：

\[
\widehat Y=\arg\max_{Y\in\mathcal F(X)}\Delta\mathcal Q(Y,X).
\]

其中 \(\gamma\) 是拒绝无必要修改的校准裕量。若 \(\mathcal F(X)=\varnothing\)，则输出 `ABSTAIN_FOR_MEASUREMENT`；若只有外观候选通过视觉门而未通过计量证书，则输出 `APPEARANCE_ONLY`。视觉收益不能与测量错误相互抵消。

该目标体现本文与普通“生成增强 + 后处理”的本质差别：后处理不是为了让图像更好看，而是把生成结果投影到可测量、可验证的可行集合；验证器也不是辅助评分器，而是决定系统是否有权交付结果的选择性决策器。

---

## 5. 建议凝练为三项论文贡献

1. **问题与框架贡献**：将工业 CT 生成式增强系统化地表述为 measurement-grounded selective restoration，在计量风险约束下优化可交付覆盖率，而不是无条件输出感知最优图像。
2. **方法贡献**：提出生成器解耦的证据—候选—投影架构，以相关噪声感知测量图和置信度控制的微分同胚投影约束层纹双边界、宽度、长度、夹层及拓扑。
3. **验证贡献**：提出独立级联 verifier、raw veto 与校准拒绝机制，并以物理计量误差、拓扑错误和 risk–coverage 评价生成恢复中的结构幻觉。

只有在最终检索能够充分证明时，才在投稿版本中加入“首次”；默认使用“we formulate”而不是“we are the first”。

---

## 6. 建议的 Introduction 逻辑

Introduction 应严格按照以下顺序展开。

1. 工业 CT 增强服务于检测和计量，而不仅是视觉观察；薄层结构的微小偏差可能直接改变测量。
2. 生成式模型改善了噪声和可见性，却可能生成未受观测支持的锐利边界；现有全局图像指标不能排除该风险。
3. 现有方法的根本缺口不是生成能力不足，而是 proposal、evidence 和 decision 没有分离，并且系统无法在证据不足时拒绝。
4. 本文把增强定义为选择性恢复：只交付能够通过独立测量证据、可逆几何约束和量化后验证的修改。
5. 简述 MeaGuard-CT 的三段逻辑并列出三项贡献。

不要在问题尚未建立之前介绍 U-Net、flow、diffusion、mask、warp 或阈值。否则读者会把论文理解成多个工程模块的组合，而不是由一个核心问题推导出的统一方法。

---

## 7. 可直接用于摘要前半部分的表述

### 中文版本

生成式恢复能够显著改善工业 CT 图像的噪声和结构可见性，但视觉上更清晰的结果未必保留可测量的几何真实性。特别是在缺少配准干净真值时，模型可能移动、增厚或补绘薄层边界，而常用的全局图像质量指标无法可靠识别这些局部结构幻觉。本文因此将工业 CT 增强重新表述为测量约束下的选择性恢复问题：生成模型可以提出外观增强候选，但只有得到独立观测证据支持、满足可逆几何约束并通过实际量化验证的修改才被交付。

### English version

Generative restoration can substantially improve noise suppression and structural visibility in industrial CT, yet a perceptually cleaner image is not necessarily geometrically faithful for measurement. In the absence of registered clean targets, a model may shift, thicken, connect, or hallucinate thin lamellar boundaries, while global image-quality metrics can overlook such localized structural errors. We therefore formulate industrial CT enhancement as measurement-grounded selective restoration: a generative model may propose appearance improvements, but only modifications supported by independent observational evidence, admitted by reversible geometric constraints, and verified after quantization are delivered.

---

## 8. 表述边界

在尚未完成对应证明和实验前，不使用以下绝对化表述：

- `hallucination-free`；
- `guaranteed geometry preservation`；
- `topology-preserving`；
- `true 16-bit/HU-preserving`；
- `physics-informed`；
- `state-of-the-art blind denoising`。

更稳健的表述是：

- `measurement-grounded`；
- `geometry-admissible`；
- `diffeomorphism-constrained`；
- `selectively delivered`；
- `calibrated for measurement risk`；
- `verified on quantized outputs`。
