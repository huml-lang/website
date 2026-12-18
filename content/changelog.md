+++
title = "HUML changelog"
description = "HUML specification version changelog"
+++

# Changelog

## [v0.2.0](@/specifications/v0.2.0.md)
<sup>December 2025</sup>

- Removed ```` ``` ```` (backtick) multi-line strings completely.
- `"""` multi-line strings now preserve spaces (they were previously auto-stripped). Space-stripping multi-line strings are completely removed.
- Standard escape sequences (`\n`, `\f`, `\r`, `\t`, `\v`) are supported in both keys and single-line string values.
- Grammar: comments after `::` and `"""` no longer require preceding whitespace.

## [v0.1.0](@/specifications/v0.1.0.md)
<sup>July 2025</sup>

- Initial release.
