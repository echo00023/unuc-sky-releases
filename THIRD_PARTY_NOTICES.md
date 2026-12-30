# UNUC Sky dependencies

This client incorporates [Mihomo v1.19.36](https://github.com/MetaCubeX/mihomo/tree/v1.19.36), distributed under GPL v3. The GPL text is included in LICENSE. The exact module graph and checksums are in core/go.mod and core/go.sum. The upstream protobuf replacement is retained. The Windows program runs the Go core as a sidecar and Android links it through gomobile. The iOS application and its Packet Tunnel extension link the Go core as a static library. Additional licenses for the NaiveProxy dependency are included in the source archive under `dependencies/go/vendor/github.com/metacubex/naiveproxy-go/licenses/`.

The user interface uses React, Anime.js 5.1.0 (MIT), Lucide, qrcode.react, D3 Geo, TopoJSON and World Atlas (Natural Earth data). Manrope is bundled under the SIL Open Font License. See ui/public/licenses for attribution and license text. The offline flag icons are [Twemoji](https://github.com/jdecked/twemoji) artwork by Twitter and contributors, distributed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The build uses @iconify-json/twemoji 1.2.5 and resvg to crop transparent padding and rasterize the flags. Microsoft WebView2 license and notice files are included with Windows builds. Android uses AndroidX Activity and WebKit under the Apache License 2.0.

The announcement reader uses Marked 18.4.4 (MIT) for the UI, Goldmark 1.8.8 (MIT) for image references and golang.org/x/image 0.49.0 (BSD-3-Clause) for WebP metadata. Licenses are bundled under ui/public/licenses.

The offline globe uses representative coordinates adapted from [Google DSPL](https://github.com/google/dspl/blob/db79dad685276dbf98ca44b875d1481bc240c5c1/samples/google/canonical/countries.csv) and [GeoNames](https://www.geonames.org/) (CC BY 4.0). Rounding, selected additional locations and multilingual aliases are documented in ui/public/licenses/google-dspl.txt and ui/public/licenses/geonames.txt. Both notices ship with the application.

Windows TUN uses Wintun 0.14.1 embedded by [sing-tun](https://github.com/MetaCubeX/sing-tun/tree/v0.4.30/internal/wintun). See the [Wintun project](https://www.wintun.net/) for the driver and distribution terms.

At runtime the default routing policy loads public data from [blackmatrix7/ios_rule_script](https://github.com/blackmatrix7/ios_rule_script), [dler-io/Rules](https://github.com/dler-io/Rules) and [MetaCubeX/meta-rules-dat](https://github.com/MetaCubeX/meta-rules-dat). The rule loader may also use the jsdmirror CDN. This product includes GeoLite2 data created by MaxMind, available from [MaxMind](https://www.maxmind.com). These data files are downloaded on demand and are not bundled with the executable.

The complete corresponding source, build instructions and license notices for each release are available alongside the installers at [UNUC Sky Releases](https://github.com/echo00023/unuc-sky-releases/releases). Select the matching UNUC-Sky-VERSION-source.tar.gz asset.
