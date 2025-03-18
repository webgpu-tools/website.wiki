WESL is designed to work with both **Rust** and **JavaScript**. We have two distinct implementations for these languages, [wesl-rs][2] and [wesl-js][1].

Wesl can be operated in a few different ways:
* Using the standalone Command-Line tool to generate WGSL files.
* At build-time, using a [Vite Plugin][3] (JavaScript) or a [Build Script][4] (Rust).
* At run-time, using the linker libraries.

[wesl-js][1] documentation: https://github.com/wgsl-tooling-wg/wesl-js?tab=readme-ov-file#wesl

# Using `wesl-js` with a plugin
* Add the [wesl-js][1] dependencies
  ```sh
  npm install wesl
  npm install -D wesl-plugin
  ```
* Add the plugin to `vite.config.ts` 
  ```ts
  import weslPlugin from "wesl-plugin/vite";
  import { linkBuildExtension } from "wesl-plugin";

  export default {
    plugins: [ 
      weslPlugin({ extensions: [linkBuildExtension] }) 
    ],
  };
  ```

* Place your shader in `shaders/main.wesl`.
* Paste this code to use your shader:
  ```rs
  import mainWesl from "../shaders/main.wesl?link";

  const linked = await link({ ...mainWesl });
  const shader = linked.createShaderModule(device, {});
  ```

# Using `wesl-js` at run-time
* Add [wesl-js][1] dependency: `npm install wesl`
* Place your shader in `shaders/main.wesl`.
* Paste this code to use your shader:
  ```js
  import { link } from "wesl";

  // fetch the wesl code, this depends on your target platform

  const shaderCode = await link({
    weslSrc: {
      "main.wesl": mainWeslString,
    },
  });

  const shader = shaderCode.createShaderModule(device, {});
  ```

# Using the standalone CLI

[Check out the CLI documentation](https://github.com/wgsl-tooling-wg/wesl-js/tree/main/tools/packages/wesl-link)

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
