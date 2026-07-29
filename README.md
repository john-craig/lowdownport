# lowdown Port for z/OS

This is a port of lowdown (Markdown processor) to z/OS using the zopen build system.

## About lowdown

lowdown is a Markdown translator producing HTML5, roff documents in the ms and man formats, LaTeX, gemini, and terminal output. It implements the CommonMark specification with many extensions.

- **Version**: 3.0.1
- **License**: ISC License
- **Homepage**: https://kristaps.bsd.lv/lowdown/
- **Repository**: https://github.com/kristapsdz/lowdown

## Features

- CommonMark-compliant Markdown parsing
- Multiple output formats: HTML5, LaTeX, roff (man/ms), gemini, terminal
- Syntax highlighting support
- Table support
- Footnotes
- Definition lists
- Metadata support
- Fast and lightweight

## Building

This port uses the zopen build system:

```bash
zopen build
```

## Dependencies

- make
- zoslib

## Installation

After building, install with:

```bash
zopen install
```

## Usage

Convert Markdown to HTML:

```bash
lowdown input.md > output.html
```

Convert Markdown to man page:

```bash
lowdown -s -Tman input.md > output.1
```

Use as a library in C code:

```c
#include <lowdown.h>

int main(void) {
    struct lowdown_opts opts;
    memset(&opts, 0, sizeof(opts));
    
    /* Configure and use lowdown */
    
    return 0;
}
```

Link with `-llowdown`.

## Testing

Run tests with:

```bash
zopen check
```

## Known Issues

- Some output formats may have platform-specific rendering differences
- Terminal output may vary based on z/OS terminal capabilities

## Contributing

Contributions are welcome! Please see CONTRIBUTING.md for guidelines.

## License

This port maintains the original ISC License from lowdown.
