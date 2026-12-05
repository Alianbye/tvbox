# 备份说明（README）

本仓库除两个接口配置外，还存档了它们依赖的爬虫 jar，**上游失效也能恢复**。

## 文件对照

| 文件 | 大小 | md5 | 用途 |
|---|---|---|---|
| config.json | 22 KB | - | 摸鱼接口（104 源） |
| sun.json | 57 KB | 52baeb7a32b3c8190513dbe3b104da16 | 潇洒接口（加密快照，2026-12-05） |
| spider_2060e2de432396fb0244d0f0f4f56702.bin | 4.05 MB | 2060e2de432396fb0244d0f0f4f56702 | 摸鱼当前使用的 jar |
| spider_1e968489b9ec3fe32f68dcabf95581bb.bin | 1.78 MB | 1e968489b9ec3fe32f68dcabf95581bb | 潇洒当前使用的 jar（原为上游 tuchuangyun 的 .png） |
| spider_c78599dab489dae65c893e121df0de2f.bin | 3.79 MB | c78599dab489dae65c893e121df0de2f | 旧版 jar（备用） |
| spider_d07d678a0f3b813b67826a492b297581.bin | 3.72 MB | d07d678a0f3b813b67826a492b297581 | 更早的 jar（备用） |

> jar 文件名里的 md5 必须与配置里 `;md5;` 后的值一致，否则电视端会判定无效。

## 电视端 jar 缓存路径

```
/data/data/com.newbox.tv/files/csp/<md5>.jar
/data/data/com.newbox.tv/files/csp/oat/     # 可删，删了会重新编译
```

## 恢复步骤（盒子已 root）

```bash
# 1. 下载仓库里的 jar 并改名成 md5
adb push spider_1e968489b9ec3fe32f68dcabf95581bb.bin /sdcard/jar.jar

# 2. 放进缓存目录（文件名 = md5）
adb shell su 0 cp /sdcard/jar.jar /data/data/com.newbox.tv/files/csp/1e968489b9ec3fe32f68dcabf95581bb.jar
adb shell su 0 chown u0_a80:u0_a80 /data/data/com.newbox.tv/files/csp/1e968489b9ec3fe32f68dcabf95581bb.jar
adb shell su 0 rm -rf /data/data/com.newbox.tv/files/csp/oat

# 3. 重启 App
adb shell am force-stop com.newbox.tv
adb shell am start -n com.newbox.tv/com.github.tvbox.ui.activity.HomeActivity
```

## 原则

- 本仓库是**快照**，不再自动跟随上游。
- 上游改 jar、删文件、站点挂了，都不影响这里已有的内容。
- 需要更新时手动执行 `pc-sync.py`，跑完记得把新 jar 也归档一份。
