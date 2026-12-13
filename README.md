# 可交互圣诞树 · Merry Christmas 🎄

[![在线预览](https://img.shields.io/badge/▶_在线预览-GitHub_Pages-2ea44f?style=for-the-badge)](https://jdb156158.github.io/shengdang/)

[![点击预览图开始，雪夜森林里的圣诞树](docs/preview.jpg)](https://jdb156158.github.io/shengdang/)

> 👆 **点击上面这张图，直接打开在线的雪夜圣诞树**：<https://jdb156158.github.io/shengdang/>

雪夜森林，一棵会旋转的立体圣诞树，献给此刻的你。

---

## 能做什么

| 操作 | 效果 |
| --- | --- |
| 左右拖动画面 | 旋转圣诞树 |
| 轻点画面 | 点亮一颗星光 |
| ▶ 旋转 | 开关自动旋转 |
| 💡 灯光 | 开关树上灯光 |
| ❄ 飘雪 | 开关飘雪 |
| 🎁 惊喜 | 随机送出一句祝福 |
| ♪ 音乐 | 播放 / 暂停《铃儿响叮当》（浏览器合成，无音频文件） |
| ⛶ 全屏 | 进入 / 退出全屏 |

手机竖屏和电脑横屏都能自适应铺满。

---

## 怎么实现的

- **一个 HTML 文件就是全部**：`index.html`（约 1.2 MB）自包含，字体、雪夜森林、圣诞树、星星、音乐全部内嵌，**不请求任何外部资源，断网也能打开**。
- **纯 Canvas 2D 手写渲染**（没有用 three.js）：圣诞树是按透视投影逐层绘制的锥形树身 + 螺旋灯串 + 球体装饰，配合径向渐变和叠加混合做出发光感。
- **WebAudio 实时合成**《铃儿响叮当》旋律，所以没有 mp3 素材。
- 自适应：根据窗口宽高比自动调整树的大小和相机距离，横屏时画面左右扩展出森林与雪山。

---

## 本地打开

直接双击 `index.html` 即可（无需服务器）。或者在仓库目录起一个静态服务器：

```bash
python3 -m http.server 8000
# 打开 http://127.0.0.1:8000/
```

---

## 目录结构

```
index.html        整站（自包含，Pages 直接发布这一个文件）
docs/             README 预览图
README.md        本文件
```

---

## 来源说明

页面效果参考自 [新春 / 圣诞互动页](https://dongqingshengdan.grok.me/)（作者 [@DongQingAsk](https://x.com/DongQingAsk)），源码按页面公开交付的内容整理归档后部署，仅作展示用途。
