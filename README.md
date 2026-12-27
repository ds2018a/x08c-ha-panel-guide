# 小爱触屏音箱 8（X80C / X08C · MT8167）刷机与 HA 面板安装教程

> 本教程根据 2026-12-25 ~ 2026-12-27 实机完整操作记录整理，所有命令、扇区参数与验证结果均来自本机实测。
> 适用范围：Redmi 小爱触屏音箱 8，型号 X80C / X08C，MT8167，Android 9，system-as-root。
> 目标结果：V2.0 稳定开机 → HA 面板常驻桌面 + 下滑进设置 → 米家/小爱可用 → 无线 ADB 重启不丢 → HA 语音播报（SendSpin）。

---

## 目录

1. [适用设备与最终状态](#1-适用设备与最终状态)
2. [准备工作：驱动、工具、固件、备份](#2-准备工作驱动工具固件备份)
3. [进入 BROM 与连接排错](#3-进入-brom-与连接排错)
4. [BL 硬件解锁（SEJ / HACC）](#4-bl-硬件解锁sej--hacc)
5. [刷 V2.0 固件并解决卡 logo](#5-刷-v20-固件并解决卡-logo)
6. [安装 HA 面板与自动配置管理员令牌](#6-安装-ha-面板与自动配置管理员令牌)
7. [开启重启后仍可用的无线 ADB](#7-开启重启后仍可用的无线-adb)
8. [保留「下滑点设置」入口](#8-保留下滑点设置入口)
9. [恢复米家与小爱，接入 HA 语音播报](#9-恢复米家与小爱接入-ha-语音播报)
10. [一键验收清单](#10-一键验收清单)
11. [故障速查与回滚](#11-故障速查与回滚)
12. [关键文件索引](#12-关键文件索引)

---

## 1. 适用设备与最终状态

| 项目 | 值 |
| --- | --- |
| 设备 | Redmi 小爱触屏音箱 8（X80C / X08C，MT8167，Android 9） |
| 本机标识 | `<设备USB路径>`，无线 IP `<音箱IP>` |
| HA 服务 | `http://<HA_IP>:8123` |
| 固件 | `X80C固件-V2.0.7z` 解出的 `system_ab.bin` / `vendor_ab.bin` + **原厂 boot.bin** |
| HA 面板 | `com.x08c.hapanel` 1.6.25（正式签名 release） |
| 无线 ADB | `<音箱IP>:5555`，重启后约 12～35 秒自动恢复 |
| 语音播报 | 官方 SendSpinDroid 2.0.0 + Music Assistant，HA 实体 `media_player.x08c_3` |
| 未安装 | **未装 Magisk**，无需 root |

> ⚠️ 刷机与 BL 解锁会清空数据并可能失去保修；不同硬件版本/批次的固件不可混刷。开始前务必完成全分区备份。

---

## 2. 准备工作：驱动、工具、固件、备份

### 2.1 硬件

- 一根能传数据的 USB 线（优先插主板后置 USB 口，不要用无数据能力的充电线/Hub）
- 音箱 DC 电源（BROM 时序需要）
- 确认电源键、音量＋键回弹正常（按键卡滞会让设备一直停在 BROM 或反复重启）

### 2.2 Windows 驱动与 libusb 冲突处理

1. 安装 MTK 驱动：**SmartPhoneDriver**（Preloader / VCOM / DA 综合驱动）。
2. 若系统装过 **UsbDk 1.0.22**，Win11 下会出现 `Couldn't get device configuration`，导致 mtkclient 始终连不上 BROM。
3. 本机解决办法：对 `mtkclient/Windows/libusb-1.0.dll` 的 `libusb_set_option` 入口打 3 字节补丁 `31 c0 c3`（xor eax,eax; ret），使 libusb 跳过 UsbDk 后端。
   校验方式：

```bash
python -c "p=r'<刷机工作目录>/mtkclient/Windows/libusb-1.0.dll'; d=open(p,'rb').read(); print(len(d), d.count(b'\x31\xc0\xc3'))"
# 预期：文件大小 166912，补丁序列出现 1 次
```

> 也可以直接卸载 UsbDk；打补丁的好处是不影响其他依赖 UsbDk 的软件。

### 2.3 软件与文件清单

| 用途 | 路径 |
| --- | --- |
| 刷机工具 | `<刷机工作目录>/`（含 `mtk.py`、`mtkclient/`） |
| DA 加载器 | `mtkclient/Loader/MTK_ZZ_AllInOne_DA_2022.bin`（**必须用完整 2022 DA2**） |
| 固件压缩包 | `<固件目录>/X80C固件-V2.0.7z` |
| 解出的分区 | `v2_firmware/`：`boot_ab_root.bin`、`system_ab.bin`、`vendor_ab.bin` |
| 原厂 boot | `stock_boot/Payload_Dumber_x64/payload_output/boot.bin` |
| HA 面板 APK | `work/android-build/app/outputs/apk/release/app-release.apk`（正式签名） |
| SendSpin 客户端 | `work/SendSpinDroid-v2.0.0.apk` |
| ADB | Android SDK `platform-tools/adb.exe` |

### 2.4 第一步永远是备份原机分区

进 BROM 后用 DA 读回所有分区，保存到 `backup_X08C/`：

```text
gpt.bin  proinfo.bin  nvram.bin  persist.bin  seccfg.bin
lk_a.bin  lk_b.bin  tee_a.bin  tee_b.bin  logo.bin
dtbo_a.bin  dtbo_b.bin  dkb.bin  kb.bin  para.bin
expdb.bin  frp.bin  metadata.bin
```

其中 `seccfg.bin` 是解锁前的原始安全配置，`gpt.bin` 与 `nvram.bin` 是救砖关键，务必留存。

---

## 3. 进入 BROM 与连接排错

### 3.1 USB 枚举识别

| VID:PID | 含义 |
| --- | --- |
| `0E8D:0003` | BROM（MT65xx Preloader / 刷机入口） |
| `0E8D:2000` / `0E8D:2001` | Preloader / DA 握手阶段 |
| `0E8D:2008` | 已正常进系统，仅 MTP（WPD 设备，`<设备USB路径>`） |
| `0E8D:201C` / `0E8D:201D` | USB ADB 接口（正常调试模式） |

### 3.2 BROM 按键时序（实测有效）

```text
1. 彻底断电，拔掉 USB 线
2. 按住「电源键 + 音量＋」不要松
3. 插入 USB 线
4. 插入 DC 电源
5. 约 5 秒后彻底松开两个按键
6. 设备管理器应出现 MT65xx Preloader / 0E8D:0003
```

> 若按键回弹不良，可能一插电就进正常系统或一直停在 BROM。反复异常时先确认按键物理状态，再彻底断电冷启动。

### 3.3 常驻监听脚本

刷机窗口只有十几秒，建议先启动监听脚本，看到 `0E8D` 就自动执行后续步骤。模板（以 `wait_brom_patch_adbd_restart.py` 为例）：

```python
import os, subprocess, sys, time
import usb.core, usb.backend.libusb1

dll = os.path.abspath("mtkclient/Windows/libusb-1.0.dll")
backend = usb.backend.libusb1.get_backend(find_library=lambda x: dll)
while True:
    try:
        dev = usb.core.find(idVendor=0x0E8D, backend=backend)
    except Exception:
        dev = None
    if dev is not None and dev.idProduct in (0x0003, 0x2000, 0x2001):
        time.sleep(1.5)
        # 1) 先用 mtk.py + 2022 DA 建链，生成 .state
        # 2) 再运行目标 DA 脚本（刷写/解锁/补丁）
        break
    time.sleep(0.3)
```

先做 DA 建链：

```bash
python mtk.py --loader mtkclient/Loader/MTK_ZZ_AllInOne_DA_2022.bin script just_connect.txt
```

---

## 4. BL 硬件解锁（SEJ / HACC）

本机 MT8167 走硬件签名解锁，核心是 **2022 完整 DA2 + DA Extensions 在 `0x68000000` 启用**，然后由 SEJ AES128-CBC / HACC 生成合法的 `seccfg`。

### 4.1 DA 扩展初始化（所有后续脚本的公共头部）

```python
loader = os.path.abspath("mtkclient/Loader/MTK_ZZ_AllInOne_DA_2022.bin")
config = MtkConfig(logging.INFO)
config.loader = loader
config.init_hwcode(0x8167)
config.hwver = 0xcb00
config.swver = 0x1
config.gpt_settings = GptSettings(0, 0, 0)
mtk = Mtk(config=config, loglevel=logging.INFO)
dh = DaHandler(mtk, logging.INFO)
mtk = dh.connect(mtk, ".")

da = mtk.daloader.da
xft = mtk.daloader.xft
da.daconfig.setup()
r2 = da.daconfig.da_loader.region[2]
with open(loader, "rb") as f:
    f.seek(r2.m_buf)
    da2 = bytearray(f.read(r2.m_len))
da2 = xft.patch_da2(da2)
da.daconfig.da2 = da2
assert da.get_ram_info() is not None

daextdata = xft.patch()
assert daextdata is not None
ok = da.boot_to(addr=0x68000000, da=daextdata, display=True, timeout=0.5)
ret = da.send_devctrl(XCmd.CUSTOM_ACK)
status = da.status()
assert ok and ret and status == 0 and unpack("<I", ret)[0] == 0xA1A2A3A4
da.daext = True
print("EXTENSIONS ENABLED AT 0x68000000")
```

关键校验：返回 `A1A2A3A4`，日志出现 `Sej - AES128 CBC - HACC terminate`、`SecCfgV4 - DEBUG expected=...`。如果报 `DA Extensions failed to enable` 或 `Wrong magic`，说明 DA2 不完整或握手时序不对，见第 11 节。

### 4.2 写回解锁后的 seccfg

```text
原机备份：backup_X08C/seccfg.bin（262144 字节）
解锁镜像：backup_X08C/seccfg_unlocked.bin（262144 字节）
写入位置：sector 115712，sector count 512（即 0x40000 字节）
回读校验：backup_X08C/seccfg_verify.bin 与 seccfg_unlocked.bin 一致
lock_state：0x1（locked）→ 0x3（unlocked）
```

日志确认：`Wrote ...\seccfg_unlocked.bin to sector 115712 with sector count 512.`
若提示 `Device has is either already unlocked or algo is unknown`，说明已解锁，无需重复写。

---

## 5. 刷 V2.0 固件并解决卡 logo

### 5.1 分区映射（**成败关键**）

| 分区 | 镜像 | 说明 |
| --- | --- | --- |
| `boot_a`, `boot_b` | **`stock_boot/Payload_Dumber_x64/payload_output/boot.bin`** | 必须用原厂 boot；**不要用 `boot_ab_root.bin`** |
| `system_a`, `system_b` | `v2_firmware/system_ab.bin` | V2.0 主系统（system-as-root，主 `/init.rc` 在这里） |
| `vendor_a`, `vendor_b` | `v2_firmware/vendor_ab.bin` | V2.0 vendor |
| `userdata` | 擦除重建 | 避免旧数据/旧 persist 属性导致卡 logo |

### 5.2 执行刷写（DA 扩展已启用）

```python
fw = os.path.abspath("v2_firmware")
parts = ["boot_a", "boot_b", "system_a", "system_b", "vendor_a", "vendor_b"]
files = [
    os.path.abspath("stock_boot/Payload_Dumber_x64/payload_output/boot.bin"),
    os.path.abspath("stock_boot/Payload_Dumber_x64/payload_output/boot.bin"),
    os.path.join(fw, "system_ab.bin"),
    os.path.join(fw, "system_ab.bin"),
    os.path.join(fw, "vendor_ab.bin"),
    os.path.join(fw, "vendor_ab.bin"),
]
dh.da_write(parttype="user", filenames=files, partitions=parts)
dh.da_erase(partitions=["userdata"], parttype="user")
da.set_reset_key(0)
da.shutdown(async_mode=0, dl_bit=0, bootmode=da.ShutDownModes.HOME_SCREEN)
```

参考脚本：`flash_stock_boot_live.py`、`flash_v2_live.py`、`wipe_userdata_live.py`，以及自动守候 BROM 的 `wait_brom_flash_v2.py`。

### 5.3 为什么之前会卡 logo / 反复重启

- 刷入包内 `boot_ab_root.bin` 与本机硬件/验证链不匹配 → 反复重启或停在开机 LOGO。
- `userdata` 未清时，`/data/property/persistent_properties` 会锁住旧 persist 值，覆盖新 `build.prop`。
- 解决：**原厂 boot + 格式化 userdata**，即可稳定进系统（实测 V2.0 正常开机）。

---

## 6. 安装 HA 面板与自动配置管理员令牌

### 6.1 安装正式签名 APK

```bash
# 若已有旧版本，先备份
adb pull /data/app/~~/com.x08c.hapanel-*/base.apk hapanel_backup.apk

# 覆盖安装（保留数据）
adb install -r "work/android-build/app/outputs/apk/release/app-release.apk"

# 设为默认桌面 + 常亮
adb shell pm set-home-activity com.x08c.hapanel/.MainActivity
adb shell settings put system screen_off_timeout 2147483647
adb shell cmd package resolve-activity --brief -a android.intent.action.MAIN -c android.intent.category.HOME
```

> 必须用原有正式签名编译 release 包，否则无法覆盖安装、会丢配置。签名配置：`work/signing/signing.properties`。

### 6.2 HA 侧自动创建管理员长期令牌

面板首次启动需要 HA 管理员长期令牌。为免手动输入，在 HA 的 `/config/.storage/auth` 中创建专用条目：

- 备份：`/config/.storage/auth.bak_x08c_panel`
- 新增 `refresh_tokens` 条目，entry id `<TOKEN_ENTRY_ID>`（绑定到管理员 owner 用户）
- **关键点**：`token` 字段存原始令牌的 SHA-512 十六进制哈希，同时要按 HA 内部机制用该条目的 `jwt_key` 签发管理员 JWT：

```python
import json, time, jwt
d = json.load(open("/config/.storage/auth"))["data"]
e = next(x for x in d["refresh_tokens"] if x["id"] == "<TOKEN_ENTRY_ID>")
now = int(time.time())
token = jwt.encode(
    {"iss": e["id"], "iat": now, "exp": now + int(e["access_token_expiration"])},
    e["jwt_key"], algorithm="HS256"
)
# 校验 is_admin=True 后，通过 ADB 自动填入 AdminSetupActivity 并保存
```

> 只写明文或只写哈希会认证失败；必须保证 auth 文件与 HA Core 运行中的内存状态一致（否则重启后失配）。本教程不写入任何真实令牌/密钥明文。

### 6.3 面板端验证

ADB 自动打开 `AdminSetupActivity` → 填入令牌 → 点击「验证管理员并保存」→ 进入 `DashboardActivity`，右上角显示 **「HA已连接」**。令牌由 Android Keystore 加密保存，临时令牌/JWT 文件应立即删除。

---

## 7. 开启重启后仍可用的无线 ADB

### 7.1 为什么常规办法全部失败（原理）

| 现象 | 原因 |
| --- | --- |
| `adb root` 被拒 | V2.0 是 user 构建，`ro.debuggable=0` |
| shell 写 persist 报 `0x18` | 无系统写权限；`/data/property/persistent_properties` 还锁着旧 persist |
| 改 boot ramdisk 无效 | 该机 boot ramdisk 实为 recovery，正常启动不加载 |
| USB 只有 MTP `0E8D:2008` | `persist.sys.usb.config=mtp`，且系统切 MTP 时执行 `stop adbd` |
| `adb tcpip 5555` 不生效 | Android 9 `adbd` 是 disabled 服务，且只在启动时读 TCP 端口 |

**结论**：必须改 system-as-root 的主 `/init.rc`（位于 `system` 分区），在开机完成后以 init 权限重新拉起 adbd。

### 7.2 实测成功的单扇区补丁

在 `system_a` / `system_b` 的 `/init.rc` 区域定点改写一个 512 字节扇区：

```text
SECTOR = 4202496
INTRA  = 172          # 扇区内插入偏移
system_a 起始 = 327680 扇区
system_b 起始 = 4521984 扇区

追加内容：
on boot && property:persist.sys.usb.config=*
    setprop sys.usb.config ${persist.sys.usb.config}
    start adbd
on property:sys.boot_completed=1
    setprop service.adb.tcp.port 5555
    start adbd
    restart adbd
```

关键点是 `sys.boot_completed=1` 时先设 TCP 端口再 `start adbd` + `restart adbd`——因为此时系统已切到 MTP，必须重新拉起 adbd 才会绑定 5555。

参考脚本：`patch_system_adbd_restart_sector.py`（扇区生成与逐分区读-改-写-校验）、`wait_brom_patch_adbd_restart.py`（守候 BROM 并最多重试 3 次，规避偶发 `Handshake failed`）。

### 7.3 写回并验证

```bash
python wait_brom_patch_adbd_restart.py
# 日志 patch_system_adbd_restart.log 中每个分区应输出 VERIFY: True

# 开机后
adb connect <音箱IP>:5555
adb -s <音箱IP>:5555 shell "getprop service.adb.tcp.port; getprop persist.sys.usb.config; settings get global adb_enabled"
# 预期：5555 / adb / 1
```

**重启实测**：关机重启后约 12～35 秒 `<音箱IP>:5555` 自动恢复连接。未装 Magisk，也未改动 `userdata`。

---

## 8. 保留「下滑点设置」入口

### 8.1 背景

米家极简 SystemUI **没有原生快捷设置下拉面板**，所以不能像 37 号机那样直接靠 SystemUI 下拉。解决办法：保留状态栏 + 在 HA 面板自身实现顶部下滑快捷菜单。

### 8.2 代码改动

文件：`work/HA-Panel/app/src/main/java/com/x08c/hapanel/PanelActivity.kt`

```kotlin
protected fun immersive() {
    // Keep the status bar visible and let a top-edge swipe open our quick entry menu.
    window.decorView.systemUiVisibility = View.SYSTEM_UI_FLAG_LAYOUT_STABLE
}

override fun dispatchTouchEvent(ev: MotionEvent): Boolean {
    when (ev.actionMasked) {
        MotionEvent.ACTION_DOWN -> {
            quickStartX = ev.x; quickStartY = ev.y; quickStartTime = System.currentTimeMillis()
        }
        MotionEvent.ACTION_UP -> {
            if (quickStartY in 0f..96f && ev.y - quickStartY > 110f &&
                abs(ev.x - quickStartX) < 100f &&
                System.currentTimeMillis() - quickStartTime < 1200L
            ) {
                showQuickEntry()
            }
            quickStartY = -1f
        }
        MotionEvent.ACTION_CANCEL -> quickStartY = -1f
    }
    return super.dispatchTouchEvent(ev)
}

private fun showQuickEntry() {
    val items = arrayOf("系统设置", "面板设置", "取消")
    // 0 -> startActivity(Intent(Settings.ACTION_SETTINGS))
}
```

编译正式签名 release 覆盖安装；安装前备份旧包：`hapanel_backup_before_statusbar.apk`。

### 8.3 操作手势

从**状态栏下方约 y=60** 处向下滑（下滑 >110px、1.2 秒内），弹出「快捷入口」菜单 → 选「系统设置」进入 Android 原生设置，或「面板设置」。重启后入口依然有效。

> 屏幕最顶部约 40px 属于系统状态栏区域，从最上边缘起手可能不触发；起点落在状态栏下方一点最稳定。

---

## 9. 恢复米家与小爱，接入 HA 语音播报

### 9.1 恢复此前为常驻面板禁用的 16 个包

```bash
PKGS="com.xiaomi.micovoip.listener com.ktcp.aiagent com.xiaomi.mico.feedback \
com.xiaomi.mico.gallery com.youku.iot com.tencent.qqlive.audiobox \
com.xiaomi.micolauncher com.xiaomi.micovoip com.qiyi.video.speaker \
com.xiaomi.wakeupservice com.miui.hybrid.soundbox com.xiaomi.mico.appstore \
com.xiaomi.soundboxassist com.xiaomi.mico.visual.algorithm \
com.xiaomi.mico.screensaver com.xiaoxun.xun"
for p in $PKGS; do adb shell "pm enable $p"; done
adb shell pm set-home-activity com.x08c.hapanel/.MainActivity
```

**保留禁用**：`com.xiaomi.mico.romupdate`（系统 OTA），防止自动升级覆盖我们改过的 `init.rc`、无线 ADB 与默认桌面。

重启后核对进程：`wakeupservice`、`soundboxassist`、`micovoip.listener`、`micolauncher`、`com.xiaomi.smarthome`、`mi_connect_service`、`mico.mqtt` 均自动运行；HA 面板仍为 HOME。

### 9.2 与 37 号机一致：SendSpin 播报链路

37 号机的原理：装官方 SendSpinDroid 2.0.0 接收端，Music Assistant 通过手动发现地址 `<37号机IP>:8928` 连上，HA 的粤语 Edge TTS / 音乐经 MA 推送播放。

新机步骤：

1. 安装 `SendSpinDroid-v2.0.0.apk`（与 37 号机 APK 哈希一致，兼容 Android 9 / 32 位），完成欢迎页，后台服务监听 `8928`。
2. 加入 Doze 白名单并打开 **Auto-Start on Boot**：

```bash
adb shell 'dumpsys deviceidle whitelist +com.sendspindroid'
adb shell 'dumpsys deviceidle whitelist | grep sendspin'
# 应用内设置页底部开启 Auto-Start on Boot
```

3. 停掉 MA 容器，**备份** `/mnt/data/supervisor/apps/data/d5369777_music_assistant/settings.json` 后，在 `providers.sendspin.values.manual_discovery_ip_addresses` 追加 `<音箱IP>:8928`，再启动容器：

```bash
docker stop app_d5369777_music_assistant
# 备份并追加地址，保持文件权限/格式不变
docker start app_d5369777_music_assistant
```

4. MA 识别新播放器（player_id `<MA_PLAYER_ID>`），把播放器名称设为 **「HA面板2 · X08C」**；HA 侧生成 `media_player.x08c_3`，不另设自定义 entity/device 名称以保持一致。
5. 定向试播粤语 TTS 验证：

```python
api("services/tts/speak", {
    "entity_id": "tts.edge_tts_service_edge_tts",
    "media_player_entity_id": "media_player.x08c_3",
    "message": "HA播报已就绪。",
    "language": "zh-HK-HiuMaanNeural",
})
```

整机重启实测：SendSpin 自启并重新连上 MA、HA 实体恢复 idle；无线 ADB、HA 面板桌面、常亮与下滑设置入口均正常。

> 本次按选择**未**把新机加入全屋自动公告目标（洗衣/天气/气温提醒仍只在原音箱响），仅支持 HA 定向播报与音乐。需要一起响时再加入持久播报队列与音量保护。

---

## 10. 一键验收清单

```bash
S=<音箱IP>:5555
adb connect $S
adb -s $S shell '
echo "--- HOME ---";     cmd package resolve-activity --brief -a android.intent.action.MAIN -c android.intent.category.HOME
echo "--- 常亮 ---";     settings get system screen_off_timeout
echo "--- 无线ADB ---";  getprop service.adb.tcp.port; getprop persist.sys.usb.config; settings get global adb_enabled
echo "--- SendSpin ---"; netstat -an | grep 8928; ps -A | grep sendspin; dumpsys deviceidle whitelist | grep sendspin
echo "--- 当前界面 ---"; dumpsys activity activities | grep -m1 mResumedActivity
echo "--- 禁用包 ---";   pm list packages -d
echo "--- 面板版本 ---"; dumpsys package com.x08c.hapanel | grep versionName
'
```

预期结果：

| 检查项 | 预期 |
| --- | --- |
| HOME | `com.x08c.hapanel/.MainActivity` |
| 屏幕常亮 | `2147483647` |
| 无线 ADB | `5555` / `adb` / `1`，重启后自动恢复 |
| SendSpin | 监听 8928、进程在、白名单命中 |
| 禁用包 | 仅 `com.xiaomi.mico.romupdate` |
| HA 面板 | 右上角「HA已连接」，顶部下滑出现「快捷入口」 |
| HA 实体 | `media_player.x08c_3` 可用，粤语 TTS 试播有声 |
| Magisk | 未安装 |

---

## 11. 故障速查与回滚

| 症状 | 原因 | 处理 |
| --- | --- | --- |
| 看不到 `0E8D` / 只有 MTP | BROM 时序不对或线/口不支持数据 | 断电拔线 → 按住电源＋音量＋ → 插 USB → 插 DC → 5 秒后松开；换后置口和线 |
| `Couldn't get device configuration` | Win11 UsbDk 与 libusb 冲突 | 卸载 UsbDk 或对 `libusb-1.0.dll` 打 `31 c0 c3` 入口补丁 |
| `DA Extensions failed` / `Wrong magic` / `Handshake failed` | DA2 不完整、连接时序抖动 | 用完整 `MTK_ZZ_AllInOne_DA_2022.bin`，扩展地址 `0x68000000`；彻底断电后自动重试 3 次 |
| `SEJ Hardware seems not to be configured correctly` | 硬件签名数据异常 | 确认 DA 扩展已启用（`A1A2A3A4`）、`seccfg.bin` 来自本机备份 |
| 卡 LOGO / 反复重启 | 刷了 `boot_ab_root.bin` 或 userdata 未清 | 重进 BROM → 刷**原厂 boot.bin** → 擦除 `userdata` |
| 停在 BROM 不动、按键像卡住 | 电源键/音量＋回弹不良 | 完全松开按键、断电冷启动，必要时检查按键 |
| 重启后无线 ADB 消失 | 只改了 persist 或 boot ramdisk | 用第 7 节 `sys.boot_completed=1` 扇区补丁重写 `system_a/b` |
| 面板下滑无设置 | 从最顶端状态栏起手或仍是沉浸式旧包 | 从状态栏下方（y≈60）下滑；确认已装带 `dispatchTouchEvent` 的正式签名版 |
| 面板切不回 HA 桌面 | -home 被其他应用抢占 | `pm set-home-activity com.x08c.hapanel/.MainActivity` |
| SendSpin 重启后不上线 | 未开自启 / 被 Doze 冻结 | 打开 Auto-Start on Boot、`dumpsys deviceidle whitelist +com.sendspindroid` |
| HA 播报不响 | MA 手动发现地址缺失 / 令牌失配 | 核对 `<音箱IP>:8928`、播放器 `<MA_PLAYER_ID>` 与 `media_player.x08c_3` 状态 |

**回滚资产**：

- 全分区原机备份：`<刷机工作目录>/backup_X08C/`
- HA 面板旧包：`hapanel_backup_before_statusbar.apk`
- HA 认证备份：`/config/.storage/auth.bak_x08c_panel`
- MA 设置备份：`.../d5369777_music_assistant/.ha-audit-backups/`（每次改动前自动留档）

---

## 12. 关键文件索引

```text
<刷机工作目录>/
├── backup_X08C/                      原机全分区备份 + seccfg_unlocked.bin
├── v2_firmware/                      V2.0 的 system_ab.bin / vendor_ab.bin
├── stock_boot/Payload_Dumber_x64/payload_output/boot.bin   原厂 boot
├── patch_system_adbd_restart_sector.py / wait_brom_patch_adbd_restart.py
├── wait_brom_flash_v2.py / flash_v2_live.py / flash_stock_boot_live.py
├── wipe_userdata_live.py
├── hapanel_backup_before_statusbar.apk
└── X08C刷机与HA面板安装教程.html / .md   本教程

<HA项目工作目录>/
├── HA-Panel/app/src/main/java/com/x08c/hapanel/PanelActivity.kt
├── android-build/app/outputs/apk/release/app-release.apk
├── SendSpinDroid-v2.0.0.apk
└── x08c-new-20261225/REPORT.md
```
