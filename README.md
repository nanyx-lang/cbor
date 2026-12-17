# nanyx.cbor

Reading and writing CBOR, the Concise Binary Object Representation of
[RFC 8949](https://www.rfc-editor.org/rfc/rfc8949.html), in [Nanyx](https://github.com/nanyx-lang/nanyx): a `Cbor`
value, a decoder that says at which byte the bytes stop being CBOR and why, an encoder that writes the preferred
serialization or the core deterministic encoding, and RFC 8949's diagnostic notation for tests and messages.

## Install

In a package:

```bash
nanyx install nanyx.cbor
```

That adds `nanyx.cbor` to the manifest's `dependencies`, locks the version in `nanyx.lock` and downloads it. A
script names it in an `::install nanyx.cbor` line.

## Use

```nanyx
module main

import nanyx.cbor/cbor as cbor

@entry
def main = {
  def item = #map([(#text("name"), #text("Ada")), (#text("born"), #int(1815)), (#text("tags"), #array([#tag(1, #int(1700000000))]))])

  def bytes = cbor.encode(item)
  println("{array.length(bytes)} bytes")
  -- 30 bytes

  match cbor.decode(bytes)
    | #some(read) -> println(cbor.diagnostic(read))
    | failure -> println(cbor.describe(failure))
  -- {"name": "Ada", "born": 1815, "tags": [1(1700000000)]}
}
```

A `Cbor` value is one of `#int`, `#bigUnsigned` and `#bigNegative` (CBOR's integers run one bit past `int` each way),
`#bytes(Array(UInt8))`, `#text`, `#array`, `#map` (a list of pairs whose keys can be any item, in the order read),
`#tag(number, item)`, `#float`, `#bool`, `#null`, `#undefined` and `#simple`.

`cbor.decode` reads every well-formed item, indefinite lengths included, and refuses text that isn't UTF-8, a map with
a key twice, nesting deeper than 512, and a length that runs past the bytes left. It leaves tags as `#tag` for the
program to interpret, but for a tag 55799 around the whole item, which it removes.

`cbor.encode` writes each integer, length and tag in its shortest head, and each float in the shortest of half, single
and double precision that keeps its value. `cbor.encodeDeterministic` also sorts each map's keys by their encoded bytes,
so equal items give equal bytes. `cbor.diagnostic` writes an item as `[1, "two", h'03', 1(1700000000)]`.

Decoders and encoders for types of your own, and reading and writing any type by walking it as `nanyx.json` does, are
planned for a later release.

The reference is the doc comments in `src/`, which an editor shows when you hover over a name.

## Develop

The tests are scripts in `tests/`, each with the output it should print in a `.expected` file beside it:

```bash
tests/run.sh                 # with nanyx on the PATH
NANYX=path/to/nanyx tests/run.sh
```

CI builds and tests the package with the compiler release its workflow names, 0.84.0. To release, set the manifest's
`version` (or run `nanyx bump`) in a pull request. When it merges, CI's `publish` job runs `nanyx publish`, which
creates the GitHub release `v<version>` with the `.nyxpkg`, and the [package index](https://github.com/nanyx-lang/packages)
records it. A merge whose version is already released publishes nothing.
