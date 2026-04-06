# Day 20: Bit Arrays & Binary Data

## Something Entirely New

Elm doesn't have anything like this. Bit arrays are a BEAM superpower —
they let you work with binary data at the bit level. This is what makes
Erlang/Gleam excellent for network protocols, file formats, and encoding.

## What Are Bit Arrays?

A bit array is a sequence of bits (0s and 1s). You can construct them and
pattern match on them with precise control over size and encoding.

## Creating Bit Arrays

```gleam
// A simple byte array
let bytes = <<0, 255, 128>>

// Specify sizes in bits
let flags = <<1:1, 0:1, 1:1, 0:1>>  // 4 bits: 1010

// UTF-8 encoded string
let hello = <<"hello":utf8>>

// Integer with specific bit width
let port = <<8080:16>>  // 16-bit integer

// Floats
let pi = <<3.14:float>>  // 64-bit float by default
```

## Pattern Matching on Bit Arrays

This is where it gets powerful:

```gleam
pub fn parse_pixel(data: BitArray) -> Result(#(Int, Int, Int), String) {
  case data {
    <<r:8, g:8, b:8>> -> Ok(#(r, g, b))
    _ -> Error("Expected 3 bytes for RGB")
  }
}

// Parse a network packet header
pub fn parse_header(packet: BitArray) -> Result(#(Int, Int, BitArray), String) {
  case packet {
    <<version:4, header_length:4, rest:bits>> ->
      Ok(#(version, header_length, rest))
    _ -> Error("Invalid packet")
  }
}
```

## Practical Example: PNG Signature Check

```gleam
pub fn is_png(data: BitArray) -> Bool {
  case data {
    <<137, 80, 78, 71, 13, 10, 26, 10, _rest:bits>> -> True
    _ -> False
  }
}
```

## Practical Example: Simple Binary Protocol

```gleam
pub type Message {
  Text(String)
  Number(Int)
  Ping
}

/// Encode a message to binary
pub fn encode_message(msg: Message) -> BitArray {
  case msg {
    Text(s) -> {
      let bytes = <<s:utf8>>
      let length = bit_array.byte_size(bytes)
      <<1:8, length:16, bytes:bits>>
    }
    Number(n) -> <<2:8, n:32>>
    Ping -> <<3:8>>
  }
}

/// Decode a message from binary
pub fn decode_message(data: BitArray) -> Result(Message, String) {
  case data {
    <<1:8, length:16, text_bytes:bytes-size(length)>> -> {
      case bit_array.to_string(text_bytes) {
        Ok(s) -> Ok(Text(s))
        Error(_) -> Error("Invalid UTF-8")
      }
    }
    <<2:8, n:32>> -> Ok(Number(n))
    <<3:8>> -> Ok(Ping)
    _ -> Error("Unknown message format")
  }
}
```

## Working with Bit Arrays

```gleam
import gleam/bit_array

// Convert to/from strings
bit_array.from_string("hello")     // <<"hello":utf8>>
bit_array.to_string(<<104, 105>>)  // Ok("hi")

// Size
bit_array.byte_size(<<1, 2, 3>>)   // 3

// Concatenate
bit_array.concat([<<1, 2>>, <<3, 4>>])  // <<1, 2, 3, 4>>

// Slice
bit_array.slice(<<1, 2, 3, 4>>, at: 1, take: 2)  // Ok(<<2, 3>>)

// Base64 encoding
bit_array.base64_encode(<<"hello":utf8>>, True)  // "aGVsbG8="
bit_array.base64_decode("aGVsbG8=")              // Ok(<<"hello":utf8>>)
```

## Why This Matters (And Why Elm Doesn't Have It)

Elm runs in the browser — it deals with HTML, JSON, and HTTP. Binary
protocols aren't its domain.

Gleam runs on the BEAM, where binary data is everywhere:
- **Network protocols:** TCP/UDP packets, WebSocket frames
- **File formats:** Images, audio, archives
- **Databases:** Binary wire protocols (PostgreSQL, MySQL)
- **Serialization:** MessagePack, Protocol Buffers, custom formats
- **Cryptography:** Hash functions, encryption

This is one of the biggest capability gains from Elm to Gleam.

## The Elm Developer's Mental Model

Think of bit arrays as "pattern matching for bytes." Just as you pattern
match on custom types to destructure data, you pattern match on bit arrays
to destructure binary data. The compiler ensures your patterns are correct.

## Key Takeaways

- Bit arrays let you work with binary data at the bit/byte level
- Pattern matching on bit arrays is uniquely powerful
- Elm has nothing equivalent — this is new territory
- Essential for network protocols, file formats, and BEAM interop
- Syntax: `<<value:size, ...>>` for construction and matching

## Exercise

Build a simple color format converter:

```gleam
import gleam/int
import gleam/string
import gleam/bit_array

/// Parse a hex color string like "#FF8800" into RGB values
pub fn hex_to_rgb(hex: String) -> Result(#(Int, Int, Int), String) {
  // Strip the # prefix, parse each pair of hex digits
  todo
}

/// Convert RGB to a bit array
pub fn rgb_to_bytes(r: Int, g: Int, b: Int) -> BitArray {
  <<r:8, g:8, b:8>>
}

/// Parse RGB from a bit array
pub fn bytes_to_rgb(data: BitArray) -> Result(#(Int, Int, Int), String) {
  case data {
    <<r:8, g:8, b:8>> -> Ok(#(r, g, b))
    _ -> Error("Expected 3 bytes")
  }
}

/// Convert RGB to hex string
pub fn rgb_to_hex(r: Int, g: Int, b: Int) -> String {
  "#"
  <> int.to_base16(r) |> string.pad_start(2, "0")
  <> int.to_base16(g) |> string.pad_start(2, "0")
  <> int.to_base16(b) |> string.pad_start(2, "0")
}
```

Bonus: Implement a simple BMP file header parser using bit array pattern matching!
