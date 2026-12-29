# 产品图双仓差异存储（ArtStore v2）

产品图不再「两仓各放一份看不懂的全量目录」，而是按角色分工 + 校验兜底：

| 层 | 位置 | 内容 | 作用 |
| --- | --- | --- | --- |
| L0 清单 | 本仓 `productart_store.json`、图仓 `deviceart_store.json`、APP `assets/deviceart_manifest.json` | 每张图的文件名、目录、字节数、sha256、所属差异包与包内偏移 | 唯一权威索引；字节数与 sha256 由构建时实测写入，杜绝旧清单尺寸对不上导致客户端误判失败 |
| L1 主仓 | `Xie-2010/MoYun-Assets` → `deviceart/<name>.webp` | 全量原图（3058 张，webp q92） | 正常情况下的取图源 |
| L2 备仓 | 本仓 `productart/phone_tablet/`、`productart/earbud/` | 全量原图镜像 | 主仓不可达 / 被限流 / 单图损坏时的第一兜底，仍是原始清晰度 |
| L3 差异包 | 本仓 `productart_pack/pack_XX.bin` | 长边 360、q70 的降级图，250 张一包，相同 sha256 只入包一次 | 两级全量都取不到时保证「有图可显示」，不出现白块 |

## 差异包的二进制格式

```
"MYAP1" | headLen:uint32le | head:JSON | bodySha256:32B | body
head = {"pack":"pack_03","count":250,"items":[{"n":"1.webp","o":0,"l":7742,"h":"<sha256-32>"}]}
```

客户端按清单里的 `p/o/l` 直接从 `body` 切片，取到的字节再用清单里的 `q`（缩略图 sha256）校验，校验不过就丢弃，绝不把坏数据写进磁盘。

## 为什么这样算「高健壮」

1. **任一仓在线就有图**：L1 挂了走 L2，两仓都限流走 L3。
2. **每级都验完整性**：长度 + sha256 双校验，截断、CDN 缓存旧版本、文件被覆盖替换都会被识别并自动降级，而不是把半张图当成品渲染。
3. **差量可增量重建**：`tools/artstore.py` 从图目录重算清单与差异包，sha256 未变的图不进新包，重做某批图只需重发变化部分。
4. **不重复存全量三遍**：L3 只存降级版（37 MB / 3058 张），换来整库不会整体失效。

## 重建方式

```bash
python3 tools/artstore.py   # 读图目录 → 重算 sha256/字节数 → 生成 11 个差异包 → 覆盖清单
```

清单产出位置：`app/src/main/assets/deviceart_manifest.json`，随包发布即生效。
