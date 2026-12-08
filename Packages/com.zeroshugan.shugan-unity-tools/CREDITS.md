# Shugan Unity Tools — Credits

Shugan Unity Tools is written by Shugan. This file lists the work of other people that it contains or
relies on. The license of the package itself is in `LICENSE.md`.

## Code from other people, contained in this package

| Where | From | Author | License |
|---|---|---|---|
| The table view of **Texture Optimizer** (`ShuganTableGUI`: resizable, sortable, filterable columns). Not part of the free package: it ships only with Texture Optimizer. | [lilAvatarUtils](https://github.com/lilxyzw/lilAvatarUtils), `AbstractTabelGUI` and `GUIUtils` | lilxyzw | MIT |

Changes by Shugan: a concrete class driven by delegates instead of an abstract one, no dependence on the
rest of lilAvatarUtils, the few helpers it needs inlined. The MIT license below covers that derived part,
and only that part:

```
MIT License

Copyright (c) 2023 lilxyzw

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

No other third-party code is contained in this package (checked against the third-party code present in the
development project and against the Blender add-ons on the author's computer; see the note at the end).

## Software this package works with (not included, not modified)

| Software | Used for | By |
|---|---|---|
| [VRChat SDK – Avatars](https://creators.vrchat.com/) | required: avatars, PhysBones, contacts, constraints | VRChat Inc. |
| [VRCFury](https://vrcfury.com/) | optional: AutoRig Feet adds its menu toggles and prefabs through VRCFury components | the VRCFury team |
| [Blender](https://www.blender.org/) 4.2 or newer | Blender Bridge and AutoRig Feet run Blender in the background | Blender Foundation, GPL |

Names and trademarks belong to their owners. Their mention is not an endorsement.

## Note on how this was checked

Before each release the package's code is compared with every other script in the development project
and with the Blender add-ons installed on the author's computer. That comparison cannot see code that is
not on that computer. If you recognise your work here without a credit, write to zeroshugan@gmail.com
and it will be credited or removed.
