# 基于基础模型的皮肤病变图像识别

《人工智能通识》综合设计 · 26级信息管理与信息系统2班第1组（杜政阳，学号 202625710204）

基于基础模型（DINOv2 / CLIP 冻结特征 + ConvNeXt / ResNet 等监督微调）的皮肤病变图像分类，数据为 HAM10000 / ISIC Archive 病灶级分组子集 9,652 张。

## 交付包下载

完整成品包（第三十轮终版，2026-12-18）为 2.52 GiB，超过 GitHub 单文件上限（Release 资产单文件 2 GiB），因此拆为两个分卷挂在 Release：

- Release 页面：https://github.com/tomorrozy/skin-lesion-recognition/releases/tag/v1.0.0

| 分卷文件 | 字节数 | SHA-256 |
|---|---|---|
| `skin-lesion-full-package-r30.zip.part1` | 1,400,000,000 | `2ee4a0ade878d8b966d8b1c1f586bab69e6fdafdfa4f9732102b307f86e84c09` |
| `skin-lesion-full-package-r30.zip.part2` | 1,306,314,788 | `013cadfd25dbba6d42edc0d112923e2d01faeee2448bc7d4655881a90d961cba` |

两个分卷按序拼接后即为原交付包（还原后请核对 MD5）：

- 文件名：`26级信息管理与信息系统2班第1组_202625710204_杜政阳_基于基础模型的皮肤病变图像识别.zip`
- 大小：2,706,314,788 字节（2.52 GiB），9,975 个条目，解压后 2,940,170,814 字节
- MD5：`f381b2053aa696720c9d97405b0a4bc6`

### 合并方法

Windows 命令提示符（cmd）或 PowerShell：

```bat
copy /b skin-lesion-full-package-r30.zip.part1+skin-lesion-full-package-r30.zip.part2 "26级信息管理与信息系统2班第1组_202625710204_杜政阳_基于基础模型的皮肤病变图像识别.zip"
```

Git Bash / Linux / macOS：

```bash
cat skin-lesion-full-package-r30.zip.part1 skin-lesion-full-package-r30.zip.part2 > "26级信息管理与信息系统2班第1组_202625710204_杜政阳_基于基础模型的皮肤病变图像识别.zip"
```

### 校验

合并后 MD5 应为 `f381b2053aa696720c9d97405b0a4bc6`：

```bat
certutil -hashfile "26级信息管理与信息系统2班第1组_202625710204_杜政阳_基于基础模型的皮肤病变图像识别.zip" MD5
```

```bash
md5sum "26级信息管理与信息系统2班第1组_202625710204_杜政阳_基于基础模型的皮肤病变图像识别.zip"
```

## 包内结构

- `01_报告/`：综合设计报告（DOCX）与打印版 PDF（110 页，65 张表、62 幅图）
- `02_代码与产物/`
  - `code/`：92 个 Python 脚本 + `requirements.txt`（复现链见报告附录 D）
  - `data/`：9,652 张分组图像（train 6,709 / val 1,449 / test 1,494）、划分表与元数据
  - `results/`：36 个检查点及评测、审计产物（含冻结概率缓存）
  - `weights/`：预训练骨干 DINOv2 ViT-S/14、OpenAI CLIP ViT-B/32
  - `NOTICE.txt`：数据来源、许可与使用边界

## 数据与使用边界

- 图像数据来自 ISIC Archive / HAM10000 子集，许可 CC BY-NC 4.0，仅限非商业研究与课程考核使用；再分发请保留出处与包内 `NOTICE.txt`。
- 外部评测集（ISIC 2018 Task3、Derm7pt、Fitzpatrick17k、PAD-UFES-20）原始图像未随包分发，包内仅保留其冻结预测概率。
- 全部图像为公开去标识数据；本仓库与交付包仅用于课程综合设计提交、答辩与学习。
