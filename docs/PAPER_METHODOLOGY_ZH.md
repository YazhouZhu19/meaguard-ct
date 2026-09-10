# Only Enhance What Can Be Verified: Measurement-Grounded Selective Generative Restoration for Industrial CT

> 论文方法论底稿 v0.2（2026-09-10）
> 系统名：**MeaGuard-CT**
> 本文同时描述当前工程基线与论文目标方法；两者必须通过状态标签严格区分。最新的问题凝练和选择性风险定义见
> [PAPER_PROBLEM_AND_METHOD_ZH.md](PAPER_PROBLEM_AND_METHOD_ZH.md)，代码对应关系见
> [IMPLEMENTATION_STATUS.md](IMPLEMENTATION_STATUS.md)。

## 0. 文档定位与主张边界

本文档用于把当前可运行工程整理为可投稿顶级 AI/计算机视觉会议的方法学框架，并明确区分：

- **Current baseline（当前已实现）**：外部生成候选、原生尺寸锁定、单图自监督盲去噪 guide、层纹中心与端点测量、保序小形变、保护区、审计和精确 identity fallback。
- **Paper target（论文目标版）**：显式双边界/宽度/间隙结构图、生成器独立的结构证据、置信度校准、可微且无折叠的拓扑保持形变、量化后局部计量证书、风险感知拒绝机制，以及独立物理真值上的系统实验。

当前工程是一个较强的研究原型，但现有 7 张开发图像不能支持 SOTA、计量安全或拓扑保证等论文结论。全文必须遵循“代码、实验和主张逐项对应”的原则。

推荐的核心论点是：

> 不要求生成模型同时承担感知增强和计量真实性。生成结果仅作为外观载体；单图盲去噪结果提出几何目标；原始图像提供独立复测、置信度和否决证据；最终只允许执行有界、受保护、可审计的坐标运输。若量化后的候选不能证明取得安全的结构改善，系统精确退回 identity。

因此，论文不应被定位为新的扩散生成器、Blind2Sound 的复现、CT 重建算法或通用盲去噪 SOTA，而应被定位为：

> **面向工业计量的、生成器无关的 candidate-and-verify 图像恢复框架。**

---

## 1. 研究问题

### 1.1 应用背景

工业 CT 层纹图像同时具有两个目标：

1. 降低雾状噪声、颗粒噪声和局部低对比度，改善可视性；
2. 保持每个层纹及夹层的中心、双边界、宽度、长度、端点、节距和邻接关系，以支持后续检测与尺寸测量。

生成式恢复容易获得更清洁的视觉结果，但它可能移动边界、改变宽度、补造或删除结构。传统保真去噪通常更保守，却未必能达到参考图的视觉质量。本研究解决的不是“如何生成更好看的图”，而是：

> 如何把一个不可完全信任的生成结果，转换为具有明确像素来源、几何约束、局部证据、风险证书和拒绝能力的增强结果？

### 1.2 形式化问题

设原始 CT 图像为

\[
X\in\mathbb{R}^{H\times W},
\]

外部或开放生成器给出的候选为 \(\widetilde A\)，原生像素域为

\[
\Omega=\{1,\ldots,H\}\times\{1,\ldots,W\}.
\]

尺寸锁定后得到外观载体

\[
A=\mathcal S_{\Omega}(\widetilde A).
\]

盲去噪 guide 为

\[
B=D_\theta(X),
\]

其作用是帮助测量结构，而不是把其像素写回最终图像。最终输出写为

\[
Y(p)=\mathcal I[A](\phi(p)), \qquad p\in\Omega,
\]

其中 \(\phi:\Omega\rightarrow\Omega\) 是受约束坐标映射，\(\mathcal I\) 是插值算子。

三类输入必须具有严格职责隔离：

\[
\boxed{A:\text{appearance}\quad B:\text{geometry proposal}\quad X:\text{evidence and veto}}
\]

- \(A\)：最终灰度与纹理的唯一来源；
- \(B\)：中心轨迹、双边界、宽度、间隙和端点的几何提议；
- \(X\)：在相同坐标复测，估计可信度、设置容差并否决不安全候选；不与 \(B\) 做简单几何平均，也不直接写入 \(Y\)。

更准确的来源主张是“输出像素为 \(A\) 邻域采样的插值或凸组合”，不能写成“每个输出码值未经改变地来自某一个输入像素”。

### 1.3 可证伪假设

- **H1，感知质量**：相对于 raw 和非生成盲去噪基线，MeaGuard-CT 能降低噪声并提升结构可见性。
- **H2，计量非劣性**：相对于直接生成，完整方法显著降低宽度、长度、端点、间隙和节距误差；相对于 raw，在预注册容差内满足非劣性。
- **H3，生成安全性**：结构图约束和拒绝机制降低伪层纹、漏层纹、融合、断裂和缺陷擦除率。
- **H4，风险有效性**：不确定性/风险分数能识别错误校正，且选择性输出在覆盖率下降时具有单调改善的风险曲线。

---

## 2. 总体方法

以下流程图描述论文目标架构，不表示所有节点均已在当前基线中实现；
逐项状态以 [IMPLEMENTATION_STATUS.md](IMPLEMENTATION_STATUS.md) 为准。

```mermaid
flowchart LR
    X[Raw CT X] --> D[Single-image blind guide D]
    X --> V[Raw re-measurement / veto]
    G[External or open generator] --> A0[Generated proposal]
    A0 --> S[Native-size lock]
    S --> A[Appearance carrier A]
    D --> MB[Guide boundary graph]
    X --> MB
    MB --> C[Confidence calibration]
    V --> C
    A --> MA[Proposal boundary graph]
    C --> M[Topology-aware ordered matching]
    MA --> M
    M --> W[Target: bounded diffeomorphic appearance transport]
    A --> W
    W --> Q[Actual-bit-depth quantization]
    Q --> AUDIT[Geometry / topology / appearance / provenance audit]
    X --> AUDIT
    C --> AUDIT
    AUDIT -->|all measurement gates pass| Y[CORRECTED]
    AUDIT -->|visual use only| I[APPEARANCE_ONLY]
    AUDIT -->|insufficient evidence| R[ABSTAIN FOR MEASUREMENT]
```

框架由六个阶段组成：

1. **Native-size proposal**：生成候选在任何几何投影前一次性校正至原图尺寸；不裁剪、不补边、不进行后续缩放。
2. **Blind measurement guide**：在原图上进行单图自监督盲去噪，获得更易测量但不被当作真值的 guide。
3. **Uncertainty-aware measurement graph**：逐层提取中心、双边界、宽度、端点、长度和相邻间隙，并结合 raw 复测估计置信度。
4. **Topology-aware correspondence**：在不打乱左右顺序和邻接关系的前提下，对 guide 与生成候选的结构进行匹配；无法解释的缺失或新增结构触发拒绝。
5. **Evidence-constrained appearance transport（ECAT）**：只移动生成候选的采样坐标，执行小幅、无折叠、受保护的形变。
6. **Quantization-aware candidate-and-verify**：在真实导出位深上审计全部局部结构与外观指标；候选必须严格优于 identity，否则逐码值退回原生尺寸生成图。

---

## 3. 原生尺寸锁定与像素来源契约

### 3.1 尺寸锁定

若生成候选的长宽比与 raw 不一致：

\[
\left|\frac{W_{\widetilde A}/H_{\widetilde A}}{W/H}-1\right|>\epsilon_{\rm ar},
\]

则拒绝该候选。当前实现取 \(\epsilon_{\rm ar}=0.01\)。通过检查后仅允许一次 Lanczos 重采样：

\[
A=\operatorname{Resize}(\widetilde A,H,W).
\]

尺寸处理发生在生成后、几何测量和投影前。后续所有模块固定工作在 \(H\times W\) 原生画布；不再缩放、裁剪或填充。

### 3.2 像素来源约束

最终非 identity 输出只能由 \(A\) 经坐标变换获得：

\[
Y(p)=\mathcal I[A](\phi(p)).
\]

raw 和 guide 只能影响 \(\phi\)、置信度和接受/拒绝，不能向输出注入灰度。应记录以下审计字段：

- 输入和输出尺寸、数据类型与位深；
- 生成候选文件哈希；
- 插值方式；
- 最大/分位位移；
- 可写区域、中央锁定区与背景保护区；
- identity 分支是否被触发；
- 每项准入证书及阈值。

当前工程将 8-bit 生成候选乘以 257 写入 uint16 容器，这并不恢复缺失的 16-bit/HU 信息。论文必须如实称为“16-bit container export”，除非后续建立原生浮点或真实 16-bit 的生成路径。

---

## 4. 单图自监督盲测量 guide

### 4.1 目标

guide 的目标不是直接成为最终增强图，而是形成比 raw 更稳定的结构测量平面。它需要降低局部噪声，同时尽量保持中心线、边界梯度、端点和宽度投影。

### 4.2 当前盲去噪器

当前实现使用紧凑单通道 U-Net，并对单张图像随机初始化后进行实例级拟合。网络输出条件均值和方差：

\[
(\mu_\theta(Z),v_\theta(Z))=D_\theta(Z).
\]

对 \(4\times4\) 子晶格随机隐藏一个 phase，得到掩膜输入 \(H_M(X)\)。完整可见分支停止梯度，adaptive re-visible 合成为

\[
\bar\mu=
\frac{\mu_\theta(H_M(X))+\beta\operatorname{sg}[\mu_\theta(X)]}{1+\beta},
\]

\[
\bar v=
\frac{v_\theta(H_M(X))+\beta^2\operatorname{sg}[v_\theta(X)]}{(1+\beta)^2}.
\]

当前 \(\beta\) 在训练早期为 3，之后逐渐增加至 11。采用全局近似的 Poisson-Gaussian 方差：

\[
\nu(\bar\mu)=\sigma_g^2+\eta_p\bar\mu.
\]

隐藏像素的异方差负对数似然为

\[
\mathcal L_{\rm PG}=
\mathbb E_{p\in M}\left[
\frac{(X_p-\bar\mu_p)^2}{\bar v_p+\nu_p}
+\log(\bar v_p+\nu_p)
\right].
\]

当前总损失为

\[
\mathcal L_D=
\mathcal L_{\rm PG}
+0.35\mathcal L_{\rm Char}
+7.5\mathcal L_{\rm geom}^{\rm coarse}
+0.04\mathcal L_{\rm prior},
\]

其中

\[
\mathcal L_{\rm geom}^{\rm coarse}=
0.34L_{\nabla x}
+0.26L_{\nabla y}
+0.20L_{\rm width\text{-}profile}
+0.12L_{\rm endpoint\text{-}profile}
+0.08L_{\rm shape}.
\]

需要准确表述：当前 width/endpoint 项是全局横纵投影代理，并非逐层 FWHM 和端点的显式监督。

### 4.3 受限低频生成先验

当前代码允许生成候选的低频分量作为很弱的正则。设 \(K_\sigma\) 为高斯滤波，\(P\) 为先验图：

\[
P=X+\omega_X\odot
\operatorname{clip}(K_6*A-K_6*X,-c_p,c_p),
\]

\[
\omega_X(p)=\exp\left[-\left(
\frac{\lVert\nabla K_{0.8}*X(p)\rVert}{\tau_{45}}
\right)^2\right].
\]

该先验只在 raw 弱梯度区域贡献受限低频差异。它使当前 guide 与生成候选存在弱耦合。论文目标版应默认采用 generator-independent guide；当前低频先验只作为消融项，并通过替换/扰乱生成候选证明几何测量不会被 proposal 牵引。

### 4.4 数据投影与 guide 选择

对 16 个盲 phase 分块集成后，设网络预测为 \((\mu,v)\)，后验均值为

\[
\mu_{\rm post}=\frac{Xv+\mu\nu}{v+\nu}.
\]

当前实现进一步使用

\[
\widetilde\mu=0.65\mu_{\rm post}+0.35\mu,
\]

再做 raw 强边缘门控和变化裁剪：

\[
B=X+s\omega_X\operatorname{clip}(\widetilde\mu-X,-c_d,c_d).
\]

候选强度 \(s\) 应通过 raw 宽度、中心、端点、长度、残差相关性和局部结构守护条件选择。

### 4.5 论文目标改进

为处理重建域相关噪声，论文目标版至少需要比较：

- 普通 blind-spot 与相关噪声友好的 masked/downsampled blind-spot；
- 图像域单图训练与有投影数据时的 projection-split 自监督方法；
- 全局 Poisson-Gaussian 近似与局部/频域噪声模型；
- 生成先验关闭、低频先验打开和完全 generator-independent 三种设置。

由于系统不访问 sinogram 或系统矩阵，不能把当前方法称为 physics-informed CT reconstruction，也不能把探测器计数域的 Poisson-Gaussian 模型直接等同于重建图像域真实噪声。

---

## 5. 不确定性感知层纹测量图

### 5.1 节点与边

对左右两侧分别建立有序结构图

\[
\mathcal G^B=(V^B,E_{\rm nbr}^B).
\]

第 \(k\) 个层纹节点为

\[
z_k^B=
\{c_k^B(y),\ell_k^B(y),r_k^B(y),t_k^B,b_k^B,
L_k^B,w_k^B(y),\Sigma_k^B,q_k\},
\]

其中：

- \(c_k(y)\)：中心轨迹；
- \(\ell_k(y),r_k(y)\)：左右边界；
- \(w_k(y)=r_k(y)-\ell_k(y)\)：逐行厚度；
- \(t_k,b_k\)：上、下端点；
- \(L_k\)：沿中心轨迹的弧长；
- \(\Sigma_k\)：测量不确定度；
- \(q_k\)：证据置信度。

相邻节点之间的边表达夹层与节距：

\[
g_k(y)=\ell_{k+1}(y)-r_k(y),
\]

\[
p_k(y)=c_{k+1}(y)-c_k(y).
\]

结构图同时编码 layer count、左右顺序、邻接关系和端点排序。它比仅使用一条中心线更适合厚度测量，也能区分“层纹变细”和“夹层变宽”。

### 5.2 测量方法

建议采用多尺度、亚像素级的测量流程：

1. 在预定义或自动检测的左右 ROI 内估计主方向；
2. 沿法向方向提取灰度/梯度剖面；
3. 用稳健双边缘模型拟合 \(\ell_k,r_k\)，并以 FWHM 作为对照测量；
4. 沿纵向使用连续性正则跟踪 \(c_k(y)\)、\(\ell_k(y)\) 和 \(r_k(y)\)；
5. 端点由纵向响应的变化点与轨迹终止共同确定；
6. 对不同盲掩膜、噪声扰动和尺度重复测量，形成 \(\Sigma_k^B\)。

raw 应在 guide 轨迹附近独立复测得到 \(z_k^X\)。guide 决定坐标目标，raw 仅校准其可信程度。一个可检验的置信度形式为

\[
q_k=q_k^B\exp\left[-\frac12
(z_k^B-z_k^X)^\top
(\Sigma_k^B+\Sigma_k^X)^{-1}
(z_k^B-z_k^X)\right].
\]

置信度应通过独立真值校准，而不能仅凭启发式分数命名为 calibrated confidence。

### 5.3 局部风险图

定义像素级风险图：

\[
R(p)=
\alpha_v R_{\rm predvar}(p)
+\alpha_m R_{\rm measurement}(p)
+\alpha_c R_{\rm correspondence}(p)
+\alpha_g R_{\rm generator}(p)
+\alpha_w R_{\rm warp}(p).
\]

五个分量分别来自盲模型预测方差、测量重复性、匹配残差、生成器多次采样方差和形变敏感度。高风险局部区域应减小位移或保持 identity；若高风险覆盖关键测量区，则整图拒绝。

### 5.4 当前实现与目标差距

当前代码已测得中心轨迹、端点和 median/P10/P90 FWHM；`measure_gaps()` 也已存在。但生产 warp 仍以中心轨迹为主要控制量，width 主要用于掩膜和事后审计，gap 尚未进入最终 warp。当前置信度会被记录和栅格化，但尚未显式缩放位移或剔除低置信度层纹。

论文目标版必须让 width、gap、endpoint 和 confidence 从“记录项”升级为“优化项、硬约束或拒绝条件”。

---

## 6. 拓扑感知对应关系

### 6.1 当前保序匹配

guide 中心位置为 \(f_i\)，生成候选中心为 \(m_j\)，当前使用保序动态规划：

\[
D(i,j)=\min\begin{cases}
D(i-1,j-1)+\rho(|\bar f_i-\bar m_j|/s),\\
D(i,j-1)+\lambda_{\rm skip}.
\end{cases}
\]

保序匹配可避免明显交叉，但不等于完整拓扑证书。

### 6.2 论文目标匹配

节点匹配代价应综合中心、宽度、端点和轨迹：

\[
C_{ij}=\lambda_c d_c(i,j)+\lambda_w d_w(i,j)
+\lambda_e d_e(i,j)+\lambda_p d_{\rm path}(i,j)
+\lambda_u d_{\rm uncertainty}(i,j).
\]

匹配必须保持左右顺序和邻接边。以下情况不能通过坐标 warp 安全修复，应触发局部或全局 abstention：

- 生成图缺失可靠 guide 层纹；
- 生成图存在无法解释的额外连通层纹；
- 相邻层纹已经融合或发生交叉；
- 端点顺序、左右边界或邻接关系不一致；
- 对应关系在扰动下不稳定。

坐标变换只能运输已有外观，不能诚实地创造缺失结构或删除幻觉结构。identity 表示“拒绝宣称已经安全修正”，不表示生成候选天然物理正确。

---

## 7. ECAT：证据约束外观运输

### 7.1 双边界控制点

每一行 \(y\) 的 guide 控制点从中心线扩展为

\[
F_y=[a_0,\ell_1^B,c_1^B,r_1^B,\ldots,
\ell_K^B,c_K^B,r_K^B,a_1],
\]

生成候选的对应控制点为

\[
M_y=[a_0,\ell_{\pi(1)}^A,c_{\pi(1)}^A,r_{\pi(1)}^A,\ldots,a_1].
\]

构造严格单调的横向映射 \(h_y\)：

\[
h_y(F_{y,i})=M_{y,i},\qquad
\frac{\partial h_y}{\partial x}\ge\epsilon_J.
\]

纵向映射同时锚定端点：

\[
v_x(t_k^B)=t_{\pi(k)}^A,\qquad
v_x(b_k^B)=b_{\pi(k)}^A.
\]

高置信度双边界用于保持层纹厚度，邻接边用于保持夹层宽度，端点用于保持长度。低置信度控制点的位移趋向零。

### 7.2 形变优化

令 \(u=\phi-\operatorname{id}\)，输出为 \(Y_\phi=\mathcal I[A]\circ\phi\)。定义中心、宽度、间隙和端点的稳健误差：

\[
D_c(Y)=\frac{\sum_{k,y}q_{k,y}\rho((c_k^Y(y)-c_k^B(y))/s_{k,c})}{\sum_{k,y}q_{k,y}},
\]

\[
D_w(Y)=\frac{\sum_{k,y}q_{k,y}\rho((w_k^Y(y)-w_k^B(y))/s_{k,w})}{\sum_{k,y}q_{k,y}},
\]

\[
D_g(Y)=\frac{\sum_{k,y}q_{k,y}\rho((g_k^Y(y)-g_k^B(y))/s_{k,g})}{\sum_{k,y}q_{k,y}},
\]

\[
D_e(Y)=\frac{\sum_kq_k[\rho((t_k^Y-t_k^B)/s_{k,t})+\rho((b_k^Y-b_k^B)/s_{k,b})]}{\sum_kq_k}.
\]

结构目标为

\[
\mathcal L_{\rm str}=\lambda_cD_c+\lambda_wD_w+\lambda_gD_g+\lambda_eD_e.
\]

形变正则为

\[
\mathcal R(u)=\int_\Omega
\lVert\nabla u\rVert_2^2+lambda_b\lVert\nabla^2u\rVert_2^2\,dp.
\]

为避免折叠，加入正 Jacobian 屏障：

\[
\mathcal L_J(u)=\sum_{p\in\Omega}
\operatorname{ReLU}(\epsilon_J-\det(I+\nabla u(p)))^2.
\]

论文目标优化问题为

\[
u^*=\arg\min_u
\mathcal L_{\rm str}(Y_u)
+\lambda_aD_{\rm app}(Y_u,A)
+\lambda_r\mathcal R(u)
+\lambda_J\mathcal L_J(u)
+\lambda_XE_{\rm raw}(Y_u,X).
\]

其中 \(E_{\rm raw}\) 不是像素相似度，而是在 raw 可支持区域内对边界位置、顺序和端点的非劣化否决项。

### 7.3 硬约束

\[
\lVert u\rVert_\infty\le\delta,
\]

\[
\det(I+\nabla u(p))\ge\epsilon_J>0,
\]

\[
u(p)=0,\quad p\notin\Omega_{\rm writable}
\ \text{or}\ p\in\Omega_{\rm central},
\]

\[
\ell_k^Y(y)<r_k^Y(y)<\ell_{k+1}^Y(y),
\]

\[
g_k^Y(y)\ge g_{\min},\qquad t_k^Y<b_k^Y.
\]

同时要求实际量化后结果满足：

\[
D_j(Q(Y_u))\le D_j(Q(A))+\epsilon_j,
\quad j\in\{c,w,g,e\},
\]

以及 raw 证据非劣化、中央区/背景区逐码值不变、最大位移和拓扑证书。

“单调行映射”只证明对应次序不交叉，不能证明完整二维形变的 Jacobian 为正。只有真正实现并测试上述二维条件后，论文才可使用 topology-preserving 或 diffeomorphic。

### 7.4 当前实现的保守候选搜索

当前代码从若干形变强度中搜索，默认包括 \(0.12,0.16,0.20,0.24\)，全位移上限为 5 px，因此有效最大校正约为 0.6–1.2 px。它已经具备：

- 中心轨迹和上下端点坐标映射；
- 中央高亮块锁定；
- 背景/可写区掩膜；
- 保序匹配；
- 全局相似性、频率和 ridge offset 守护；
- 无安全非零候选时的 exact identity fallback。

但当前候选准入尚未把 width、gap、endpoint、局部风险和 Jacobian 全部作为硬条件。论文实验应把当前版本记作 `MeaGuard-CT/Base`，完成上述升级后记作 `MeaGuard-CT/Full`。

---

## 8. 选择性接受、拒绝与精确回退

### 8.1 可行改进集合

令所有安全证书同时通过的候选集合为 \(\mathcal F\)。进一步要求非 identity 候选相对 identity 有严格结构收益：

\[
\mathcal F^+=\{u\neq0:C_{\rm safe}(u)=1,
\mathcal L_{\rm str}(A)-\mathcal L_{\rm str}(Y_u)\ge\gamma\}.
\]

选择规则为

\[
\widehat u=
\begin{cases}
\arg\max_{u\in\mathcal F^+}
[\Delta_{\rm str}(u)-\lambda_aD_{\rm app}(A,Y_u)-\lambda_r\mathcal R(u)],
&\mathcal F^+\neq\varnothing,\\
0,&\text{otherwise}.
\end{cases}
\]

建议采用 Pareto 或词典序选择，避免不同量纲的指标被一个未经校准的加权和掩盖：

1. 先满足全部硬约束；
2. 再最小化最坏局部计量风险；
3. 再最大化结构改善；
4. 最后最小化位移和外观变化。

### 8.2 精确 identity

identity 分支必须绕过插值和中间量化：

\[
Q(Y)=Q(A)
\]

逐码值成立。建议输出明确状态：

- `CORRECTED`：非零候选通过全部证书且严格改善；
- `ABSTAIN_TOPOLOGY`：结构数量或邻接关系不兼容；
- `ABSTAIN_UNCERTAIN`：关键测量置信度不足；
- `ABSTAIN_NO_GAIN`：无候选严格优于 identity；
- `REJECT_SIZE`：生成候选违反尺寸契约。

选择性预测的论文指标必须同时报告风险与覆盖率，不能只在被系统挑选的成功样本上报告平均值。

---

## 9. 完整算法伪代码

```text
Algorithm 1  MeaGuard-CT / ECAT

Input:
    raw CT X, generated proposal A_tilde, native grid Omega,
    thresholds tau, displacement bound delta

1:  A <- NativeSizeLock(A_tilde, Omega)
2:  if aspect-ratio contract fails:
        return REJECT_SIZE

3:  (B, U_B) <- GeneratorIndependentBlindGuide(X)
4:  Z_B <- ExtractOrderedBoundaryGraph(B, U_B)
5:  Z_X <- ReMeasureRawAtGuideCoordinates(X, Z_B)
6:  q   <- CalibrateConfidence(Z_B, Z_X)
7:  R   <- reliable nodes and edges with q >= q_min

8:  Z_A <- ExtractOrderedBoundaryGraph(A)
9:  (pi, status) <- TopologyAwareMatch(Z_B[R], Z_A)
10: if status is incompatible:
        return A exactly, ABSTAIN_TOPOLOGY

11: Theta <- BuildBoundaryGapEndpointAnchors(Z_B, Z_A, pi, q)
12: Phi <- {identity} union GenerateBoundedDiffeomorphicCandidates(Theta, delta)

13: for phi in Phi:
14:     enforce phi = identity outside writable region and in central lock
15:     Y_phi <- QuantizeActualExportDepth(Interpolate(A, phi))
16:     C_phi <- Audit:
            canvas and pixel provenance
            max displacement and positive Jacobian
            appearance and local residual
            center, width, gap, endpoint, length, pitch
            raw-supported non-worsening
            topology after quantization
17:     feasible(phi) <- all certificates pass AND gain >= gamma

18: if no feasible non-identity candidate:
        return A via exact no-op branch, ABSTAIN_NO_GAIN

19: phi_star <- ParetoBest(feasible candidates)
20: return Y_phi_star, CORRECTED, full audit certificate
```

---

## 10. 预期论文贡献

只有在 `MeaGuard-CT/Full` 和实验闭环完成后，建议主张以下贡献：

1. **职责解耦的 candidate-and-verify 范式**：将生成输出限制为外观 proposal，将结构目标和 raw 证据置于独立通道，避免感知增强直接拥有计量决定权。
2. **不确定性感知的双证据层纹图**：显式表示中心、双边界、宽度、间隙、端点、长度和邻接关系；guide 提议目标，raw 校准置信度并执行 veto。
3. **证据约束外观运输**：以置信度加权、区域受限、位移有界且无折叠的坐标变换校正生成外观，而不写入 raw/guide 像素。
4. **量化感知的选择性安全机制**：在真实导出位深审计局部结构、拓扑和外观，只有严格安全改善才接受，否则逐码值回退 identity。
5. **独立计量真值评测协议**：在跨样本、跨设备和域外数据上，同时评估去噪、计量、幻觉、校准和选择性风险。

不应单独声称为创新的组件：U-Net、adaptive re-visible、Poisson-Gaussian NLL、动态规划匹配、双线性/Lanczos 插值、SSIM、FWHM 或普通形变正则。

建议摘要的核心英文句：

> MeaGuard-CT does not ask a generative restorer to be metrically trustworthy. It treats generation as an appearance proposal and selectively transports it through a raw-validated, guide-defined, topology-constrained deformation, abstaining exactly when no quantized candidate yields certified structural improvement.

---

## 11. 实验设计

### 11.1 两个任务必须分开评估

**Task A：Blind Measurement Guide**

- 输入：raw CT；
- 输出：guide 与测量图；
- 可评价：线性强度、噪声功率谱、边缘响应和尺寸误差；
- 目标：证明盲去噪能提高测量稳定性，而不是只变得平滑。

**Task B：Measurement-Safe Generative Enhancement**

- 输入：raw、固定生成候选和 guide；
- 输出：增强结果与风险证书；
- 可评价：视觉质量、几何误差、拓扑错误、幻觉和拒绝行为；
- 当前 8-bit 外观载体不能支持定量 CT/HU 恢复结论。

### 11.2 数据轨道

需要四条互补数据轨道：

1. **可控仿真**：已知无噪图像、精确层纹几何和投影过程；覆盖不同厚度、间隙、弯曲、缺陷、剂量和噪声类型。
2. **成对实测**：同一工件的低剂量/常规扫描与高剂量、多次平均或长曝光参考。
3. **可溯源几何真值**：标定 phantom、显微截面、micro-CT、CMM 或其他独立计量方式。
4. **现场 OOD**：跨扫描器、材料、批次、工位、姿态、噪声强度和异常构型。

现有 7 张图像只能作为开发和回归集，必须完整排除在盲测集之外。建议以不少于 150 个独立物理样本、至少 3 台扫描设备作为规划起点，最终样本量由预实验效应量与统计功效分析确定，而不是把同一工件的多条层纹当作独立样本。

### 11.3 划分原则

划分层级应为：

```text
scanner -> production batch -> physical specimen -> repeat/dose -> slice -> patch
```

同一物理样本的所有剂量、重复扫描、切片和 patch 必须位于同一数据划分。主结果采用跨样本和跨设备留出；另设 scanner-held-out 与 material-held-out OOD 测试。

### 11.4 噪声与退化

仿真应优先在投影域加入：

- 光子 Poisson 噪声和读出 Gaussian 噪声；
- gain/non-uniformity、坏点和相关探测器噪声；
- ring/stripe、scatter、beam hardening 和 truncation；
- 运动、稀疏角和不同重建核。

同时评估重建域残差的空间相关性，检验图像域全局 Poisson-Gaussian 近似是否成立。

### 11.5 基线

在相同输入信息预算下比较：

- Raw / identity；
- NLM、BM3D、TV/TGV，适用时加入 BM4D；
- 监督式 RED-CNN、DnCNN 和一个现代 transformer；
- Noise2Void、Noise2Self、Self2Self、Neighbor2Neighbor；
- AP-BSN、Blind2Unblind、Blind2Sound、Positive2Negative；
- 有原始投影时加入 Noise2Inverse；
- 至少一个开放且可复现的生成恢复模型；
- 同一生成候选上的 direct generation、size-lock only、无约束 optical-flow/TPS、`MeaGuard-CT/Base`、`MeaGuard-CT/Full` 和 oracle geometry。

若生成器是闭源服务，则主论文必须至少增加一个开放固定生成器；闭源结果只能作为补充实验，并归档候选、模型/服务版本、提示词、随机种子和文件哈希。

### 11.6 指标

**图像质量**

- 线性域 RMSE、PSNR、SSIM；
- LPIPS 或其他感知指标；
- NPS、TTF/MTF、CNR、uniformity 和 task-based detectability \(d'\)。

**几何与计量**

- 物理单位下的厚度 MAE/偏差/重复性；
- 中心线 ASSD、HD95；
- 长度、上下端点、节距、夹层宽度和曲率误差；
- Bland-Altman 一致性与预注册的非劣界限。

**拓扑与幻觉**

- 层纹 count error；
- split、merge、断裂、连通性和邻接图错误；
- 伪结构、遗漏结构、缺陷擦除率；
- 必要时报告 Betti 数或 graph-edit distance。

**不确定性与拒绝**

- AUROC/AUPRC：识别不安全校正；
- AURC：risk-coverage 曲线面积；
- ECE、NLL/CRPS、经验覆盖率；
- unsafe-accept、safe-reject、coverage 和 fallback rate。

所有几何结果必须由独立评价器或物理真值计算，不能用产生约束的同一个 guide 同时证明自己正确。

### 11.7 统计分析

- 以物理样本为主要统计单位，逐样本 macro-average；
- 多层纹/多切片数据使用混合效应模型或 cluster bootstrap；
- 配对比较使用配对置换检验或 Wilcoxon signed-rank；
- 报告效应量和 95% 置信区间；
- 多重比较使用 Holm 校正；
- 非劣界限、接受阈值和主终点在测试集解封前预注册；
- 包含所有失败和拒绝案例，按 intent-to-process 报告，不能只报告成功子集。

### 11.8 人工评价

邀请工业无损检测专家，在盲法、随机顺序和标准化窗宽窗位下评价：

- 边界清洁度与层纹可辨性；
- 厚度/长度测量可操作性；
- 缺陷检测准确性；
- 可疑幻觉；
- 是否允许用于后续自动或人工测量。

人工主观分数不能替代物理计量真值，但可验证视觉质量是否真正具有使用价值。

---

## 12. 消融实验矩阵

### 12.1 Guide 模块

- blind masking 关闭/开启；
- visible branch 与 adaptive re-visible；
- Poisson-Gaussian 项及其局部/全局版本；
- 每一个 coarse geometry loss；
- 生成低频 prior 关闭/开启；
- data projection、edge gate 和 directional candidate search；
- 训练迭代、patch、phase、tile 和随机种子。

### 12.2 测量与置信度

- raw 直接测量 vs 先盲去噪再测量；
- guide only vs raw-guide agreement；
- heuristic confidence vs 独立真值校准；
- 中心线 only vs 双边界 vs 双边界+gap+endpoint；
- 固定置信度 vs 局部位移缩放 vs 局部 identity。

### 12.3 匹配与运输

- greedy vs monotonic DP vs topology-aware graph matching；
- x-only、y-only 与完整 2D；
- 中心控制点 vs 双边界控制点；
- 无约束 TPS/flow vs 平滑正则 vs Jacobian 正性；
- 无保护区 vs 中央锁定 vs 中央+背景锁定；
- 不同位移上限和自动阈值。

### 12.4 审计与拒绝

- 无 guardrail；
- 仅全局 SSIM/ridge；
- 加入 width/endpoint；
- 加入 gap/local ROI/topology/Jacobian；
- 加入 raw veto；
- 无 identity vs identity；
- “通过即选” vs “严格优于 identity 才选”；
- 浮点候选评估 vs 实际导出位深评估。

### 12.5 误差归因上界

以下组合用于判断瓶颈位于哪里：

- 当前 guide + oracle correspondence/warp；
- oracle guide + 当前 correspondence/warp；
- oracle guide + oracle warp；
- 多个生成器/多个随机种子 + 同一测量图；
- 同一生成候选 + 多个 guide 随机种子。

---

## 13. 可证明与可测试的性质

论文可以建立四类命题，但必须有形式化证明和测试共同支撑。

### P1. 原生画布保持

通过尺寸锁定后，所有候选与输出都定义在同一 \(H\times W\) 网格上；后续不发生缩放、裁剪或填充。

### P2. 受保护区域逐码值不变

若受保护区内 \(\phi(p)=p\)，并在输出路径显式拷回 \(A\) 的原始码值，则中央区和 mask 外区域可逐码值相等。测试应覆盖实际 TIFF/PNG 写出与读回。

### P3. 连续域拓扑保持

只有当 \(\phi\) 为双射、连续可逆且 \(\det\nabla\phi>0\) 时，才可声称连续域拓扑保持。还必须单独检查离散采样和量化后是否产生断裂或融合。

### P4. 选择性非劣化

在预定义证书所覆盖的指标和容差内，接受候选满足相对 identity 的严格改善或非劣化；未通过时输出逐码值 identity。该性质不能外推为“对所有未知物理结构绝对正确”。

---

## 14. 当前实现与论文目标差距表

| 能力 | 当前实现 | Paper target |
|---|---|---|
| 原生画布尺寸锁定 | 已实现 | 保留并补充导出测试 |
| 生成图作为唯一外观载体 | 已实现 | 形式化为来源约束 |
| 单图自监督 blind guide | 已实现 | 与生成图默认解耦，适配相关噪声 |
| Raw 同坐标复测 | guide 选择阶段已有 | 加入最终候选 veto |
| 中心轨迹测量与保序匹配 | 已实现 | 属性化结构图匹配 |
| 端点参与纵向映射 | 已实现 | 升级为最终准入约束 |
| Width 测量 | 已实现 | 双边界控制、优化项与硬证书 |
| Gap 测量 | 工具已有，生产 warp 未调用 | 进入目标、匹配和证书 |
| 置信度 | 已记录/栅格化 | 校准并显式控制局部形变/拒绝 |
| 中央区/背景保护 | 已实现 | 保留并做 bit-exact 测试 |
| Jacobian 正性 | 未实现 | 二维无折叠硬约束 |
| 量化后结构审计 | 部分实现 | 覆盖全部局部测量与拓扑 |
| Raw 最终非劣化 | 未实现 | 必须新增 |
| Exact identity fallback | 已实现 | 要求严格收益并输出拒绝原因 |
| 自动 ROI / 跨构型泛化 | 未实现 | 顶会版本需要 |
| 独立物理真值 | 尚缺 | 顶会证据核心 |

---

## 15. 论文结构建议

### 1. Introduction

- 工业 CT 生成增强的视觉收益与计量风险；
- 现有生成恢复缺少显式测量职责隔离；
- 核心思想：appearance proposal、geometry evidence、raw veto、selective transport；
- 四项主贡献。

### 2. Related Work

- 自监督单图去噪与相关噪声问题；
- CT 图像域去噪与投影域自监督；
- 生成式图像恢复及 perception-distortion tradeoff；
- 可微配准、拓扑保持形变、选择性预测与不确定性；
- 工业计量与 hallucination evaluation。

### 3. Method

- 问题定义与职责隔离；
- native-size proposal；
- blind guide 与不确定性；
- measurement graph；
- topology-aware matching；
- ECAT 优化与硬约束；
- quantization-aware audit 与 abstention。

### 4. Experiments

- 数据、独立真值与划分；
- Task A / Task B；
- 基线和实现细节；
- 图像、计量、拓扑、幻觉与风险结果；
- 消融、OOD、失败分析和专家评价。

### 5. Discussion and Limitations

- 只处理重建后 2D 图像；
- 坐标运输不能创造缺失结构；
- 外部生成候选及 8-bit 信息上限；
- guide 失败和 OOD 风险；
- 选择性拒绝的覆盖率代价。

### 6. Conclusion

- 强调“可审计的生成增强”而非“无条件可信生成”。

---

## 16. 主图与主表规划

### Figures

1. **方法总览**：三路职责隔离、结构图、ECAT、证书与 identity 分支。
2. **结构图可视化**：中心、左右边界、端点、gap、置信椭圆和风险图。
3. **几何运输示意**：直接生成、中心线 warp、完整双边界无折叠 warp。
4. **定性结果**：raw、传统去噪、生成候选、Base、Full、GT；显示相同窗宽窗位和放大 ROI。
5. **risk-coverage 曲线**：展示拒绝机制是否有效。
6. **失败案例**：缺层、加层、融合、严重 OOD、系统正确拒绝和错误接受。

### Tables

1. 图像质量主结果；
2. 物理计量与拓扑主结果；
3. hallucination / defect preservation；
4. 不确定性与选择性风险；
5. 完整消融；
6. 跨设备/OOD 泛化、速度与显存。

---

## 17. 实现与投稿路线图

### Phase 0：冻结当前基线

- 固定现有配置、随机种子和 7 张开发图结果；
- 将当前流程命名为 `MeaGuard-CT/Base`；
- 增加逐阶段哈希、尺寸、位深和 identity 回归测试。

### Phase 1：测量图升级

- 实现逐行左右边界、gap、pitch、端点和弧长；
- 基于重复掩膜/扰动获得测量方差；
- 完成 raw 同坐标复测和置信度校准；
- 自动 ROI 与多构型测试。

### Phase 2：ECAT/Full

- 双边界和 gap 控制点；
- 置信度控制的局部位移；
- 二维平滑与 Jacobian 正性；
- 离散量化后拓扑审计；
- 严格优于 identity 的 Pareto 选择；
- raw 最终 veto 与明确 abstention 状态。

### Phase 3：开放生成器与数据

- 选择至少一个可复现的开放生成模型；
- 固定权重、配置和随机种子；
- 建立仿真、成对、物理计量和 OOD 四轨数据；
- 冻结 train/val/test 清单并归档。

### Phase 4：完整实验

- 运行全部基线和多个随机种子；
- 进行统计检验、非劣性分析、risk-coverage 和专家盲评；
- 完成 failure taxonomy 和所有消融；
- 公开容器、配置、权重、候选哈希和逐样本指标。

### Phase 5：英文论文

- 先完成 Method、Protocol 和主图，再根据冻结实验写摘要；
- 摘要、标题和贡献不得先于证据使用 SOTA、guaranteed 或 first；
- 提交前建立 claim-to-evidence checklist，逐句核对。

---

## 18. 明确不能提前使用的表述

在完整实现和实验完成前，不应使用：

- `state-of-the-art` 或 `SOTA CT denoising`；
- `the first`；
- `Blind2Sound implementation/adaptation`；
- `hallucination-free` 或 `eliminates hallucinations`；
- `measurement-safe`、`guaranteed structural fidelity`；
- `physics-informed CT reconstruction`；
- `accurate/calibrated uncertainty`；
- `HU-preserving`、`true 16-bit restoration`；
- `super-resolution` 或 `resolution enhancement`。

当前可安全使用：

- `generator-assisted image-domain enhancement`；
- `single-image self-supervised blind-spot guide fitting`；
- `bounded, monotone post-generation resampling`；
- `geometry-constrained relative to an independently estimated guide`；
- `exact identity fallback`；
- `designed to reduce geometry disagreement and hallucination risk`。

“self-supervised”只修饰 guide estimator，不能修饰整个含外部预训练生成器的系统。

---

## 19. 相关方法定位

必须把当前方法与以下谱系区分清楚：

- [Noise2Void, CVPR 2019](https://openaccess.thecvf.com/content_CVPR_2019/html/Krull_Noise2Void_-_Learning_Denoising_From_Single_Noisy_Images_CVPR_2019_paper.html)：单图 blind-spot/J-invariant 自监督的基础谱系。
- [Blind2Unblind, CVPR 2022](https://openaccess.thecvf.com/content/CVPR2022/html/Wang_Blind2Unblind_Self-Supervised_Image_Denoising_With_Visible_Blind_Spots_CVPR_2022_paper.html)：re-visible loss 恢复中心像素信息。
- [Blind2Sound, ICCV 2025](https://openaccess.thecvf.com/content/ICCV2025/papers/Liu_Blind2Sound_Self-Supervised_Image_Denoising_without_Residual_Noise_ICCV_2025_paper.pdf)：adaptive re-visible 和动态 Poisson-Gaussian 噪声感知。当前 guide 受其思想启发，但训练协议、噪声估计、损失和推理均不等价，不能称为其复现。
- [Noise2Inverse](https://arxiv.org/abs/2001.11801)：通过投影拆分处理逆问题中的相关噪声；当前系统只在重建后图像域工作。
- [ResShift, NeurIPS 2023](https://openreview.net/pdf?id=ZIyAHaLlsn)：现代生成式图像恢复代表之一；当前贡献不在扩散采样，而在生成后的证据约束和选择性验证。
- [Fast Symmetric Diffeomorphic Registration, CVPR 2020](https://openaccess.thecvf.com/content_CVPR_2020/papers/Mok_Fast_Symmetric_Diffeomorphic_Image_Registration_with_Convolutional_Neural_Networks_CVPR_2020_paper.pdf)：无折叠配准和 Jacobian 约束的相关技术基础。
- [Hallucination Index, MICCAI 2024](https://papers.miccai.org/miccai-2024/paper/3513_paper.pdf)：生成式医学图像重建的幻觉评估启发；工业层纹仍需独立定义任务级伪结构和缺陷擦除指标。

当前 guide 的准确关系表述建议为：

> Our guide estimator is inspired by the adaptive re-visible principle, but it is not an implementation of Blind2Sound. It performs instance-specific optimization on a single reconstructed CT image, uses jointly optimized global heteroscedastic variance parameters, and introduces structure-specific regularization and conservative data projection.

---

## 20. 审稿人可能提出的关键问题

1. **约束目标本身来自噪声图，为什么可信？**
   需要独立物理真值、重复测量不确定度、raw agreement 和校准/拒绝实验回答。

2. **生成器已经改变结构，后处理如何恢复？**
   只能运输仍然存在且可对应的结构；缺失、新增或拓扑不兼容时必须拒绝。

3. **为什么不直接使用 blind guide 作为输出？**
   用 Task A/Task B 分离实验，证明 guide 更适合稳定测量，生成候选更适合感知外观，ECAT 在两者之间建立受限契约。

4. **为何不在生成采样过程中加入条件？**
   生成器无关的后验验证适用于黑盒/多生成器；同时可增加 sampling-time conditioning 作为扩展，与 post-generation ECAT 比较。

5. **所谓拓扑保持是否只是 x 方向保序？**
   Base 只能称 monotone；Full 必须实现二维正 Jacobian、邻接约束和量化后拓扑审计。

6. **Poisson-Gaussian 是否适用于重建图像域？**
   需要 NPS/残差相关实验；若不成立，则改用相关/频域噪声模型，并将全局 PG 作为消融。

7. **是否只是特定图片上的规则工程？**
   需要自动 ROI、多构型、跨设备 OOD、开放生成器和独立测试集证明泛化。

8. **为什么全局 SSIM 能证明局部宽度安全？**
   不能；Full 必须采用逐层、逐 ROI 的宽度/gap/endpoint/topology 证书。

9. **拒绝后输出的生成图也可能是错的。**
   正确。identity 只表示没有进一步施加不可证明的几何校正；部署时可增加 `REJECT_FOR_MEASUREMENT` 状态，禁止该样本进入自动计量。

10. **8-bit 候选为何能用于定量 CT？**
    当前不能。必须使用原生高位深/浮点生成路径并验证强度保真，或把论文限定为可视化增强和几何风险控制。

---

## 21. 最低顶会证据门槛

在完整论文把系统称为顶会级方法前，至少需要：

- 多设备、多样本、多材料、多噪声强度和 OOD 数据；
- 与开发图完全隔离的独立测试集；
- 高剂量/重复平均、仿真或外部计量形成的独立真值；
- 同等信息预算下的现代自监督与生成恢复基线；
- 开放固定生成器、权重、配置、提示、种子和候选哈希；
- 宽度、端点、间隙、节距、层数、漏检/幻觉率及置信区间；
- NPS/TTF 等噪声与分辨率指标，而不是只报告 SSIM；
- 完整组件消融、多个随机种子和 OOD 失败分析；
- risk-coverage、unsafe-accept 和 exact fallback 验证；
- 可复现实验容器、数据划分、逐样本指标与失败样例。

满足这些条件后，论文才有资格验证“测量敏感生成恢复”的核心价值；在此之前，应把工作称为 promising prototype 或 engineering baseline。
