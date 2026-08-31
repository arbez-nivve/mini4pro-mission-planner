# 本地前端依赖

这些文件用于让 `indexV1.0.1.html` 不依赖 CDN 即可启动、绘制区域和导出 KMZ。

| 组件 | 版本 | 原始下载地址 | 本地许可证 |
|---|---:|---|---|
| Leaflet | 1.9.4 | `https://cdnjs.cloudflare.com/ajax/libs/leaflet/1.9.4/` | `leaflet/1.9.4/LICENSE` |
| Leaflet Draw | 1.0.4 | `https://cdnjs.cloudflare.com/ajax/libs/leaflet.draw/1.0.4/` | `leaflet.draw/1.0.4/MIT-LICENSE.md` |
| JSZip | 3.10.1 | `https://cdnjs.cloudflare.com/ajax/libs/jszip/3.10.1/jszip.min.js` | `jszip/3.10.1/LICENSE.markdown` |
| FileSaver.js | 2.0.5 | `https://cdnjs.cloudflare.com/ajax/libs/FileSaver.js/2.0.5/FileSaver.min.js` | `FileSaver.js/2.0.5/LICENSE.md` |

文件于 2026-08-29 下载

地图瓦片没有随项目保存。完全断网时请选择“无底图”，仍可通过 WGS84 坐标与矩形边长规划航线；若需要离线地图影像，应另外准备合法授权的离线瓦片数据和本地瓦片服务。