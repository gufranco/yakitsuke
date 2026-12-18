# Changelog

## [1.7.2](https://github.com/gufranco/yakitsuke/compare/v1.7.1...v1.7.2) (2026-12-18)

### Bug Fixes

* **deps:** bump cross-spawn and semver ([0ab127d](https://github.com/gufranco/yakitsuke/commit/0ab127d05233a2809db90a9fe0bc20d47799ecba))
* **test:** drop the comma ffprobe 8 appends ([ff0bd44](https://github.com/gufranco/yakitsuke/commit/ff0bd44ddad0f0c2893bae4b0ecb7a3a88424721))
* **test:** read stream lines one stream at a time ([152c1f8](https://github.com/gufranco/yakitsuke/commit/152c1f8ee33ce8ce51d609be1caf9c7a799804a3))

## [1.7.1](https://github.com/gufranco/yakitsuke/compare/v1.7.0...v1.7.1) (2026-11-11)


### Bug Fixes

* list stat in doctor ([90f5d4f](https://github.com/gufranco/yakitsuke/commit/90f5d4f2cef3c642d782da14df3a62f9b1865fc9))
* read file sizes past 4 GiB under BusyBox ([f8d0c08](https://github.com/gufranco/yakitsuke/commit/f8d0c081f83245e4eccaa400aa0e095659616a73))
* size a file whose name starts with a dash ([483bfba](https://github.com/gufranco/yakitsuke/commit/483bfba4b34f6ab81fd29d91d1a116461d4e9f67))

# [1.7.0](https://github.com/gufranco/yakitsuke/compare/v1.6.0...v1.7.0) (2026-11-05)


### Features

* draw the terminal interface with gum ([30927a9](https://github.com/gufranco/yakitsuke/commit/30927a9ccfaf849c0894b28c16b06ae94d9139d0))

# [1.6.0](https://github.com/gufranco/yakitsuke/compare/v1.5.0...v1.6.0) (2026-11-02)


### Bug Fixes

* retry removing the working folder ([cbefdc9](https://github.com/gufranco/yakitsuke/commit/cbefdc9238586b791b9528e39c2fd1babece37f5))


### Features

* fill each Super Video CD disc ([7199cf3](https://github.com/gufranco/yakitsuke/commit/7199cf34a2d1cfc5c5871568ba7225b1795ff680))
* keep interlaced fields on Super Video CD ([41fbb10](https://github.com/gufranco/yakitsuke/commit/41fbb10166327061e2fd90077928a0fe8ee53129))
* keep NTSC film at 23.976 on Super Video CD ([7efb05b](https://github.com/gufranco/yakitsuke/commit/7efb05b127aeca49b88dba7687acdebafc8924da))
* pick Super Video CD defaults by measurement ([9308be7](https://github.com/gufranco/yakitsuke/commit/9308be70ae18fc41401c1a5f3b562c8f3bc763d1))
* write Super Video CD images ([f4978dd](https://github.com/gufranco/yakitsuke/commit/f4978dd7adff3c5986ee4eb8cb39d29cf2921335))

# [1.5.0](https://github.com/gufranco/yakitsuke/compare/v1.4.1...v1.5.0) (2026-11-02)


### Features

* fill the frame by cropping by default ([80da6cb](https://github.com/gufranco/yakitsuke/commit/80da6cb6b13c25d551ed38191e9b651d26ed1e78))

## [1.4.1](https://github.com/gufranco/yakitsuke/compare/v1.4.0...v1.4.1) (2026-11-02)


### Bug Fixes

* read BusyBox from any line of its answer ([2367b3c](https://github.com/gufranco/yakitsuke/commit/2367b3cc4defb61f1e130938a38ab730c390b04f))

# [1.4.0](https://github.com/gufranco/yakitsuke/compare/v1.3.0...v1.4.0) (2026-10-30)


### Bug Fixes

* build each disc image in a staging folder ([f59a1f6](https://github.com/gufranco/yakitsuke/commit/f59a1f6e52e8bc013872fb8e655f4defa23d1e8e))
* encode audio when ffmpeg lacks libsoxr ([c28f5fb](https://github.com/gufranco/yakitsuke/commit/c28f5fba01e5a4ad62d7f1200414c27fd4f78193))


### Features

* print the result as JSON with --json ([a40687e](https://github.com/gufranco/yakitsuke/commit/a40687e7d5237865fc878080f4855d300186afb2))

# [1.3.0](https://github.com/gufranco/yakitsuke/compare/v1.2.0...v1.3.0) (2026-10-29)


### Features

* fit terminal output in 80 columns ([c580a1e](https://github.com/gufranco/yakitsuke/commit/c580a1e2f7c9f4e9ad53ea770db4f462a282027a))

# [1.2.0](https://github.com/gufranco/yakitsuke/compare/v1.1.0...v1.2.0) (2026-10-27)


### Features

* **doctor:** name the flavor of each core tool ([3543045](https://github.com/gufranco/yakitsuke/commit/35430456d0f0bc2347b04aa2dba06cd2d7e6f2d7))

# [1.1.0](https://github.com/gufranco/yakitsuke/compare/v1.0.0...v1.1.0) (2026-10-27)


### Features

* **cli:** follow the family command-line contract ([b01e39b](https://github.com/gufranco/yakitsuke/commit/b01e39bb5a7d79dd1d265c5a753a3662175e1623))

# 1.0.0 (2026-10-27)


### Bug Fixes

* **subs:** pass styles to awk via the environment ([6a29771](https://github.com/gufranco/yakitsuke/commit/6a297719f4bccf62bb4ba54cbeb6379e895288ce))


### Features

* author Video CD images from any video ([59c6b55](https://github.com/gufranco/yakitsuke/commit/59c6b55794a8db26cd0e04bf272cd0feab45d377))
