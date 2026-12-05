# 备份说明（README）

**本仓库已冻结**：两个接口都不再跟随上游，内容只由我们手动维护。

## 文件对照

| 文件 | 大小 | 说明 |
|---|---|---|
| config.json | 18 KB | 摸鱼接口（67 源，已删 37 个不要的源、改名 22 个） |
| sun.json | 57 KB | 潇洒接口（加密快照） |
| spider_2060e2de432396fb0244d0f0f4f56702.bin | 4.05 MB | 摸鱼当前使用的 jar |
| spider_1e968489b9ec3fe32f68dcabf95581bb.bin | 1.78 MB | 潇洒当前使用的 jar |
| spider_c78599da….bin | 3.79 MB | 旧 jar（备用） |
| spider_d07d678a….bin | 3.72 MB | 更早的 jar（备用） |

> jar 文件名里的 md5 必须与配置里 `;md5;` 后的值一致。

## 维护方式

1. 导出/更新源列表（xlsx），在 B 列排序、K 列删除、L 列改名
2. `python apply_marks.py --push`
3. 脚本会校验站点数（≥40）并推送

## 电视端 jar 缓存路径

```
/data/data/com.newbox.tv/files/csp/<md5>.jar
/data/data/com.newbox.tv/files/csp/oat/     # 可删，删了会重新编译
```

## 恢复步骤（盒子已 root）

```bash
adb push spider_1e968489b9ec3fe32f68dcabf95581bb.bin /sdcard/jar.jar
adb shell su 0 cp /sdcard/jar.jar /data/data/com.newbox.tv/files/csp/1e968489b9ec3fe32f68dcabf95581bb.jar
adb shell su 0 chown u0_a80:u0_a80 /data/data/com.newbox.tv/files/csp/1e968489b9ec3fe32f68dcabf95581bb.jar
adb shell su 0 rm -rf /data/data/com.newbox.tv/files/csp/oat
adb shell am force-stop com.newbox.tv
adb shell am start -n com.newbox.tv/com.github.tvbox.ui.activity.HomeActivity
```
