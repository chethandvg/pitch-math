# Pitch math: WebAssembly bindings

WebAssembly build of [pitch-math](https://github.com/chethandvg/pitch-math) for browsers and Node. Function names and argument order match the Rust crate. `midi_to_hz`, `midi_to_hz_with_reference`, `hz_to_midi`, `cents` and `nearest_note` call `exp2` or `log2` and can differ from the native build in the last bit, because WebAssembly has its own math library; the other functions are exact and match it bit for bit. Both reproduce the shared golden vectors in CI within their tolerances.

The whole-number arguments of `note_name`, `octave_transpose`, `harmonic` and `is_octave_harmonic` are JavaScript numbers that must be whole numbers of at least -2^63 and less than 2^63, which reach the Rust core exactly. The largest is 2^63 - 1024, the last JavaScript number below 2^63, so `2 ** 63 - 1`, which rounds to 2^63, is rejected. A fraction, NaN, an infinity or a number outside that range throws an `Error` instead of being truncated or wrapped. As for any numeric argument, JavaScript first converts a value that is not a number: `null`, `""` and `[]` become 0, `true` becomes 1 and `"69"` becomes 69, while `undefined` becomes NaN and throws, and a `BigInt` throws a `TypeError`.

```bash
npm install @chethandvg/pitch-math
```

In Node the package is ready as soon as it is loaded, with `require` or with `import`:

```js
const lib = require("@chethandvg/pitch-math");
console.log(lib.version()); // "0.1.2"
```

The `/web` build is for browsers. It is an ES module that fetches its `.wasm` file from beside itself, so wait for its default export once before calling anything. The bare name below needs a bundler or an import map; a page can also import the file by its path, `pkg/web/pitch_math_wasm.js`. A bundler that builds for browsers gets this build for the package's bare name too.

```js
import init, * as lib from "@chethandvg/pitch-math/web";

await init();
console.log(lib.version()); // "0.1.2"
```

If your bundler does not copy the `.wasm` file for you, import it by its path, `@chethandvg/pitch-math/pkg/web/pitch_math_wasm_bg.wasm`, and hand its address to the default export: `await init({ module_or_path: url })`.

Both builds come with TypeScript declarations.

## Building from source

These steps are for a clone of the repository, in `bindings/wasm`; the installed package holds only the two builds.

```bash
npm install
npm run build   # pkg/web for browsers, pkg/node for Node
npm test
```

Building needs Rust with the `wasm32-unknown-unknown` target and the `wasm-bindgen` CLI at the version pinned in `Cargo.toml`.
