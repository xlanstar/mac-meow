# Wine 修補與預先建置的 DLL

`patches/bin/x86_64-windows/` 內的 DLL 由下列原始碼建置，授權為 **LGPL-2.1-or-later**（與 Wine 相同）。

<!-- release.sh build 會把下面第一個頂層清單（到下一個空行為止）原樣附進 release notes：清單中間不能有空行，前面不能再加其他頂層清單。 -->
- 原始碼：CrossOver 26.3.0 原始碼（CodeWeavers 公開提供）<https://media.codeweavers.com/pub/crossover/source/crossover-sources-26.3.0.tar.gz>
- 原始碼 SHA-256：`ac99c8ca4b3848f3e81784135f023df266b61c2345726ea55a50b3e030dd6872`
- 修補：
  - `wsock32-distinct-recv.patch`（wsock32!recv 獨立化）
  - `advapi32-pin-csp.patch`（CSP 常駐）
  - `mpg123-shared-dither.patch`（l3codeca.acm：MP3 解碼器共用 dither 表）
- 目標 engine：Cyder `CX26.3.0-W11-Cyder012`、`CX26.3.0-W11-Cyder014`（CrossOver 26.3.0 / Wine 11.0 基底）
- 重建：`bash tools/dev/build-wine-dlls.sh`
- 校驗：`bin/SHA256SUMS`

修補原因與驗證過程見 [docs/fixes.md](../docs/fixes.md)。
