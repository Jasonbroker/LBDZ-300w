# 狼兵电子 PD300W

[产品官网](https://jasonbroker.github.io/LBDZ-300w/) · [购买与联系](https://jasonbroker.github.io/LBDZ-300w/#module) · [外壳打印](https://jasonbroker.github.io/LBDZ-300w/#case) · [固件下载](https://jasonbroker.github.io/LBDZ-300w/firmware.html#download)

[<img src="docs/photos/pd300-studio.webp" alt="橙白外壳 PD300W 工作台实拍" width="560">](https://jasonbroker.github.io/LBDZ-300w/)

- 三路 USB、XT30 和 DC 输入输出。触屏可查看功率、电池和温度。
- 推荐搭配[狼兵电子 BQ40Z80 2–6S 有线保护板](https://jasonbroker.github.io/LBDZ-300w/#bq40z80)。只用机身和有线保护板无需蓝牙模块。
- 选装 CH582F 或 ESP32-C3 后，可用[微信小程序](https://jasonbroker.github.io/LBDZ-300w/firmware.html#wechat)监测和设置三路 USB。开放生态支持锂安 LABMS 和蚂蚁 BLE，蚂蚁目前只读。

## 购买与外壳

闲鱼搜店铺 **狼兵电子diy开发定制**，也可在 QQ 1 群 **882690994** 或 2 群 **856727394** 联系群主「风筝」。

[橙白外壳 3D 模型 · MakerWorld](https://makerworld.com.cn/zh/models/3476833-pd300w-san-lu-sheng-jiang-ya-kuai-chong-hong-ping) · [打印与装配说明](https://jasonbroker.github.io/LBDZ-300w/#case)

## Solis 非官方固件

| 需求 | 入口 |
| --- | --- |
| 日常使用、仪表盘与用电记录 | [正式版 v0.3.0+103](https://github.com/Jasonbroker/solis-300w/releases/tag/v0.3.0) · [点按演示](https://jasonbroker.github.io/LBDZ-300w/feature/) · [功能指南](https://jasonbroker.github.io/LBDZ-300w/firmware.html#features) |
| 试用合并后的开发版本 | [测试版 v0.3.1-beta.1+104](https://github.com/Jasonbroker/solis-300w/releases/tag/v0.3.1-beta.1) · [微信 1.4.2 与 CH582 分区升级](https://jasonbroker.github.io/LBDZ-300w/bluetooth.html#ota) |
| 回看经典界面 | [旧版 v0.2.2](https://github.com/Jasonbroker/solis-300w/releases/tag/v0.2.2) · [经典交互手册](https://jasonbroker.github.io/LBDZ-300w/manual.html) |
| 安装与升级 | [主板](https://jasonbroker.github.io/LBDZ-300w/bluetooth.html#install) · [蓝牙接线](https://jasonbroker.github.io/LBDZ-300w/bluetooth.html#wiring) · [手机绑定](https://jasonbroker.github.io/LBDZ-300w/bluetooth.html#control) · [模块升级](https://jasonbroker.github.io/LBDZ-300w/bluetooth.html#ota) |

公开的 `APP.BIN` 仅适用于原厂 BL，已安装 Next BL 请勿刷入。

## 站点维护

GitHub Pages 从本仓库 `main` 的 [docs](docs/) 发布。主板、蓝牙模块和小程序的开发代码在 [Solis 开发分支](https://github.com/Jasonbroker/solis-300w/tree/v0.3.0-beta)。

- [产品、购买与打印](docs/index.html)使用 [photos](docs/photos/) 实拍图。
- [固件与功能](docs/firmware.html)使用 [feature](docs/feature/) 仪表盘演示和 [wechat](docs/wechat/) 小程序截图。
- [安装与接线](docs/bluetooth.md)使用 [bluetooth](docs/bluetooth/) 图解。[经典手册](docs/manual.html)与[经典图文指南](docs/product.md)保留旧版说明。

站点迁自 [Solis 文档](https://github.com/Jasonbroker/solis-300w/tree/b9cf651/docs)，交互演示使用 [LVGL](docs/lvgl-license.txt)。
