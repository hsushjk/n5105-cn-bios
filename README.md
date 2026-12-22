# JK08001/AK2-PRO/Jasper Lake/N5105 小主机中文BIOS

---

<img width="975" height="640" alt="4c4a6efa3e53b6b00134e563f199ca5e" src="https://github.com/user-attachments/assets/1dcd25ec-ffde-4acc-8d9b-fe6c097874a7" />
<img width="1386.5" height="640" alt="0686e15a43af0db367ae1deee38e3f1e" src="https://github.com/user-attachments/assets/d24d00be-5767-4d55-9c50-507e812a35a5" />

---

## 一、与原厂差异

`0x3A0000–0x52FFFF` 的 FVMAIN 压缩载荷（约 1.4 MB）：内容为 BIOS 设置界面的中文字符串 + 中文字形包。其余全部与原厂逐字节相同。固件代码、ME 域、其余卷：未动

> bios中确实有很多隐藏选项，但没有什么恢复的意义。以转速调节为例：这台机器的EC永远不会和操作系统通信，因此设置的两种温度档位是无效的；其次设置回退转速也是无效的，最终会被EC接管。

---

## 二、中文翻译说明

- 中文字形 = Noto Sans CJK SC Medium（Google/Adobe，SIL OFL 1.1 开源许可），以 16px 点阵内嵌
- 共 3990 条界面字符串翻译为中文；业内专名依旧保留英文（TPM / ACPI / SATA / PCIe / USB / PCH / LTR / CNVi / ASPM 等）

---

## 三、刷入

- 建议备份一份自己的BIOS，用编程器或命令 `flashrom -p internal -r bak.bin`，然后：
- 编程器（CH341 等）：整片写入 `zh-cn.bin` 即刷入
- 系统内（以Linux为例）：以 root 执行：

```bash
flashrom -p internal -w zh-cn.bin
```

---

## 四、救砖 / 回滚

- 编程器（CH341 等）：整片写入 `bak.bin` 即完全回滚。
- 系统内（以Linux为例）：以 root 执行：

```bash
flashrom -p internal -w bak.bin
```
