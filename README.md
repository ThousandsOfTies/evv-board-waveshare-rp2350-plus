# evv-board-waveshare-rp2350-plus

Waveshare RP2350-Plus（`pico-sdk`）向けの基板定義と Renode シミュレーション構成です。

- `board.json`: 基板識別（`waveshare_rp2350_plus`）と公式資料の参照先
- `board.repl` / `renode.json`: Renode 用の基板モデル・構成
- `board_io.h` / `pico.cpp` / `CMakeLists.txt`: `pico-sdk` 向け I/O アダプター

## ピン配置（公式資料）

- [Waveshare Wiki: Pinout Definition](https://www.waveshare.com/wiki/RP2350-Plus#Pinout_Definition)
- [公式ピン配置図（JPG）](https://www.waveshare.com/w/upload/3/3c/680px-RP2350-Plus-details-inter.jpg)
- [Pico 2 互換ピン配置 PDF](https://files.waveshare.com/wiki/common/Pico-2-Pinout.pdf)
