# nanyx.cbor

Reading and writing CBOR, the Concise Binary Object Representation of
[RFC 8949](https://www.rfc-editor.org/rfc/rfc8949.html), in [Nanyx](https://github.com/nanyx-lang/nanyx): a `Cbor`
value, a decoder that says at which byte the bytes stop being CBOR and why, an encoder that writes the preferred
serialization or the core deterministic encoding, RFC 8949's diagnostic notation for tests and messages, and
reading and writing values of your own types by walking them.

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

type Shape = #circle(float) | #rect(width: float, height: float)

type User = (
  name: string
  born: int
  @cbor(tag = 1)
  joined: int
  shapes: list(Shape)
  avatar: Array(UInt8)
)

@entry
def main = {
  def ada = User(name = "Ada", born = 1815, joined = 1700000000, shapes = [#circle(1.5)], avatar = Array[137, 80])

  match cbor.encode(ada)
    | #some(bytes) ->
      match cbor.decodeItem(bytes)
        | #some(item) -> println(cbor.diagnostic(item))
        | failure -> println(cbor.describe(failure))
      -- {"name": "Ada", "born": 1815, "joined": 1(1700000000), "shapes": [{"circle": 1.5}], "avatar": h'8950'}

      match cbor.decode(type User, bytes)
        | #some(user) -> println(user.name)
        | failure -> println(cbor.describe(failure))
      -- Ada
    | failure -> println(cbor.describe(failure))
}
```

`cbor.encode` writes a value of any type, and `cbor.decode` reads one into the type it is given, by walking the type,
in the shape `nanyx.json` writes it: a record is a map of its fields, a tuple an array, a tag with no payload its name
as text and a tag with one `{"tag": payload}`, and an option `#some(x) | #none` is `x` or `null`, left out when it is a
field. An `Array(UInt8)` is a byte string. Before a field, `@cbor(key = 1)` writes it under an integer key,
`@cbor(name = "...")` (or `@json(name = "...")`) under another name, and `@cbor(tag = 1)` tags its value.

To write or read a type another way, build a `cbor.Decoder` and a `cbor.Encoder` from smaller ones, such as
`cbor.field`, `cbor.intField`, `cbor.tagged` and `cbor.instant`, and run them with `cbor.decodeWith` and
`cbor.encodeWith`. The encoders are in `nanyx.cbor/encode`, since their names are the decoders'.

A `cbor.Cbor` item is one of `#int`, `#bigUnsigned` and `#bigNegative` (CBOR's integers run one bit past `int` each
way), `#bytes(Array(UInt8))`, `#text`, `#array`, `#map` (a list of pairs whose keys can be any item, in the order read),
`#tag(number, item)`, `#float`, `#bool`, `#null`, `#undefined` and `#simple`. `cbor.decodeItem` reads one from bytes and
`cbor.encodeItem` writes one, in the preferred serialization: each integer, length and tag in its shortest head, and
each float in the shortest precision that keeps its value. `cbor.encodeItemDeterministic` also sorts each map's keys by
their encoded bytes, so equal items give equal bytes. `cbor.diagnostic` writes an item as RFC 8949's diagnostic
notation writes it.

`cbor.decodeItem` reads every well-formed item, indefinite lengths included, and refuses text that isn't UTF-8, a map
with a key twice, nesting deeper than 512, and a length that runs past the bytes left. It leaves tags as `#tag` for the
program to interpret, but for a tag 55799 around the whole item, which it removes.

Limits: a nominal type can't be walked, so write one with `cbor.encodeWith(x, cbor.encoderFor(type T))` or an encoder
of your own; that includes the prelude's `Instant`, which `cbor.instant` and `encode.instant` read and write as tag 1.
A set, and a map whose keys aren't text, can't be decoded by walking: read a list, and make one of it.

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
