# 跨年与祝福 · 小作品集

四个纯前端单页作品，全部是单文件 HTML，没有后端、没有构建步骤、打开即用。

在线访问：https://shijin-a.github.io/wish-pages/

## 内容

| 页面 | 文件 | 说明 |
| --- | --- | --- |
| 跨年烟花 2027 | `newyear-2027.html` | 3D 烟花粒子 + 粒子文字上屏 + 倒计时，附实时合成的爆炸音效 |
| 跨年代码 | `newyear.html` | 爱心与烟花动画 |
| 生日祝福 | `birthday.html` | 生日祝福页 |
| 粉色圣诞树 | `christmas-tree.html` | 3D 粒子圣诞树，由 Python(pygame) 版本移植到 Canvas |

## 技术说明

- 原生 HTML / CSS / JavaScript，无框架、无依赖、无 CDN
- 圣诞树页面由同目录的 pygame 源码逐函数移植而来，保持相同的粒子分布、投影参数与配色
- 烟花页面的贴图与爆炸音效改为运行时程序化生成（Canvas 渐变 / Web Audio 合成），不依赖任何外部素材

## 本地运行

直接用浏览器打开 `index.html` 即可，或起一个静态服务器：

```bash
python -m http.server 8000
```

然后访问 `http://localhost:8000`。

## 许可

页面代码可自由使用、修改与二次创作。若用于商业场景，请自行替换为有授权的素材。
