Most commonly used types of Model Parameter + ISP / TSP are listed as follows:


Type | Parameter   | ISP/TSP        | Opacity   | Shadow  | Colour Type|  UV bit|   Notes      |
|--|---------------|----------------|-----------|---------|------------|--------|--------------|
| A| `1C 00 00 80` | `00 00 00 83`  |Opaque     |   No    |  Floating    | 32-bit | WIP |
| B| `1C 00 00 82` | `00 00 00 83`  |Translucent|   No    |  Floating    | 32-bit | WIP |
| C| `1D 00 00 80` | `00 00 40 83`  |Opaque     |   No    |  Floating    | 16-bit | WIP |
| D| `1D 00 00 82` | `00 00 40 83`  |Translucent|   No    |  Floating    | 16-bit | WIP |
| E| `2C 00 00 80` | `00 00 00 83`  |Opaque     |   No    |  Intensity 1 | 32-bit | Most Common  |
| F| `2C 00 00 82` | `00 00 00 83`  |Translucent|   No    |  Intensity 1 | 32-bit | WIP |
| G| `2D 00 00 80` | `00 00 40 83`  |Opaque     |   No    |  Intensity 1 | 16-bit | WIP |
| H| `2D 00 00 82` | `00 00 40 83`  |Translucent|   No    |  Intensity 1 | 16-bit | WIP |
| I| `3C 00 00 80` | `00 00 00 83`  |Opaque     |   No    |  Intensity 2 | 32-bit | used on child mesh |
| J| `3C 00 00 82` | `00 00 00 83`  |Translucent|   No    |  Intensity 2 | 32-bit | used on child mesh|
| K| `3D 00 00 80` | `00 00 40 83`  |Opaque     |   No    |  Intensity 2 | 16-bit | used on child mesh |
| K| `3D 00 00 82` | `00 00 40 83`  |Translucent|   No    |  Intensity 2 | 16-bit | to be found in models |
| L| `9C 00 00 80` | `00 00 00 83`  |Opaque     |   Yes   |  Floating    | 32-bit | WIP |
| M| `9C 00 00 82` | `00 00 00 83`  |Translucent|   Yes   |  Floating    | 32-bit | WIP |
| N| `9D 00 00 80` | `00 00 40 83`  |Opaque     |   Yes   |  Floating    | 16-bit | WIP |
| O| `9D 00 00 82` | `00 00 40 83`  |Translucent|   Yes   |  Floating    | 16-bit | WIP |
| P| `AC 00 00 80` | `00 00 00 83`  |Opaque     |  Yes    |  Intensity 1 | 32-bit | WIP |
| Q| `AC 00 00 82` | `00 00 00 83`  |Translucent|   Yes   |  Intensity 1 | 32-bit | WIP |
| R| `AD 00 00 80` | `00 00 40 83`  |Opaque     |  Yes    |  Intensity 1 | 16-bit | WIP |
| S| `AD 00 00 82` | `00 00 40 83`  |Translucent|   Yes   |  Intensity 1 | 16-bit | WIP |
| T| `BC 00 00 80` | `00 00 00 83`  |Opaque     |  Yes    |  Intensity 2 | 32-bit | used on child mesh|
| U| `BC 00 00 82` | `00 00 00 83`  |Translucent|   Yes   |  Intensity 2 | 32-bit | used on child mesh |
| V| `BD 00 00 80` | `00 00 40 83`  |Opaque     |  Yes    |  Intensity 2 | 16-bit | used on child mesh |
| W| `BD 00 00 82` | `00 00 40 83`  |Translucent|   Yes   |  Intensity 2 | 16-bit | used on child mesh |