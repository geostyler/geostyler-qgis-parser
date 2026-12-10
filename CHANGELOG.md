## [4.2.0](https://github.com/geostyler/geostyler-qgis-parser/compare/v4.1.0...v4.2.0) (2026-12-10)

### Features

* assign textSymbolizer.opacity for preserving text-opacity ([4ed13ca](https://github.com/geostyler/geostyler-qgis-parser/commit/4ed13cae75c18877fd193c27298efbd9efc6a076))
* assign unit-properties of symbolizers (such as widthUnit) while reading qml ([855a2f9](https://github.com/geostyler/geostyler-qgis-parser/commit/855a2f9554581f7ab64afe85c5397d994d385abb))
* getRulesFromQmlObject should deliver labelling-rules too ([ae6ab07](https://github.com/geostyler/geostyler-qgis-parser/commit/ae6ab07a35cd8b8f2ea9caeaa307924234e69ca7))
* support some label-placement-settings while reading qml ([80afc14](https://github.com/geostyler/geostyler-qgis-parser/commit/80afc14888579b7b91250f8ff50bcc0e8e56dc68))

### Bug Fixes

* add conventional-commits-filter as dev dependency ([645a5d5](https://github.com/geostyler/geostyler-qgis-parser/commit/645a5d5909aa6b195800bef92f1ee81ee33eb576))
* for compatibility reasons, set markSymbolizer.opacity=0 if both fill and stroke are transparent ([53d48e8](https://github.com/geostyler/geostyler-qgis-parser/commit/53d48e89969430eadc357d8838225bb9977e6c64))
* handle fillOpacity and opacity for PointSymbolizer read from mark-layer correctly ([c36ba71](https://github.com/geostyler/geostyler-qgis-parser/commit/c36ba711b91447a0c5b9fe71710c294cf15bbec5))
* remove uneeded npm token ([f38d204](https://github.com/geostyler/geostyler-qgis-parser/commit/f38d204d2e3018ebc81c94c8b089144d0f44212b))
* test command ([3b0ae60](https://github.com/geostyler/geostyler-qgis-parser/commit/3b0ae609f9e4631a0d19ca2c9ed20a3797ba847e))
* typo in workflow ([d743c7b](https://github.com/geostyler/geostyler-qgis-parser/commit/d743c7bffb693d3af979f9c9d852ca88e7fb0643))

## [4.1.0](https://github.com/geostyler/geostyler-qgis-parser/compare/v4.0.2...v4.1.0) (2025-11-05)

### Features

* add prepare script to package.json to allow reverse deps to install from git repostiory ([c8fc567](https://github.com/geostyler/geostyler-qgis-parser/commit/c8fc567432c5d11043003fe97c5031d49929376b))
* respect fontweight and fontItalic style-properties ([9dd08a2](https://github.com/geostyler/geostyler-qgis-parser/commit/9dd08a2d7f79b782cb2db71af9340a6b09d67e7c))
* support PointPatternFill ([47f62b5](https://github.com/geostyler/geostyler-qgis-parser/commit/47f62b5b424d20b8f44a3d35456dcde989670720))
* support qgis simple line borders with no non-outline style ([2beb846](https://github.com/geostyler/geostyler-qgis-parser/commit/2beb846f46cb27cb4b2c42b0c8e7a3789c8479c0))

### Bug Fixes

* **deps:** update dependency geostyler-cql-parser to v4.1.1 ([4cf78f8](https://github.com/geostyler/geostyler-qgis-parser/commit/4cf78f8cceba752f03dd0b02f5345a8f46159125))
* update tests for expanded styling support ([6a6bf63](https://github.com/geostyler/geostyler-qgis-parser/commit/6a6bf6360846782df08f5c1600172b2938de9eae))

## [4.0.2](https://github.com/geostyler/geostyler-qgis-parser/compare/v4.0.1...v4.0.2) (2025-03-12)

### Bug Fixes

* **deps:** update dependency core-js to v3.40.0 ([64c340b](https://github.com/geostyler/geostyler-qgis-parser/commit/64c340b4150e6a48e78380b7c3d811967ea3c870))
* **deps:** update dependency geostyler-cql-parser to v4.0.2 ([f9fdf03](https://github.com/geostyler/geostyler-qgis-parser/commit/f9fdf03fcfc4bdfcd0627f323b5417689c9f2719))
* **deps:** update dependency geostyler-style to v10 ([a71c8ce](https://github.com/geostyler/geostyler-qgis-parser/commit/a71c8ce0f5ecf2fca1b063e33d05a4d3dff8e799))

## [4.0.1](https://github.com/geostyler/geostyler-qgis-parser/compare/v4.0.0...v4.0.1) (2025-01-14)

### Bug Fixes

* **deps:** update dependency geostyler-cql-parser to v4.0.1 ([619830a](https://github.com/geostyler/geostyler-qgis-parser/commit/619830aa4f7da167b77305255e4ec8c5cc55e90c))
* **deps:** update dependency geostyler-style to v9.2.0 ([bbd8411](https://github.com/geostyler/geostyler-qgis-parser/commit/bbd841174ac2f4714ff8b2202c4746a6a3b4f178))

## [3.0.0](https://github.com/geostyler/geostyler-qgis-parser/compare/v2.1.0...v3.0.0) (2024-06-26)


### ⚠ BREAKING CHANGES

* Switches to esm build and updates base packages.

### Bug Fixes

* fix dependency versions ([ecf3004](https://github.com/geostyler/geostyler-qgis-parser/commit/ecf300440cb90f8ec2e703d4ca4ad9a713807073))

## [2.1.0](https://github.com/geostyler/geostyler-qgis-parser/compare/v2.0.1...v2.1.0) (2024-06-25)


### Features

* prepare next major release ([530fa1e](https://github.com/geostyler/geostyler-qgis-parser/commit/530fa1ee9cde964eec808f543a6661ae4255e051))


### Bug Fixes

* **deps:** update dependency geostyler-style to v8 ([1469169](https://github.com/geostyler/geostyler-qgis-parser/commit/1469169e3f1f28a23c3f32ebd6c4b398d35d814f))
* fix commitlint ([1e9702d](https://github.com/geostyler/geostyler-qgis-parser/commit/1e9702da04686b845d763e965dbf3a86f60ebe58))
* update cql parser version ([1d80c02](https://github.com/geostyler/geostyler-qgis-parser/commit/1d80c02e1009c3c41b920621054f5712d22bf177))

## [2.1.0-next.3](https://github.com/geostyler/geostyler-qgis-parser/compare/v2.1.0-next.2...v2.1.0-next.3) (2024-06-21)


### Bug Fixes

* fix commitlint ([1e9702d](https://github.com/geostyler/geostyler-qgis-parser/commit/1e9702da04686b845d763e965dbf3a86f60ebe58))

## [2.1.0-next.2](https://github.com/geostyler/geostyler-qgis-parser/compare/v2.1.0-next.1...v2.1.0-next.2) (2024-06-21)


### Bug Fixes

* update cql parser version ([1d80c02](https://github.com/geostyler/geostyler-qgis-parser/commit/1d80c02e1009c3c41b920621054f5712d22bf177))

## [2.1.0-next.1](https://github.com/geostyler/geostyler-qgis-parser/compare/v2.0.1...v2.1.0-next.1) (2024-06-20)


### Features

* prepare next major release ([530fa1e](https://github.com/geostyler/geostyler-qgis-parser/commit/530fa1ee9cde964eec808f543a6661ae4255e051))


### Bug Fixes

* **deps:** update dependency geostyler-style to v8 ([1469169](https://github.com/geostyler/geostyler-qgis-parser/commit/1469169e3f1f28a23c3f32ebd6c4b398d35d814f))

## [2.0.1](https://github.com/geostyler/geostyler-qgis-parser/compare/v2.0.0...v2.0.1) (2024-06-18)


### Bug Fixes

* **deps:** update dependency @types/lodash to v4.14.197 ([3a25799](https://github.com/geostyler/geostyler-qgis-parser/commit/3a25799c88dd6f5adfa3b093d8f692652b927c95))
* **deps:** update dependency @xmldom/xmldom to v0.8.10 ([0854cef](https://github.com/geostyler/geostyler-qgis-parser/commit/0854cef81de8d174f4ff2da519caf30aefe4825d))
* **deps:** update dependency core-js to v3.37.1 ([3a6dfb5](https://github.com/geostyler/geostyler-qgis-parser/commit/3a6dfb5f11191cb9e16303037662640945f1e167))
* **deps:** update dependency geostyler-cql-parser to v3.0.2 ([56464a9](https://github.com/geostyler/geostyler-qgis-parser/commit/56464a9c5a825e9bad5c60b602d8c64f7b9dcab7))
* **deps:** update dependency xml2js to ^0.5.0 [security] ([55a0888](https://github.com/geostyler/geostyler-qgis-parser/commit/55a0888d7af68ecd48aff98ed8bce537182b2ede))
* **deps:** update dependency xml2js to ^0.6.0 ([52e6bad](https://github.com/geostyler/geostyler-qgis-parser/commit/52e6bad6e82eecccfa33ddbf72068dd0663e17da))
