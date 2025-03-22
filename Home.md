# WESL: Community Extended WGSL

WESL extends WebGPU's WGSL shading language.

WESL features are nominated by the community.
The first features are available for you to use.
currently: imports, libraries and conditional compilation.

```rs
import super::util::transform;  // modularize your shader into separate files
import random_wgsl::pcg_2u_3f;  // import shader libraries from npm/cargo

fn myApp() {
  @if(USE)
}
```


## Easy to use

WESL is fully WGSL compatible. WESL just adds a few things you probably want. (WESL is a superset language).

* Install the package and See G

* A superset of WGSL, the WebGPU Shading Language, that allows developers to **compose shader modules** with features like **imports**,  and **conditional compilation**.
* A compiler that converts WESL files into valid WGSL code for use with WebGPU.
* A suite of convenience tools, including a **Language Server** and a **Syntax Highlighter**. (Coming soon)

## Who is it for?

WESL is designed for anyone writing shaders in WGSL. It is language- and framework-agnostic, with implementations available for **Rust** and **TypeScript**. It is designed to inter-operate with frameworks such as **Bevy**, **Use.GPU**, **TypeGPU**.

## How to use it?

Check out the [Getting Started](Getting-Started) page for installation instructions and an introduction to the language extensions. (Coming soon)

Visit the [Code Examples](Code-Examples) for demos of WESL usage. (Coming soon)

Try WESL online in the [WESL Playground](https://play.wesl-lang.dev)

For a more detailed explanation of the various extensions, visit the [Reference](Reference) page. (Coming soon)

## Questions, Remarks, Complaints

WESL is still in the early stages of specification and development, so expect frequent updates. We welcome any feedback! The best way to reach us is by opening a [GitHub Issue](https://github.com/wgsl-tooling-wg/wesl-spec/issues).

You can also join our [Discord Server](https://discord.gg/5UhkaSu4dt) to get involved or stay up to date with WESL's development. We are always open to new contributors.