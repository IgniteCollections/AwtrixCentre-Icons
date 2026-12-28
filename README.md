# AwtrixCentre Icons

Shared pixel gallery for [AwtrixCentre](https://github.com/IgniteCollections/AwtrixCentre) V0.4. In the local gallery check for updates, apply the pack and preview icons before importing. Existing imported colors, names and display assignments are local snapshots.

Version 1.1.0 contains the 223 [Open Iconic](https://github.com/iconic/open-iconic) 1.1.1 glyphs rasterized on the original 8×8 grid and four new device icons. See the [MIT license](open-iconic-LICENSE.txt) for Open Iconic. The four original additions are also provided under the MIT terms, copyright IgniteCollections.

## Contribute

Submit a PR to update catalog.json. Include the source and compatible permission for redistribution. Keep published IDs stable, preserve previous entries and increment the three-part pack version. Maintainers review names and actual point patterns. Do not add scripts, endpoints or personal data.

Each item has a lowercase unique id, Chinese name, group (设备, 天气, 生活, 影音, 数据, 方向 or 其他), search keywords, #RRGGBB color and mask. The mask encodes eight rows of nine alpha bytes as 144 lowercase hex characters. Append 00 after each eight-pixel row. Use ff for a fully lit pixel. Maximum 512 icons and 512 KiB. Validate with marketplace/updates.py in AwtrixCentre using icon_pack on the decoded catalog.
