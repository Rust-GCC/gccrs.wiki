## Targeted Language Version

Rust currently lacks a full language specification. The Sealed Rust project by Ferrous Systems (https://ferrous-systems.com/blog/sealed-rust-the-pitch/) is the first step in that direction. If Rust-GCC can help with that, we're happy to work together and move the formal specification forward.

Until this happens, rustc and The [Rust Reference](https://doc.rust-lang.org/stable/reference/) will be used as the Rust-GCC development specification.

## What is the Plan for inconsistencies in behaviour

If GCC Rust interprets a program differently from rustc, this is considered a bug (at this stage of the project). Once Rust-GCC can compile and verify all Rust programs, this can also help figure out inconsistencies in the specification of features in the language.

## Why was adding GCC backend for rustc -- rejected?

GCC could have been added to rustc as a new backend akin to cranelift using the [GCC's new JIT interface](https://gcc.gnu.org/onlinedocs/jit/). Adding GCC just as a backend to rustc would still keep it external to GCC and the GCC community. LLVM and GCC coexisting showed that those are culturally different groups. Adding a front end to GCC rather than a backend to rustc, we hope to get a second community invested in Rust, instead of putting more burden on the already significant Rust community.

## Why not write the front-end in Rust using the existing compiler?

The front-end could have leveraged the existing Rust code base and wrote bindings back to GIMPLE. Rustc MIR is currently unstable, which leaves a question to the level of stability in lowering MIR to GIMPLE with successive releases of both GCC and Rust. Nevermind a difficult bootstrapping problem in terms of the version of rustc supported for each release of GCC and regression testing of the GCC maintainers' front-end.

## Why not use mrustc

This project aims to compile older versions of the rustc compiler code as a bootstrap process. This would make GCC only support what mrustc supports. It takes advantage of C++14 features and extensive RTTI use; both are not allowed in GCC code.

Even if exceptions were made for these its HIR and MIR implementations are still unstable, making a GCC front-end difficult to maintain in short and medium-term.

## Re-implementing, a front-end from scratch, is a daunting project

We are aware of this and believe now is the best time to implement alternative compilers since the focus on Rust's language stability.

Moreover hope that with the announcement from [Open Source Security, inc](https://opensrcsec.com/open_source_security_announces_rust_gcc_funding) and [Embecosm hiring Philip Herron](https://www.embecosm.com/2021/01/12/gcc-rust-how-it-can-be-achieved/) for one year to bootstrap the project will get the compiler's core and attract further resourcing.

### Mitigation for Borrow Checking

We aim to leverage https://github.com/rust-lang/polonius as a GCC plugin to avoid copyright assignment. Borrow checking is not required to produce code as its a compiler that naturally occurs through the design of the language.

### Mitigation for Standard Lib

There is no plan to implement the Rust standard library from scratch, but we will reuse the existing standard library akin to GCCGO usage of libgo. We can leverage the existing test suite from Rust to find gaps and inconsistencies in implementation.

##  Benefits

**Mixing Rust and C/C++ and CFI**

The recent announcement of Rust being allowed into the [Linux Kernel codebase](https://lwn.net/Articles/829858/) an interesting security implication has been highlighted by [Open Source Security, inc](https://opensrcsec.com/open_source_security_announces_rust_gcc_funding). When code is compiled and uses Link Time Optimization GCC emits GIMPLE directly into a section of each object file, and LLVM does something similar but uses its own bytecode. In the case of mixing Rust compiler code and GCC built code in the Linux kernel, this will mean compilers will be unable to perform a full link-time optimization pass over all of the compiled code leading to absent CFI (control flow integrity).

If Rust is available in the GNU toolchain, releases can be built on the Linux kernel for example with CFI using LLVM or GCC.

References: 

* https://msrc-blog.microsoft.com/2020/08/17/control-flow-guard-for-clang-llvm-and-rust/
* https://www.cs.ucy.ac.cy/~eliasathan/papers/tops20.pdf

**GCC Plugins**

Existing GCC plugins such as those in the Linux Kernel project should be reusable since they target GIMPLE in the middle-end.

**Rustc - Bootstrapping**

It could be possible to bootstrap the official rustc compiler using GCC Rust.

**Backend Support**

LLVM is missing some backends that GCC can provide the gaps for in embedded development.

