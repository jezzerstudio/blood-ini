# ini

INI configuration parser and serializer for [Blood](https://blood.dev) 0.0.28 (pre-alpha).

## API

```blood
let doc = ini.parse(text)
doc.get("server", "host")        // Option<str>
doc.get_path("server.host")      // dotted access; bare key = global section
doc.get_or("server", "port", "80")
doc.has("server", "host")
doc.sections()                   // Vec<str>, first-appearance order
doc.keys("server")               // Vec<str>
doc.set("server", "host", "example.com")
doc.to_string()                  // serialize; parse(to_string()) round-trips
doc.len()
```

Supported syntax: `[section]` headers, `key=value` (also `key:value` and bare
`key`), `;`/`#` full-line comments, inline comments after whitespace in
unquoted values, single-quoted (literal) and double-quoted values with
`\n \t \r \\ \"` escapes, CRLF, and a UTF-8 BOM. Duplicate keys: the last
value wins, keeping the first position.

## CLI

```
ini FILE [section.key]   # re-serialize FILE, or print one value
ini --help | --version
```

## Limits

No interpolation, no multiline values, no nested sections, comments and
original quoting are not preserved on serialize. Malformed lines are skipped
rather than reported. Values are always strings; convert with `std.num`.

## Build

```
blood check . && blood test . && blood build .
```

MIT licensed.
