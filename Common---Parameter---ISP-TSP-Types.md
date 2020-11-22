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
| H| `3C 00 00 80` | `00 00 00 83`  |Opaque     |   No    |  Intensity 2 | 32-bit | used on child mesh |
| H| `3C 00 00 82` | `00 00 00 83`  |Translucent|   No    |  Intensity 2 | 32-bit | used on child mesh|
| H| `3D 00 00 80` | `00 00 40 83`  |Opaque     |   No    |  Intensity 2 | 16-bit | used on child mesh |
| I| `9C 00 00 80` | `00 00 00 83`  |Opaque     |   Yes   |  Floating    | 32-bit | WIP |
| J| `9C 00 00 82` | `00 00 40 83`  |Translucent|   Yes   |  Floating    | 32-bit | WIP |
| K| `9D 00 00 80` | `00 00 40 83`  |Opaque     |   Yes   |  Floating    | 16-bit | WIP |
| L| `9D 00 00 82` | `00 00 40 83`  |Translucent|   Yes   |  Floating    | 16-bit | WIP |
| M| `AC 00 00 80` | `00 00 00 83`  |Opaque     |  Yes    |  Intensity 1 | 32-bit | WIP |
| N| `AC 00 00 82` | `00 00 00 83`  |Translucent|   Yes   |  Intensity 1 | 32-bit | WIP |
| O| `AD 00 00 80` | `00 00 40 83`  |Opaque     |  Yes    |  Intensity 1 | 16-bit | WIP |
| P| `AD 00 00 82` | `00 00 40 83`  |Translucent|   Yes   |  Intensity 1 | 16-bit | WIP |
| M| `BC 00 00 80` | `00 00 00 83`  |Opaque     |  Yes    |  Intensity 2 | 32-bit | used on child mesh|
| N| `BC 00 00 82` | `00 00 00 83`  |Translucent|   Yes   |  Intensity 2 | 32-bit | used on child mesh |
| O| `BD 00 00 80` | `00 00 40 83`  |Opaque     |  Yes    |  Intensity 2 | 16-bit | used on child mesh |
| P| `BD 00 00 82` | `00 00 40 83`  |Translucent|   Yes   |  Intensity 2 | 16-bit | used on child mesh |