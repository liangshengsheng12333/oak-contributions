# 《Oak 二维图像坐标映射与波形图 X 列包络算法》—— 课堂精要与核心沉淀笔记

- **所属模块**：Oak Video Editor (openKylin SIG 163) · `crates/oak-app`（`widgets/scopes/math.rs`、`oakui/scopes.rs`、`widgets/scopes/mod.rs`、`panels/program_viewer.rs`）
- **对应任务**：Issue #82 & Pull Request #93（已合入）
- **归档定位**：408 计算机核心基础（二维数组行主序内存布局、CPU Cache 空间局部性、整数防溢出比例映射）与跨层 Trait 接口演进实战
- **学习者**：@liangshengsheng12333

---

## 一、 场景直觉：为什么原版波形图把“横竖”搞反了？

在视频后期调色中，**亮度波形图（Luma Waveform）** 是一台“水平位置照妖镜”：
* **横轴（X 轴）** 严格对应**画面的从左到右**；
* **纵轴（Y 轴）** 代表**亮度高低（0.0 纯黑 $\rightarrow$ 1.0 纯白）**。
* 因此，画面里左边有一盏聚光灯，波形图的左边就应该拔高；如果画面是**上半纯黑、下半纯白**，那么从左到右**每一列**既有天上的黑、又有地上的白，所以每一列的包络都应该是 `(0.0, 1.0)`！

### 原版代码的认知盲区（1D 降维灾难）
在内存中，一张 $W \times H$ 的二维图像并不是按“矩阵方块”存放的，而是拍平成了一维长条数组 `samples: &[f32]`（**行主序 Row-Major**：先把第 0 行的所有像素排完，再排第 1 行……）。

原版 `waveform_envelope(samples, columns)` 只拿到了这根一维长条，却不知道图像的宽 `width` 和高 `height`。于是它直接把整根长条平均切成了 128 截：
* **第 0 截**：其实是画面**最上面几整行**（从最左到最右全混在一起）；
* **第 127 截**：其实是画面**最下面几整行**。

结果就闹出了“张冠李戴”的笑话：
* **上黑下白图**：波形图左半边全黑 `(0, 0)`，右半边全白 `(1, 1)`——把垂直方向当成了水平方向；
* **左黑右白图**：因为每一整行都一半黑一半白，切出来的每一截都同时包含黑和白，所有列全变成 `(0, 1)`，彻底看不出左右明暗分布！

---

## 二、 408 底层核心理论：二维行主序、比例映射与 Cache 局部性

### 1. 二维坐标到一维数组的映射（408 数据结构经典公式）
对于宽为 $W$、高为 $H$ 的行主序二维图像，坐标 $(x, y)$（其中 $0 \le x < W$，$0 \le y < H$）在一维数组中的下标是：
$$\text{index}(x, y) = y \times W + x$$

要正确算出第 `column` 个输出列（共 `columns` 列，通常为 128）的亮度包络，我们需要做两件事：
1. 算出该输出列对应图像水平方向上的哪几列像素：$x \in [x_{\text{start}}, x_{\text{end}})$；
2. 跨越**所有垂直行** $y \in [0, H)$，汇总这些 $x$ 位置上的最小亮度与最大亮度。

### 2. 比例区间划分与 `u128` 防溢出技巧
如何把任意图像宽度 `width` 均匀划分到 `columns` 个输出列中？最直观的公式是：
$$x_{\text{start}} = \left\lfloor \frac{\text{column} \times \text{width}}{\text{columns}} \right\rfloor, \quad x_{\text{end}} = \left\lfloor \frac{(\text{column} + 1) \times \text{width}}{\text{columns}} \right\rfloor$$

但在工业级 Rust 代码中，直接用 `usize` 做 `column * width` 存在两个隐藏风险：
1. **乘法溢出**：如果外部传入极大的 `width` 或 `columns`，`usize` 乘法可能溢出 Panic（Debug）或回绕（Release）。使用 `u128` 临时提升位宽再强转回 `usize`，彻底杜绝整数溢出！
2. **窄图空区间（`width < columns`）**：假如图像只有 `width = 2` 个像素宽，而示波器要画 `columns = 4` 列，按照整除公式第 0 列算出来 `[0, 0)`（空区间！）。
   * **修复方案**：`.max(x_start + 1).min(width)`。
   * 这样 `column = 0, 1` 都会稳稳命中第 `0` 列像素，`column = 2, 3` 会命中第 `1` 列像素，既不越界也不丢失采样，实现**最近邻重复扩展**。

### 3. 为什么是“外层按行扫描，内层遍历列区间”（Cache 友好性）？
理论上写两层循环有两种顺序：
* **写法 A（列优先，Cache 不友好）**：外层循环 `column`，内层循环每行 `y` 去跳着读取 `samples[y * width + x]`。由于每次跳跃跨度是一整行（例如 4K 画面跨度 3840 个 `f32` = 15 KB），会频繁触发 **CPU Cache Miss**！
* **写法 B（行优先，本 PR 采用）**：先预计算好 `ranges: Vec<(usize, usize)>`，然后外层用 `samples.chunks(width).take(height)` **从头到尾顺序流式读取内存**，内层顺着这一行把对应区间喂给 `acc[column]`。内存访问完全连续，完美命中 CPU 缓存行预取机制！

---

## 三、 核心代码逐行解剖与【闭环复盘】

### 1. 纯数学层：`waveform_envelope`（`widgets/scopes/math.rs`）

#### 函数签名与入口防御
```rust
pub fn waveform_envelope(
    samples: &[f32],
    width: usize,
    height: usize,
    columns: usize,
) -> Vec<(f32, f32)> {
    let mut out = vec![(0.0f32, 0.0f32); columns.max(1)];
    if columns == 0 || width == 0 || height == 0 || samples.is_empty() {
        return out;
    }
```
* **【入口防御语义】**：只要列数为 0、图像宽高任一为 0、或样本为空，立即返回全 `(0.0, 0.0)` 的安全切片；其中 `columns == 0` 时保留至少 1 个槽位 `[(0.0, 0.0)]` 作为渲染器安全兜底。

#### 预计算列区间与逐行累积
```rust
    let ranges: Vec<(usize, usize)> = (0..columns)
        .map(|column| {
            let x_start = ((column as u128 * width as u128) / columns as u128) as usize;
            let x_end = (((column as u128 + 1) * width as u128) / columns as u128)
                .max(x_start as u128 + 1)
                .min(width as u128) as usize;
            (x_start, x_end)
        })
        .collect();

    let mut acc = vec![(f32::MAX, f32::MIN, false); columns];
    for row in samples.chunks(width).take(height) {
        for (column, &(x_start, x_end)) in ranges.iter().enumerate() {
            let row_end = x_end.min(row.len());
            if x_start >= row_end {
                continue;
            }
            let (min, max, has_finite) = &mut acc[column];
            for &sample in &row[x_start..row_end] {
                if sample.is_finite() {
                    *min = min.min(sample);
                    *max = max.max(sample);
                    *has_finite = true;
                }
            }
        }
    }
```
* **三重边界守卫**：
  1. `take(height)`：即使 `samples` 比 `width * height` 多出尾随脏数据，也只读前 `height` 行；
  2. `let row_end = x_end.min(row.len())` + `if x_start >= row_end { continue; }`：即使遇到被截断的短缓冲区（最后一行不够 `width` 字节），也绝不数组越界 Panic；
  3. `sample.is_finite()` + `has_finite`：无缝衔接 Issue #83 的 IEEE 754 非有限数防御，绝不让 `NaN`/`±Inf` 或反转极值 `(f32::MAX, f32::MIN)` 泄漏给渲染层。

* **【合拢复盘】**：
  “先把每个输出列对应的图像 X 像素区间算好，再按行顺序扫过整张画面，把每一行对应 X 区间里的有效有限像素统计到各自列的 `(min, max)` 累加器中；最后只把真正遇到过有效像素的列写回结果，其余列安全保留 `(0.0, 0.0)`。”

---

### 2. 跨层接口贯通：从引擎数据到 UI 面板（4 个关联文件）

本 Issue 不只是改一个纯函数，而是一次典型的**自底向上跨层接口演进**：

| 层级 | 文件路径 | 关键改动 | 职责说明 |
| :--- | :--- | :--- | :--- |
| **分析采集层** | `oakui/scopes.rs` | `ScopeData` 新增 `width: u32`、`height: u32`，并在 `analyze_f32_rgba` / `analyze_bgra8` 中填充 | 在把 RGBA/BGRA 画面转成 `luma`/`chroma` 时记录下真实帧分辨率 |
| **数据契约层** | `widgets/scopes/mod.rs` | `LumaDataSource` Trait 新增 `fn luma_dimensions(&self) -> (usize, usize)` | 解耦 UI 组件与具体数据源，让 `Waveform::envelope` 能拿到宽高 |
| **面板状态层** | `panels/program_viewer.rs` | `ScopeState` 保存 `width`/`height` 并实现 `luma_dimensions()` | 当播放帧切换时，把 `ScopeData` 的尺寸同步给面板实体 |
| **测试验证层** | `panels/program_viewer/tests.rs` | 断言 `state.width == SYNTH_FRAME_WIDTH`、`state.height == SYNTH_FRAME_HEIGHT` | 防止未来重构时尺寸字段漏传或传反 |

> **工程启示**：在修改 Trait 接口（如 `LumaDataSource`）时，不需要靠肉眼全局搜索所有实现——直接改完 Trait 签名后，Rust 编译器的类型检查会精确标出所有缺失实现与调用点（如 `ScopeState` 与测试里的 `MockLuma`），做到“编译器驱动重构”。

---

## 四、 表驱动测试（Table-Driven Tests）工程实践

面对多维组合、边界繁多的算法（不同宽高、能否整除、极小图、空帧、短缓冲），如果每个场景都复制粘贴一个 `#[test]` 函数，会导致测试代码臃肿且难以扩展。

本次 PR 采用 Rust / Go 社区推崇的 **表驱动测试（Table-Driven Tests）**：
```rust
struct Case {
    name: &'static str,
    width: usize,
    height: usize,
    columns: usize,
    samples: Vec<f32>,
    expected: Vec<(f32, f32)>,
}
```
将 **10 组场景**集中收拢进一个 `cases` 数组中统一驱动断言，失败时打印具体的 `case.name` 与 `column` 编号。

覆盖的 10 组核心测试矩阵：
1. **上黑下白**（`4x2`, `columns=4`）：验证所有列均为 `(0.0, 1.0)`；
2. **左黑右白**（`4x2`, `columns=2`）：验证左列 `(0.0, 0.0)`、右列 `(1.0, 1.0)` 保持独立；
3. **逐列纵向梯度**（`3x2`, `columns=3`）：验证每列独立聚合上下两行；
4. **不可整除宽度**（`5x2`, `columns=2`）：验证 `[0..2)` 与 `[2..5)` 分区无遗漏；
5. **宽度小于输出列数**（`2x2`, `columns=4`）：验证最近邻 X 列重复映射；
6. **1×1 极小图**（`1x1`, `columns=3`）：验证安全扩展；
7. **空样本帧**（`samples = []`）：验证全 `(0.0, 0.0)` 回退；
8. **零输出列数**（`columns = 0`）：验证单槽兜底 `[(0.0, 0.0)]`；
9. **零宽高退化**（`width = 0`）：验证全 `(0.0, 0.0)` 回退；
10. **截断短缓冲区**（`4x2` 仅传 5 个样本）：验证不 Panic 并安全聚合已存在的像素。

### 分层轻量验证策略
在无全套 C++ / FFmpeg 构建缓存的环境下，同样坚持“先局部秒级验证，再全量规范检查”：
1. `rustc --edition 2024 --test crates\oak-app\src\widgets\scopes\math.rs` $\rightarrow$ **10/10 passed in 0.00s**；
2. `rustc --edition 2024 --test` 独立验证 `oakui/scopes.rs` $\rightarrow$ **总计 15/15 全部通过**；
3. `rustfmt --edition 2024 --check` 与 `python tooling/check_sdk_consumers.py` 全部通过；
4. 推送至个人 Fork 后提交 [PR #93](https://github.com/OakVideoEditorCommunity/oak/pull/93)，通过上游 Ubuntu / macOS / Windows 全平台 CI 并正式合入 `main`。

---

## 五、 从 #83 到 #82 的技术演进串联

1. **#83（点防御）**：守住单个数值的合法性（`NaN` / `±Inf` 不能穿透 `.clamp()`）。
2. **#82（面映射）**：修正二维图像到一维示波器包络的空间映射（按图像 X 列纵向聚合，并兼顾 Cache 局部性与跨层尺寸传递）。
3. **下一站 #81（性能优化）**：`LumaDataSource` / `ChromaDataSource` 每次绘制都会 `.clone()` 整帧采样数组，下一步可将返回类型改为借用切片或共享 `Arc` 缓冲，消除 4K 帧绘制路径上的全帧拷贝开销。
