+++
title = "形式化证明在工程中的使用——一种 Rust 语言示例"
description = "最近在AI的加持下，各种百年难题被逐个攻破。凑个热闹，看下形式化证明可以如何在工程中使用及其解决的问题。"
date = "2026-12-04T17:10:40+08:00"

[taxonomies]
categories = ["技术栈"]
tags = ["稳定性","大模型实践","形式化证明"]
+++

随着黎曼猜想、哥德巴赫猜想在 AI 的加持下均取得极大的进展，「形式化证明」一词开始走入人们的视野中。形式化证明是用数学的思想，采用程序来
对给定的命题进行证明的过程[^1]。近些形式化证明正在数学领域发挥着越来越重要的作用，俨然是数学领域的 Matlab 了。

把目光放回到工程领域，形式化证明也有实践，并且取得有长足的进展。比如，笔者近些年主要使用的 Rust 语言就存在 [kani](https://github.com/model-checking/kani) 以及 [verus](https://github.com/verus-lang/verus) 工具可以使用。笔者最近将 kani 运用在了项目中，这里做下总结。

## 如何使用 kani 进行证明

kani 的使用非常简单。如下是一段 kani 的示例，贴一下便于有个直观的理解。可以看到，kani 的证明过程是非常的工程化的，即使是类似笔者这样对形式化证明不了的的人，也基本能够做到“望文生义”，理解证明过程。

``` rust
// 现有的外部代码（完全不需要做任何修改）
pub mod legacy {
    pub const MAX_LIMIT: u32 = 100;

    pub fn compute_bonus(base: u32) -> u32 {
        if base > MAX_LIMIT {
            MAX_LIMIT
        } else {
            base + 10
        }
    }
}

// Kani 验证模块（非侵入式）
#[cfg(kani)]
mod kani_proofs {
    // 直接导入外部定义的常量和函数
    use super::legacy::{compute_bonus, MAX_LIMIT};

    #[kani::proof]
    fn verify_external_compute_bonus() {
        // 生成任意 u32 输入
        let input: u32 = kani::any();

        // 直接调用外部函数
        let output = compute_bonus(input);

        // 直接使用外部常量进行断言
        assert!(output <= MAX_LIMIT + 10);

        if input <= MAX_LIMIT {
            assert!(output > input);
        }
    }
}
```

作为对比，将上述的证明使用 Lean 4 表述下，则要陌生很多。

``` Lean 4
-- 1. 外部（前置）已定义的常量与函数
-- 这里使用自然数 Nat（或定宽整数 UInt32，为了直观展示算术推导，先用 Nat，文末附 UInt32 说明）
def MAX_LIMIT : Nat := 100

def compute_bonus (base : Nat) : Nat :=
  if base > MAX_LIMIT then
    MAX_LIMIT
  else
    base + 10

-- ==========================================
-- 2. 形式化证明部分（对应 Kani 的 assert 和 Verus 的 ensures）
-- ==========================================

-- 定理 1：证明无论输入什么值，返回值永远 <= MAX_LIMIT + 10
theorem bonus_upper_bound (x : Nat) : compute_bonus x ≤ MAX_LIMIT + 10 := by
  -- 展开函数和常量的定义
  unfold compute_bonus MAX_LIMIT
  -- 针对 if-else 条件进行分类讨论 (h : x > 100 或 h : ¬ x > 100)
  split
  · -- 分支 1: x > 100，此时结果为 100，目标变为证明 100 ≤ 100 + 10
    omega -- Lean 4 内置的线性算术自动求解器，一键证毕
  · -- 分支 2: ¬ (x > 100)，即 x ≤ 100，目标变为证明 x + 10 ≤ 100 + 10
    omega

-- 定理 2：证明如果输入 <= MAX_LIMIT，结果一定严格大于输入
theorem bonus_strictly_greater (x : Nat) (h : x ≤ MAX_LIMIT) : compute_bonus x > x := by
  unfold compute_bonus MAX_LIMIT at *
  split
  · -- 分支 1: x > 100，这与前提 h : x ≤ 100 矛盾
    omega -- omega 自动发现前提矛盾并完成证明
  · -- 分支 2: x ≤ 100，此时结果为 x + 10，目标变为证明 x + 10 > x
    omega

```

## 可以解决什么问题

首先，这难免是一个手里有了锤子，看什么都要砸两下的实践。但是在 AI 时代，这样砸两下还是很有意思的。抛开实现的复杂度问题（这些在 AI 时代都不再是决定性因素了），首先 kani 的使用并不会给工程带来任何运行时的性能损耗——这就意味着 kani 的引入对于工程来说是没有任何成本的。其次，就笔者的实践来看，工程领域有两个比较头疼的问题：内存管理及策略的维护。内存管理比较好理解，每个系统在进行迭代时，往往最终都面临着开发效率与运行性能之间的取舍，这里的取舍中很重要的一部分就是内存管理的问题。比如，很多系统的 Alpha 版本会使用 Python 来做快速的迭代，但是后期都要考虑调整为 Golang 或者 C++、Rust。策略维护则一般不会直接被感知到，但是仔细想想也是可以理解的。尽管算法被人为的从工程里剥离开了，但是工程里还是需要很多的状态管理的，这包括：Response 状态码的映射、内部状态机的轮转、记录/文档生命周期的判断。凡此种种，工程毕竟是由 IF/ELSE 种种判断条件来驱动的，这些策略都是不可避免的。笔者的项目中采用 Rust 语言，这就意味着项目里基本不会存在 Segment Fault，也不会存在 Dangling Pointer 之类的 panic（尽管仍可能存在内存泄漏），但是对于策略的管理和判断是束手无策的——这正是期望使用形式化证明来补齐的一个内容。

引入的原因也比较好理解。对一些完全的策略判断、状态轮转的过程添加更加完备的检查。这些检查如果通过单测来覆盖的话，涉及到的用例空间会特别大：单测往往是构造边界条件，通过一个或多个测试参数的输入，来说明在边界条件下代码是安全的，但是很难说明所有的条件下都是安全的——而证明所有的场景下，「命题」是成立的正是形式化证明的强项。将验证的思路从构造边界条件、用单测来说明特例转变到构造「命题」、用证明来说明命题的成立，这是非常关键的。正如面对内存回收，从 C/C++ 的手动释放（也有智能指针了）到 Python/Java/Go 的垃圾回收，其主要的思路还是“找到没人使用的内存，然后回收”，而 Rust 语言的思路则是“内存没有所有者时就会被回收”——笔者认为这里的内存回收思路的转变和使用形式化证明而非单测进行证明有异曲同工之妙。

那么，kani 可以如何被引入到工程中？或者说，哪部分应当使用形式化证明来做一个加固，哪部分一定不能变更？

这就体现出 kani 的优点了，kani 可以在`#[kani::proof]`宏直接引用外部的函数、定义，然后展开证明。对比来看，verus 则需要在`verus!`宏中做一些规范性声明，这就意味着，同时还需要维护 verus 工程中需要保证规范性声明和实际使用的值是相同的，这即使对于 AI 来说，也要添加很多的工作量。对此，笔者的实践是，可以在策略模块中，直接引入`proof.rs`，并且在其中使用 kani 进行证明。添加的 kani 的证明是不会编译到最终的编译产物的，通过`cargo kani`来触发证明的运行——就像`cargo test`一样。此外，结合笔者的实践来看，适合形式化证明覆盖的场景如下：
- 契约性。需要强校验的状态、过程，需要使用形式化证明来强制确保状态按照预期实现。这是比注释更严格、比单测覆盖更全面的手段。
- 多副本性。目标的策略/状态流转，在多个模块、地方均会调用，如果出错影响面较广。
- 工程满足。工程中的很多处理毕竟是不适合使用形式化证明来处理的，比如文件读取、数据库读写等。使用形式化证明覆盖的应当是较为直接的策略判断。

最后，下述为 verus 的证明过程。对比 kani 来看，是需要引入额外的工作量的。从工程变更来看，kani 引入的变更工作量要小些。

```
use vstd::prelude::*;

// 1. 现有的外部普通 Rust 代码（不在 verus! 宏内部）
pub mod legacy {
    pub const MAX_LIMIT: u32 = 100;

    pub fn compute_bonus(base: u32) -> u32 {
        if base > MAX_LIMIT {
            MAX_LIMIT
        } else {
            base + 10
        }
    }
}

// 2. Verus 验证代码
verus! {

// 【关键步骤 A】引入外部常量，并赋予其 spec（规范）层面的值
pub assume_specification[ legacy::MAX_LIMIT ] () -> (res: u32)
    ensures res == 100;

// 【关键步骤 B】为外部已存在的函数补写规范契约（信任边界）
// 注意：Verus 不会去检查 legacy::compute_bonus 的函数体，而是直接信任你写的 ensures！
pub assume_specification[ legacy::compute_bonus ] (base: u32) -> (res: u32)
    ensures
        base > 100 ==> res == 100,
        base <= 100 ==> res == base + 10,
;

// 3. 在我们自己的验证函数中，现在可以安全地调用外部函数和常量了
fn verify_using_external(x: u32) -> (result: u32)
    ensures
        result <= legacy::MAX_LIMIT + 10,
        x <= legacy::MAX_LIMIT ==> result > x,
{
    // 调用外部函数
    let res = legacy::compute_bonus(x);
    res
}

} // verus!

fn main() {}

```

以上，周末愉快～

---
[^1]: 具体还是参照 [百度百科/形式化证明](https://baike.baidu.com/item/%E5%BD%A2%E5%BC%8F%E5%8C%96%E8%AF%81%E6%98%8E/69839525) 来理解吧，有条件的话，可以通过 [wiki/Lean](https://zh.wikipedia.org/wiki/Lean) 直观的看下其中的过程。如果读者对其感兴趣，可以通过 [Lean 4](https://lean-lang.org/) 语言来实践下。
