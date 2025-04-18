# WESL: Community Extended WGSL

_WESL is an extended version of WebGPU's [WGSL](https://www.w3.org/TR/WGSL/#intro) shading language._

---

WESL is fully compatible. Everything you know from WGSL just works.

WESL adds features:

- **imports** to split shaders into modular, reusable files
- **conditional compiliation** to configure shader variations at compile time or run time
- **shader libraries** on npm and cargo, for community sharing of shader code modules

Linkers combine WESL and WGSL modules together for WebGPU.
<img style="margin:10px 0px -10px 40px" src="https://docs.google.com/drawings/d/e/2PACX-1vRKxcnMB-U-UVcDRO6N6UMJESTodUBRnV6cVrrS_XwJetucnOfYCU9ztk9veXoqLJ7DinBdDnR9EiK-/pub?w=400&amp;h=300">

WESL linkers are available now in both **Rust** and **TypeScript**.
Use them at runtime or at build time.

## WESL Example

<pre>
<b>import</b> package::colors::chartreuse;    <b>// 1. modularize shaders in separate files</b>
<b>import</b> random_wgsl::pcg_2u_3f;         <b>// 2. use shader libraries from npm/cargo</b>

fn random_color(uv: vec2u) -> vec3f {
  var color = pcg_2u_3f(uv);

  <b>@if(DEBUG)</b> color = chartreuse;       <b>// 3. set conditions at runtime or build time</b>

  return color;
}
</pre>

## Who Can Use WESL?

WESL is designed for anyone writing shaders in WebGPU.
It's simple to use in even tiny projects, language and framework agnostic.

WESL is also flexible enough support the needs of more complex frameworks
as well including **Bevy**, **TypeGPU**, and **@timefold/webgpu**.

## Tooling

A suite of convenience tools is on the way, including:

- ✓ **Linkers** in Rust and JavaScript/TypeScript available as libraries or command line tools.
- ✓ **[Bundler Plugins](https://www.npmjs.com/package/wesl-plugin)** for vite, rollup, webpack and other JavaScript/TypeScript bundlers.
- ✓ npm/cargo **Library Packaging Tools**
for npm ([wesl-packager](https://www.npmjs.com/package/wesl-packager))
and crates.io ([wesl-cli](https://crates.io/crates/wesl-cli)).
- a **WESL Language Server** for editor integration
([wgsl-analyzer](https://github.com/wgsl-analyzer/wgsl-analyzer)).
- a **Syntax Highlighter**
for display of code on the web ([tree-sitter-wesl], [TextMate-wesl]).
- a **Documentation Generator** for web documentation from shader code
([wesl_docs](https://github.com/jannik4/wesl_docs)).

## Getting Started

Check out the [Getting Started](Getting-Started) page for installation instructions.
It's very easy! Rust projects can use the [wesl crate](https://crates.io/crates/wesl).
JavaScript/TypeScript projects can use the [wesl package](https://www.npmjs.com/package/wesl) and
[bundler plugins](https://www.npmjs.com/package/wesl-plugin).

Visit the [Code Examples](Code-Examples) for demos of WESL usage.

Try compiling WESL online in the [WESL Playground](https://play.wesl-lang.dev).

For a more detailed explanation of the various extensions, visit the [Specification](https://wesl-lang.dev/spec/README).

See also recent [Presentations](Presentations).

## What's Next for WESL?

You tell us! **reflection**, **generics**, **swizzles**, something else?

Future features are nominated by the community.
Use [github issues to describe ['use case'](https://github.com/wgsl-tooling-wg/wesl-spec/issues?q=is%3Aissue%20state%3Aopen%20label%3A%22use%20case%22)
challenges in current WGSL/WESL that we might fix.
Or if you see an ['enhancement'](https://github.com/wgsl-tooling-wg/wesl-spec/issues?q=is:issue%20state:open%20label:enhancement) idea that you could use, please comment on
that issue.

The current tools also support some
experimental features that we haven't yet tried to firm up for specification, including:
**virtual modules** for custom code generation,
**constant injection** for defining shader constants in rust or typescript,
**@else** conditions, **WESL plugin extensions**, and more.
See the documentation on individual tools
in [Rust](https://docs.rs/wesl/latest/wesl/)
and [JavaScript/TypeScript](https://npmjs.com/wesl/) for details.

## Questions, Remarks, Complaints

WESL is still in the early stages of specification and development, so expect frequent updates. We welcome any feedback! The best way to reach us is by opening a [GitHub Issue](https://github.com/wgsl-tooling-wg/wesl-spec/issues).

Join our [Discord Server](https://discord.gg/5UhkaSu4dt) to get involved or stay up to date with WESL's development. We are always open to new contributors.

[TextMate-wesl]: https://github.com/wgsl-tooling-wg/wesl-spec/issues/92
[tree-sitter-wesl]: https://github.com/wgsl-tooling-wg/tree-sitter-wesl