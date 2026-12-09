![typ-js](card.svg)

This is an snlx.net internal project, meaning it was made to be used
in another one. This one is for
[dyno](https://github.com/snlxnet/dyno)
and acts as its
Typst compiler wrapper.

The alternative was to use
typst_wasm or typst.ts
but
the first was wasn't working on Windows 7 Chrome
and Safari 26 and the second is mostly built for the server.

So this is a JS wrapper for typst

## Usage

building: `wasm-pack build --target web --debug`

```js
import init, { TypJs } from "./pkg/typ_js.js";

await init()
const typ = TypJs.new()

const res = await fetch("/jetbrains mono.ttf")
typ.font(new Uint8Array(await res.arrayBuffer()))

typ.add("main.typ", new TextEncoder().encode(input.value))
typ.add("dir/image.png", new Uint8Array(file.arrayBuffer())) // file is a File
await typ.deps("main.typ") // download `@preview/` packages
const { svg, err } = await typ.svg("main.typ")
const { pdf, err } = await typ.pdf("main.typ")

typ.reset()
```

## Goals
- simple API
- wide browser support

