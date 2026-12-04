# ZWRT 自动编译

自动跟随上游 [fxfall/ZWRT](https://github.com/fxfall/ZWRT) 编译 ZTE ZX279133 固件。

## 工作方式

1. **每天 3 次自动检查上游**（北京时间 02:00 / 10:00 / 18:00）
2. 上游有新提交 → 自动编译
3. 上游无更新 → 十几秒结束，不浪费额度
4. 编译成功 → 发布 Release，标签为 `zwrt-<提交前8位>`
5. **旧 Release 全部保留**，可随时下载历史版本

## 下载固件

到 [Releases](../../releases) 页面，挑对应提交的版本，下载：

- `*-squashfs-sysupgrade.bin` — 刷机用
- `*-initramfs.itb` — 内存引导测试
- `sha256sums.txt` — 校验

## 手动触发

Actions → Build ZWRT Firmware → Run workflow

| 参数 | 说明 |
| --- | --- |
| `devices` | 机型，空格分隔。留空用默认 `zte_f7005mv3` |
| `force` | 勾上则上游无更新也重编 |

可用机型：

```
zte_f7005mv3      zte_g7615         zte_g7615av5      zte_g7615v2
zte_f7015uv3b     zte_f7615uv3b     star_sg350h       cmdc_hx5-9salite
zte_zxslc-sr1010  zte_zxslc-sr1010-max
skyworth_sk-d849n-cu                skyworth_sk-d840n
```

例：同时编三个机型

```
zte_f7005mv3 zte_g7615v2 zte_f7015uv3b
```

## 本地编译

需要自己在本机编时，用 WSL（不要在 Windows 侧）：

```bash
wsl -d Ubuntu-26.04
export PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/snap/bin
cd ~/work/ZWRT
~/scripts/build-zwrt.sh
```

> PATH 必须清洗。OpenWrt 的 `rules.mk` 会把 `/mnt/c/Program Files/...`
> 按空格拆成相对路径，导致 `find -execdir` 拒绝执行。

## 注意

- 仓库设为 Public，Actions 时长不受私有库 2000 分钟/月 限制
- 单次编译约 2~5 小时（首次），有 ccache 后 40~90 分钟
- 缓存 key 按机型 + 提交区分，避免不同机型互相污染
