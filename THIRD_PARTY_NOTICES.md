# Third-party notices

Coffee is proprietary software (see `LICENSE`), but it is built with the following open source
components. Each one stays under its own license, reproduced or referenced below. Nothing in Coffee's
license limits your rights under these licenses.

| Component | Version | License | Copyright |
|---|---|---|---|
| [Electron](https://www.electronjs.org) (with Chromium and Node.js) | 39 | MIT | Copyright (c) Electron contributors, Copyright (c) 2013-2020 GitHub Inc. |
| [xterm.js](https://xtermjs.org) and `@xterm/addon-fit` | 5.5 / 0.10 | MIT | Copyright (c) 2017-2019, The xterm.js authors; (c) 2014-2016 SourceLair Private Company; (c) 2012-2013 Christopher Jeffrey |
| [electron-updater](https://www.electron.build/auto-update) and its dependencies | 6.8 | MIT (dependencies: MIT, ISC) | Copyright (c) 2015 Loopline Systems and electron-builder contributors |
| [Ionicons](https://ionic.io/ionicons) (icons, embedded in `icons.js`) | 7.4 | MIT | Copyright (c) 2015-present Ionic (http://ionic.io/) |
| [Simple Icons](https://simpleicons.org) (brand marks) | 16 | CC0 1.0 | Public domain dedication |

Electron's own license and the licenses of Chromium's components are installed next to `Coffee.exe`
(`LICENSE.electron.txt` and `LICENSES.chromium.html`). The license file of each bundled Node package is
kept in the app's resources.

Brand marks (such as the Claude logo) are trademarks of their owners and are used only to identify
the corresponding service.

## MIT License

The components marked MIT above are distributed under this license, with their copyright notice:

```
Permission is hereby granted, free of charge, to any person obtaining a copy of this software and
associated documentation files (the "Software"), to deal in the Software without restriction,
including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense,
and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so,
subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial
portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT
LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN
NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY,
WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE
SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.
```

## ISC License

Some dependencies of electron-updater (for example `semver`) are under the ISC license:

```
Permission to use, copy, modify, and/or distribute this software for any purpose with or without fee
is hereby granted, provided that the above copyright notice and this permission notice appear in all
copies.

THE SOFTWARE IS PROVIDED "AS IS" AND THE AUTHOR DISCLAIMS ALL WARRANTIES WITH REGARD TO THIS SOFTWARE.
```
