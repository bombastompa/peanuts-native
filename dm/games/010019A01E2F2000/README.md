<!-- PEANUTS: Android profile and required shared fixes. -->
# Metroid Prime 4: Beyond (`010019A01E2F2000`)

## Status

Switch 1 update 1.1.0 (v131072). Manual testing on Odin 3 Portal covered roughly three hours of game progression, passing the first boss and continuing through several areas and saves at about 60 fps. Issues were fixed as they were encountered; gameplay with the fixes applied has remained stable, without recurring issues in the tested areas. Completion crashes, wrong scan-visor targets, translucent dark squares and material flicker were fixed in those areas. The player reports zone loading is mostly fixed after the sparse-volume row refinement. Areas beyond the approximately three hours tested remain unverified.

Initial scene loading still had long frames. After porting the changes onto dev at `9d4bd345256170e91435ca2f00575e7cb221b30a`, the player confirmed the clean APK and full normal compiler output work in a further quick gameplay test.

Tracing a large area-loading stutter led to shared improvements in partial texture decoding, staging memory use and sparse-volume uploads. Other games using these paths are likely to benefit too; cross-game performance gains have not yet been measured.

## Tested on

Odin 3 Portal, Adreno 830, 16 GB RAM, Android 15. Mr Purple T30 (26.3.0-T30-1.4.359) was used for most gameplay testing and worked well. Steven's V39 also appeared to work well. The Qualcomm system driver loaded the game successfully but had major visual issues.

A controlled completion test delayed the CPU completion owner eight times by 250 ms. The corrected runtime survived a 100-second copied-save run into a later area at about 60 fps. The original failure was an empty three-entry timing pool at `main+0x115a2c`, with free RAM. Test-only delays are excluded from the submitted runtime.

The sparse-volume tests compare actual uploaded pixels with a full decode, including mapping removal and clipped bands. For a synthetic changed page in a 1664x448 volume, row bands stage 0.8125 / 1.625 MiB instead of 5.6875 / 11.375 MiB for a full depth slab (DXT1 / BC6H). This is a staging-size measurement, not a measured sevenfold gameplay speedup.

## Builds

The remaining unmerged prerequisite is [#924](https://github.com/igawa6/peanuts-native/pull/924), whose required vertex interface-array handling is included in this branch. The sparse 3D layout change from [#926](https://github.com/igawa6/peanuts-native/pull/926) is already in the dev base.

The [nxnative profile](https://github.com/seedds/nxnative/tree/main/dm/games/010019A01E2F2000) supplies the engine survey and memory layout. SDK 19.3.15; modules `main`, `subsdk0`, `sdk`. The main build ID is `8275fbe1ec5191c279f3a943ad8524f4`; all module IDs are in [game.tsv](game.tsv). No fixed-address patch or title-specific host workaround is used.

The survey's 4 GB layout and 3.25 GB heap region are retained; the game raises its heap to about 3.16 GB. The Mac survey's resident-memory measurements are not Android measurements. Only update 1.1.0 was tested.

`MaterialArchive.arc` and the packs contain zstd-compressed SNVN records with 60-byte ADIR entries. The split produced 259,989 shaders and 129,972 vertex/pixel pairs, matching the source profile. A full on-device scan read all 146 shader-bearing files in 57 seconds and matched the profile tables byte for byte. The initial build validated 330,231 SPIR-V modules and took 73 minutes through translation, library writing and checking.

Fresh targeted and full scans with the current tools reproduced all five profile tables byte for byte: the map, facts, shader pairs, PSO pairs and file list. The targeted scan read 146 of 445 RomFS files in 174 seconds; the full scan read all 445 in 130 seconds. CPU sleep was prevented only during the latter run, so these timings are not a performance comparison.

The interpolation audit checked all 129,972 fragment shaders: 44,124 use input arrays, 27,346 disagree with their original headers, and 16,778 already agree. None had missing headers or unsupported mixed interpolation modes. This does not mean every affected material showed a visible defect.

The corrected normal compiler passed 185 sample shaders spanning all 119 affected interpolation maps and every stage present in the game: all 256 modules validate and the 48 unaffected entries are byte-identical. Extended gameplay used a separate diagnostic copy correcting all 27,346 affected shaders (42,299 validated modules); the other 232,643 entries were unchanged. That copy kept its original stamp and was explicitly selected for testing. Full normal compilation then completed all 259,989 shaders, and all 330,231 saved modules passed SPIR-V validation. Comparison against the original library changes the same 27,346 fragment entries and leaves all other 232,643 entries byte-identical. The normal output differs from the diagnostic correction in 27,314 affected entries; the player confirmed the normal output works in a further quick gameplay test. No same-output version alias is claimed.

Against the dev baseline, a sample of every 25th map key contains 15,611 entries after adding dependencies. Both builds validate 21,154 modules; 4,843 entry hashes differ (2,174 fragment and 2,669 vertex), with the shader ABI unchanged. Cross-game impact has not been measured.

## Found on this game

- [Shader-result allocations exhaust memory maps with RAM free](../../../docs/reference/memory.md#shader-result-allocations-exhaust-androids-memory-maps-with-ram-free): the allocator fix permits the full scan and build.
- [Retro SNVN records](../../../docs/reference/shaders.md#snvn-program-records-in-retro-studios-rfrm-forms): compressed streams, 60-byte entries and aligned control sections. Prime Remastered and Tropical Freeze tables also need refreshing when adopting the reader.
- [Completion polling](../../../docs/reference/nvn-objects.md#android-zero-timeout-polls-lag-behind-completed-gpu-work): publish completion only after its CPU writes.
- [Sparse volume uploads](../../../docs/reference/nvn-objects.md#sparse-volume-uploads-stall-area-loading-on-android): upload changed block rows, preserving texture contents.
- [Packed depth-stencil readback](../../../docs/reference/rendering.md#packed-depth-stencil-readback-on-android): return D24S8 depth in bits 31:8, stencil in bits 7:0, with aligned aspect copies.
- [Texture-builder swizzle getter](../../../docs/reference/nvn-objects.md#texture-builder-channel-getter-leaves-outputs-unset): return the stored channels; its separate visual effect was not isolated.
- [Combined handle tables](../../../docs/reference/shaders.md#a-table-of-handles-longer-than-the-translators-32-element-array-android): retain texture and sampler IDs beyond the translated 32-entry array.
- [Fragment interpolation](../../../docs/reference/shaders.md#indexed-fragment-inputs-lose-flat-interpolation): retain each input location's original mode; native and Python post-pass paths are covered.

## Open

- Agree with the maintainer on the generated 33 MB shader map; it is held in a separate local commit pending approval.
- Full current system-driver coverage, other games affected by shared fixes, later-game areas and base-game-only builds are untested.
- No alternate frame-rate caps are offered or measured. The game keeps its original pacing.
