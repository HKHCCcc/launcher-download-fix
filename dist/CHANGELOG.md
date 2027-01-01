# Changelog

## 2.3.0 - 2027-01-01

- PCL2 2.100.0.0 support: detect `ModDownload.get_CanDownloadMc` and rewrite it to always return true, so offline accounts keep the restored download UI and functions
- Gate anchor checks that the original method compares the developer key with the `HintBuy` setting before patching
- Keep 2.99.0.x flag and 2.99.1.x developer-key layouts unchanged

## 2.2.0 - 2026-12-07

- PCL2 2.99.1.x support: detect the new developer-key gate (`ModSecret.get_HasDeveloperKey`) and rewrite it to always return true
- Restores the PCL2 original-game download page, the modpack install entry, and the resource list install button on 2.99.1.0 / 2.99.1.1
- Output verification now also pins method, field, and embedded-resource sets for the 2.99.1.x layout
- Marker totals are reported per layout instead of a hardcoded 5

## 2.1.1 - 2026-10-25

- Restore PCL2 2.99.0.1's default download page to the original-game page instead of the mod page
- Keep the restored original-download navigation and original version-selector import item

## 2.1.0 - 2026-10-25

- PCL2 2.99.0.1 support, including the updated 2.99.0.0 and 2.99.0.1 layouts
- Restore the hidden PCL2 original-download navigation entry
- Restore the original hidden version-selector "导入整合包" item, including its original icon and handler, without adding a replacement control
- Keep the existing download, modpack, and resource-list patches and restore behavior

## 2.0.0 - 2026-10-22

- Win98/keygen-style GUI with original CRT icon and mono terminal log
- Original 8-bit keygen-style music, enabled by default and replaceable via the `SOUND` button
- HMCL 3.17 classfile support, including download-page and mod-download-page region calls
- PCL2 / PCL2 CE / HMCL detection, apply, restore, side-by-side output, and backup management
- `--no-backup` mode with explicit warnings and disabled restore
- Single-file EXE with gzip-compressed audio and Mono.Cecil resources
- Open-source packaging with attribution, third-party notices, and focused tests
