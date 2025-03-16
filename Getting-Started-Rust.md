WESL is designed to work with both **JavaScript** and **Rust**. We have two distinct implementations for these languages, [wesl-js][1] and [wesl-rs][2].

Wesl can be operated in a few different ways:
* Using the standalone Command-Line tool to generate WGSL files.
* At build-time, using a [Vite Plugin][3] (JavaScript) or a [Build Script][4] (Rust).
* At run-time, using the linker libraries.

[wesl-rs][2] documentation: https://docs.rs/wesl/

# Using the standalone CLI

* Install the CLI: `cargo install --git https://github.com/wgsl-tooling-wg/wesl-rs wesl-cli`
* Compile a shader: `wesl compile <path/to/shader.wesl>`
* Type `wesl --help` or visit the crate documentation (coming soon) for more configuration options.

# Using `wesl-rs` at compile-time
* Add [wesl-rs][2] to your build-dependencies: `cargo add --git https://github.com/wgsl-tooling-wg/wesl-rs --build wesl`
* Create the file `build.rs` right next to your `Cargo.toml`.
* Paste this content:
  ```rs
  fn main() {
      wesl::Wesl::new_spec_compliant("src/shaders").build_artefact("main.wesl", "my_shader");
  }
  ```
* Place your shader in `src/shaders/main.wesl`.
* Paste this code where you want to access your shader string in Rust code:
  ```rs
  use wesl::include_wesl;
  const shader_string = include_wesl!("my_shader");
  ```

# Using `wesl-rs` at run-time
* Add [wesl-rs][2] to your dependencies: `cargo add --git https://github.com/wgsl-tooling-wg/wesl-rs wesl`
* Place your shader in `src/shaders/main.wesl`.
* Paste this code where you want to access your shader string in Rust code:
  ```rs
  let shader_string = Wesl::new_spec_compliant("src/shaders")
      .compile("main.wesl")
      .inspect_err(|e| eprintln!("WESL error: {e}")) // pretty errors with `display()`
      .unwrap()
      .to_string();
  ```

# Next Steps

Visit the [Authoring Shaders](Authoring-Shaders) page to learn how to write your first WESL shaders.

Visit the [Reference](Reference) page for the complete documentation of WESL Extensions.


[1]: https://github.com/wgsl-tooling-wg/wesl-js
[2]: https://github.com/wgsl-tooling-wg/wesl-rs
[3]: https://vite.dev/guide/using-plugins.html
[4]: https://doc.rust-lang.org/cargo/reference/build-scripts.html
[5]: https://bevyengine.org/
[6]: https://www.npmjs.com/
[7]: https://crates.io/
