# Changelog

## [0.3.1](https://github.com/am2222/duckdb-dggs/compare/v0.3.0...v0.3.1) (2026-12-26)


### Bug Fixes

* **dggrid:** improve cell centre precision near face edges and centres ([307d04e](https://github.com/am2222/duckdb-dggs/commit/307d04e94784488b45efaac9199074a2a431b3cf))
* **dggrid:** reject Z3, Z7 and ZORDER indexes that name no cell ([307d04e](https://github.com/am2222/duckdb-dggs/commit/307d04e94784488b45efaac9199074a2a431b3cf))
* **dggrid:** upgrade to DGGRID v9.41 ([307d04e](https://github.com/am2222/duckdb-dggs/commit/307d04e94784488b45efaac9199074a2a431b3cf))

## [0.3.0](https://github.com/am2222/duckdb-dggs/compare/v0.2.2...v0.3.0) (2026-11-26)


### ⚠ BREAKING CHANGES

* **parent-child:** make seqnum_parent and seqnum_all_parents identical on every platform

### Features

* **ci:** test doc examples against the WASM build in wasm-sqllogictest ([9ab1c90](https://github.com/am2222/duckdb-dggs/commit/9ab1c90ff441e7edeb97c60a27b5f68cc72d7cd8))
* **dggrid:** upgrade to DGGRID v9.31 with QUADTREE and WGS84 geodesics ([#35](https://github.com/am2222/duckdb-dggs/issues/35)) ([e073e2e](https://github.com/am2222/duckdb-dggs/commit/e073e2e598e1c9f7d4f3016ae83d00da32f8913f))
* **docs:** run every doc example live in DuckDB-WASM with a /wasm-status page ([9ab1c90](https://github.com/am2222/duckdb-dggs/commit/9ab1c90ff441e7edeb97c60a27b5f68cc72d7cd8))
* **geodesy:** add datum argument to geo_distance_km and geo_azimuth_deg ([e073e2e](https://github.com/am2222/duckdb-dggs/commit/e073e2e598e1c9f7d4f3016ae83d00da32f8913f))


### Bug Fixes

* **parent-child:** make seqnum_parent and seqnum_all_parents identical on every platform ([9ab1c90](https://github.com/am2222/duckdb-dggs/commit/9ab1c90ff441e7edeb97c60a27b5f68cc72d7cd8))
* **parent-child:** stop seqnum_parent and seqnum_all_parents from failing on aperture sequences that mix 7 with 3 or 4 ([9ab1c90](https://github.com/am2222/duckdb-dggs/commit/9ab1c90ff441e7edeb97c60a27b5f68cc72d7cd8))

## [0.2.2](https://github.com/am2222/duckdb-dggs/compare/v0.2.1...v0.2.2) (2026-11-05)


### Features

* **dggrid:** upgrade to DGGRID v9.15.1 and drop edge workarounds ([d43019a](https://github.com/am2222/duckdb-dggs/commit/d43019a847324c3a81786714ef9907fa81808c8e))
* **dggrid:** upgrade to DGGRID v9.2 and drop quad-edge workaround ([9c9d3eb](https://github.com/am2222/duckdb-dggs/commit/9c9d3ebf97b6e9ffe89117b5594ce7d654486dee))

## [0.2.1](https://github.com/am2222/duckdb-dggs/compare/v0.2.0...v0.2.1) (2026-11-04)


### Features

* add an edge_crossings option to seqnum_to_boundary ([522604e](https://github.com/am2222/duckdb-dggs/commit/522604e1d4a5d70df54d37b892041ebab1919fae))
* add an edge_crossings option to seqnum_to_boundary ([6ebf638](https://github.com/am2222/duckdb-dggs/commit/6ebf6381f3725b73f76b6f58e835334141042f99))
* add an edge_crossings option to seqnum_to_boundary ([d260fc7](https://github.com/am2222/duckdb-dggs/commit/d260fc7e8123a4d29bf839ccd0adeb35ed25664d))
* **dggrid:** upgrade to DGGRID v9.15 ([522604e](https://github.com/am2222/duckdb-dggs/commit/522604e1d4a5d70df54d37b892041ebab1919fae))
* **dggrid:** upgrade to DGGRID v9.15 ([6ebf638](https://github.com/am2222/duckdb-dggs/commit/6ebf6381f3725b73f76b6f58e835334141042f99))
* **dggrid:** upgrade to DGGRID v9.15 ([d260fc7](https://github.com/am2222/duckdb-dggs/commit/d260fc7e8123a4d29bf839ccd0adeb35ed25664d))


### Bug Fixes

* give points on quad edges and icosahedron vertices in ISEA4T and ISEA4D a nearby cell ([522604e](https://github.com/am2222/duckdb-dggs/commit/522604e1d4a5d70df54d37b892041ebab1919fae))
* give points on quad edges and icosahedron vertices in ISEA4T and ISEA4D a nearby cell ([6ebf638](https://github.com/am2222/duckdb-dggs/commit/6ebf6381f3725b73f76b6f58e835334141042f99))
* give points on quad edges and icosahedron vertices in ISEA4T and ISEA4D a nearby cell ([d260fc7](https://github.com/am2222/duckdb-dggs/commit/d260fc7e8123a4d29bf839ccd0adeb35ed25664d))
* map a pole point to the same cell whatever its longitude ([522604e](https://github.com/am2222/duckdb-dggs/commit/522604e1d4a5d70df54d37b892041ebab1919fae))
* map a pole point to the same cell whatever its longitude ([6ebf638](https://github.com/am2222/duckdb-dggs/commit/6ebf6381f3725b73f76b6f58e835334141042f99))
* map a pole point to the same cell whatever its longitude ([d260fc7](https://github.com/am2222/duckdb-dggs/commit/d260fc7e8123a4d29bf839ccd0adeb35ed25664d))
* raise an error for quads 0 and 11 in triangle and diamond grids ([522604e](https://github.com/am2222/duckdb-dggs/commit/522604e1d4a5d70df54d37b892041ebab1919fae))
* raise an error for quads 0 and 11 in triangle and diamond grids ([6ebf638](https://github.com/am2222/duckdb-dggs/commit/6ebf6381f3725b73f76b6f58e835334141042f99))
* raise an error for quads 0 and 11 in triangle and diamond grids ([d260fc7](https://github.com/am2222/duckdb-dggs/commit/d260fc7e8123a4d29bf839ccd0adeb35ed25664d))
* raise DGGRID errors as query errors instead of exiting the DuckDB process ([522604e](https://github.com/am2222/duckdb-dggs/commit/522604e1d4a5d70df54d37b892041ebab1919fae))
* raise DGGRID errors as query errors instead of exiting the DuckDB process ([6ebf638](https://github.com/am2222/duckdb-dggs/commit/6ebf6381f3725b73f76b6f58e835334141042f99))
* raise DGGRID errors as query errors instead of exiting the DuckDB process ([d260fc7](https://github.com/am2222/duckdb-dggs/commit/d260fc7e8123a4d29bf839ccd0adeb35ed25664d))

## [0.2.0](https://github.com/am2222/duckdb-dggs/compare/v0.1.11...v0.2.0) (2026-10-25)


### ⚠ BREAKING CHANGES

* the extension only builds against DuckDB v2.0; v1.5 is no longer supported. The dggs_params struct has a new 9th field `datum`, so a hand-built 8-field struct must add it. DGGRID v9.1's exact ISEA constants move cell centres on the equator by about 1e-9 degrees, which can change results for points exactly on a cell edge (e.g. polygon_to_seqnums on a polygon edged at the equator).

### Features

* add dggs_preset for DGGRID's named grids ([abfff8f](https://github.com/am2222/duckdb-dggs/commit/abfff8fee92fe0bf828e13a4ce871820ead5632d))
* add IVEA and GNOMONIC projections and a WGS84 datum to dggs_params ([abfff8f](https://github.com/am2222/duckdb-dggs/commit/abfff8fee92fe0bf828e13a4ce871820ead5632d))
* add seqnum_to_index_string and index_string_to_seqnum ([abfff8f](https://github.com/am2222/duckdb-dggs/commit/abfff8fee92fe0bf828e13a4ce871820ead5632d))
* **ci:** add WASM tests for DuckDB extension using sqllogictest ([654a21d](https://github.com/am2222/duckdb-dggs/commit/654a21d2f813ce138cc21ed53f63e436b3b9848f))
* **duckdb:** add helpers for function registration with DuckDB v2 ([7943f70](https://github.com/am2222/duckdb-dggs/commit/7943f7076f42b749d1c05c4132e8b59c71d4750f))
* **test:** add WGS84 geodetic input tests for geo_to_seqnum function ([8915621](https://github.com/am2222/duckdb-dggs/commit/891562130bf22d939bbb0833ac37989c61081a6b))
* upgrade to DGGRID v9.1 and DuckDB v2.0.0, drop DuckDB v1.5 support ([abfff8f](https://github.com/am2222/duckdb-dggs/commit/abfff8fee92fe0bf828e13a4ce871820ead5632d))


### Bug Fixes

* raise an error for an unknown projection instead of exiting ([abfff8f](https://github.com/am2222/duckdb-dggs/commit/abfff8fee92fe0bf828e13a4ce871820ead5632d))

## [0.1.11](https://github.com/am2222/duckdb-dggs/compare/v0.1.10...v0.1.11) (2026-10-18)


### Features

* add DGLIB patching for DGGRID v9 compatibility in CMake ([14a1358](https://github.com/am2222/duckdb-dggs/commit/14a13580c002f4d08490be422d291a7055758911))
* **cmake:** add force-include for DgHierNdx.h in dglib sources ([af7f87e](https://github.com/am2222/duckdb-dggs/commit/af7f87ec984b20a6ba032fe5c9eb1bed5e886c60))
* **coverage:** add polygon_to_seqnums, every cell whose centre lies inside a POLYGON or MULTIPOLYGON ([dad9882](https://github.com/am2222/duckdb-dggs/commit/dad9882958330bbf10a04ae4ae31066eee309de0))
* **geodesy:** add geo_distance_km and geo_azimuth_deg, great-circle distance and initial bearing between points ([dad9882](https://github.com/am2222/duckdb-dggs/commit/dad9882958330bbf10a04ae4ae31066eee309de0))
* **hierarchy:** add seqnum_index_parent and seqnum_index_children, the parent and children in the grid's Z3 / ZOrder / Z7 indexing hierarchy (DGGRID v9 indexing parent/children) ([dad9882](https://github.com/am2222/duckdb-dggs/commit/dad9882958330bbf10a04ae4ae31066eee309de0))
* **neighbors:** add seqnum_k_ring, the cell plus every cell within k neighbor steps ([dad9882](https://github.com/am2222/duckdb-dggs/commit/dad9882958330bbf10a04ae4ae31066eee309de0))
* **stats:** add seqnum_cell_area_km, the true spherical area of a single cell ([dad9882](https://github.com/am2222/duckdb-dggs/commit/dad9882958330bbf10a04ae4ae31066eee309de0))
* upgrade to DGGRID v9.03b, build against DuckDB v2.0, add coverage and index-hierarchy functions ([dad9882](https://github.com/am2222/duckdb-dggs/commit/dad9882958330bbf10a04ae4ae31066eee309de0))


### Bug Fixes

* raise an error for out-of-range sequence numbers instead of crashing the DuckDB process ([dad9882](https://github.com/am2222/duckdb-dggs/commit/dad9882958330bbf10a04ae4ae31066eee309de0))
* **release:** stamp repo.variegata instead of ref_next in the community-extensions description.yml ([dad9882](https://github.com/am2222/duckdb-dggs/commit/dad9882958330bbf10a04ae4ae31066eee309de0))

## [0.1.10](https://github.com/am2222/duckdb-dggs/compare/v0.1.9...v0.1.10) (2026-09-25)


### Features

* **compat:** add WithParameterNames function for parameter naming ([6026e6a](https://github.com/am2222/duckdb-dggs/commit/6026e6a54fc49f638dd3920cc2520780ffb30dd4))
* **igeo7:** enhance function registration with detailed metadata ([f6c693a](https://github.com/am2222/duckdb-dggs/commit/f6c693a8d7664bb0272593b92d7c6aa539ad01a0))
* **tests:** add WASM deployed test workflow and patch for tester ([10002c7](https://github.com/am2222/duckdb-dggs/commit/10002c7e12bb67d2ad05bfc234b75536de276ff5))


### Bug Fixes

* **release:** update description.yml to include ref_next for upstream build ([7622545](https://github.com/am2222/duckdb-dggs/commit/762254577bd39c01e72bac342a9677d66defa739))

## [0.1.9](https://github.com/am2222/duckdb-dggs/compare/v0.1.8...v0.1.9) (2026-09-07)


### Bug Fixes

* update references from RELEASE_PLEASE_TOKEN to RELEASE_PAT in workflows and documentation ([7886761](https://github.com/am2222/duckdb-dggs/commit/788676191846f613d71600e977b208d815cc173c))

## [0.1.8](https://github.com/am2222/duckdb-dggs/compare/v0.1.7...v0.1.8) (2026-06-26)


### Features

* **tests:** add WASM testing script and update Makefile for local tests ([ff39141](https://github.com/am2222/duckdb-dggs/commit/ff39141bde99a1614cc1795256bd626bc1671982))


### Bug Fixes

* **tests:** ensure compatibility with spatial builds by casting indices ([0b24be0](https://github.com/am2222/duckdb-dggs/commit/0b24be0d3eb890b5adf547666b2bdf2ce5eff132))
* update DuckDB version and CI tools in the main distribution pipeline ([bff3d87](https://github.com/am2222/duckdb-dggs/commit/bff3d87413a0daa36437af2eceb523c173347a99))
* update DuckDB version to v1.5-variegata in CI workflows and release notes ([85ea984](https://github.com/am2222/duckdb-dggs/commit/85ea984c459d1abedd8f769bf676b5379045db45))

## [0.1.7](https://github.com/am2222/duckdb-dggs/compare/v0.1.6...v0.1.7) (2026-05-02)


### Features

* added igeo7_geo_to_authalic and igeo7_authalic_to_geo ([8a899af](https://github.com/am2222/duckdb-dggs/commit/8a899af8b5d3e1c599229f7286a3fd1caba25e56))


### Bug Fixes

* set submodule untrackable ([459a659](https://github.com/am2222/duckdb-dggs/commit/459a659b6165eccff616e6decff423a47224404d))

## [0.1.6](https://github.com/am2222/duckdb-dggs/compare/v0.1.5...v0.1.6) (2026-04-25)


### Features

* add igeo7_duckdb submodule for enhanced functionality ([177b719](https://github.com/am2222/duckdb-dggs/commit/177b7199c0c274b7846f2daff1fa02c86348bd79))
* Add IGEO7/Z7 bit-level functions to duck_dggs extension ([d8c4122](https://github.com/am2222/duckdb-dggs/commit/d8c4122dfd61e12256914c3d218e64f9eb06b61b))
* Update extension version and enhance IGEO7/Z7 documentation with new functions ([1b99a0b](https://github.com/am2222/duckdb-dggs/commit/1b99a0b98225d79e6c02d5b316a0479b199a2ca0))
* Update README and tests with IGEO7/Z7 bit-level operations ([1f2f5ae](https://github.com/am2222/duckdb-dggs/commit/1f2f5ae83f9d6b47d6875c3fbed37873b895581c))

## [0.1.5](https://github.com/am2222/duckdb-dggs/compare/v0.1.4...v0.1.5) (2026-04-15)


### Bug Fixes

* Define DUCKDB_EXTENSION_DUCK_DGGS_LINKED_LIBS for Emscripten compatibility ([779352a](https://github.com/am2222/duckdb-dggs/commit/779352a6b03f372c4c312d17165eb30e07d18633))

## [0.1.4](https://github.com/am2222/duckdb-dggs/compare/v0.1.3...v0.1.4) (2026-04-11)


### Features

* Add DgZ3StringRF header inclusion for compatibility with MSVC ([e1c4889](https://github.com/am2222/duckdb-dggs/commit/e1c48897bc91f38304e8dd629d7759b29b99f629))
* Add support for aperture sequences and enhance DGGS functionality ([ff4b767](https://github.com/am2222/duckdb-dggs/commit/ff4b767ba537554036ad05f6e9773444dabf991e))
* Add VitePress configuration and SVG assets for documentation ([dca843d](https://github.com/am2222/duckdb-dggs/commit/dca843d50e9c0d94b357fb3739340c50f8b48074))
* Enhance DGGS functionality with new transformation methods and extensive test coverage ([fe048cd](https://github.com/am2222/duckdb-dggs/commit/fe048cde59ff753d6973035511a21295d2d184b2))
* Include DgZOrderStringRF header for MSVC compatibility ([a0ca21b](https://github.com/am2222/duckdb-dggs/commit/a0ca21bbb1bd949ee75ca8b1110e39312a6bd02b))
* Update documentation and version to 0.1.4, add new grid statistics and neighbor functions ([cbf23ee](https://github.com/am2222/duckdb-dggs/commit/cbf23ee92ab30c804d6ffdb583558e4111d3b1bd))


### Bug Fixes

* Clean up code formatting and improve readability in dggrid_transform and duck_dggs_extension ([6bf7a14](https://github.com/am2222/duckdb-dggs/commit/6bf7a14b953766cdd0f578c91a582b1a48177ae4))
* Improve code formatting in dggrid_transform.cpp for better readability ([7108754](https://github.com/am2222/duckdb-dggs/commit/710875432b6ba70b602629a11c9494e9dc424393))
* Standardize include formatting in dggrid_transform.cpp for consistency ([5426c32](https://github.com/am2222/duckdb-dggs/commit/5426c324a22046726a8cf88a99dbc8d0b8f7a89d))

## [0.1.3](https://github.com/am2222/duckdb-dggs/compare/v0.1.2...v0.1.3) (2026-04-06)


### Features

* Implement seqNumToBoundary function and associated WKB output ([28c81ad](https://github.com/am2222/duckdb-dggs/commit/28c81ad408ce97c98bd201ba103bc4546976573e))


### Bug Fixes

* Add description.yml for duck_dggs extension metadata and documentation ([9dc8d08](https://github.com/am2222/duckdb-dggs/commit/9dc8d085a804db9bba96ef5c13684fc1e1ac03d9))

## [0.1.2](https://github.com/am2222/duckdb-dggs/compare/v0.1.1...v0.1.2) (2026-04-03)


### Features

* Add DGGS Function Reference documentation ([1d776fb](https://github.com/am2222/duckdb-dggs/commit/1d776fbf2891685dbbc458837333426e330808d8))


### Bug Fixes

* Improve code readability by formatting line continuation in GeoToProjTriFun ([9fe8340](https://github.com/am2222/duckdb-dggs/commit/9fe8340e4958dfabda3811669c069392fd044c7c))
* Update CI workflows to remove pull_request triggers and simplify concurrency groups ([2c18044](https://github.com/am2222/duckdb-dggs/commit/2c18044eafd2d77a5bb92d3a006b9bd52fa62578))
* Update CI workflows to remove pull_request triggers and simplify… ([8e80c5a](https://github.com/am2222/duckdb-dggs/commit/8e80c5aa063cdfe606779ffbd23f713d08b81ff5))
* Update CI.yml ([6c0b320](https://github.com/am2222/duckdb-dggs/commit/6c0b3204a39b394955cd95a38d15b834d126870e))
* Update MacOS runner version and remove unused includes in duck_dggs_extension ([459e290](https://github.com/am2222/duckdb-dggs/commit/459e29050b00ee42ab5f50533d2004dc83364982))

## [0.1.1](https://github.com/am2222/duckdb-dggs/compare/v0.1.0...v0.1.1) (2026-04-02)


### Features

* Add release configuration files for automated versioning and publishing ([a273d8d](https://github.com/am2222/duckdb-dggs/commit/a273d8d3b27f207b488b7e75422e40cc27631a0c))
* Update DuckDB extension for DGGRID integration ([c512f00](https://github.com/am2222/duckdb-dggs/commit/c512f002cc2303b173811a9a136594e8429af202))


### Bug Fixes

* Add missing token configuration for release-please action ([f7dbd3d](https://github.com/am2222/duckdb-dggs/commit/f7dbd3dea835b4059c2c8a6d3de9391dfddc45bf))
