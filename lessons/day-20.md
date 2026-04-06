# Day 20: Bit Arrays & Binary Data

Something entirely new — Elm has nothing like this. Bit arrays let you work with binary data at the bit level. Construct with `<<0, 255, 128>>`, specify bit widths `<<8080:16>>`, UTF-8 strings `<<"hello":utf8>>`. Pattern match on binary data for parsing protocols, file formats, encoding.

```gleam
pub fn parse_pixel(data: BitArray) -> Result(#(Int, Int, Int), String) {
  case data {
    <<r:8, g:8, b:8>> -> Ok(#(r, g, b))
    _ -> Error("Expected 3 bytes for RGB")
  }
}
```

Essential for network protocols, file formats, database wire protocols, and cryptography on the BEAM.

## Exercise

Build a hex color parser and RGB-to-bytes converter using bit array pattern matching.
