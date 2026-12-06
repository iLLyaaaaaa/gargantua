# 卡冈图雅 · Gargantua

**在浏览器里实时光线追踪的史瓦西黑洞。**
A Schwarzschild black hole, ray-traced in real time in your browser.

**▶ 在线体验 / Live demo：https://illyaaaaaa.github.io/gargantua/**

![Gargantua](screenshots/hero.jpg)

[中文](#中文) · [English](#english)

---

## 中文

一个单文件网页，用 WebGL2 着色器逐像素追踪光线在黑洞引力场中的弯曲路径。吸积盘、引力透镜、多普勒效应、背后的星空，都是实时算出来的，没有一张贴图。

| | |
|---|---|
| ![爱因斯坦环](screenshots/einstein-ring.jpg) | ![俯视](screenshots/topdown.jpg) |
| ![环形渐变](screenshots/ring.jpg) | ![流转](screenshots/cycle.jpg) |
| ![冰蓝](screenshots/ice.jpg) | ![真实](screenshots/real.jpg) |

### 能做什么

- **拖动**环绕，**滚轮 / 双指**缩放；切到“移动黑洞”可以拖着黑洞在星空里走，经过的星光会被弯曲
- **五种预设**：深渊、真实、冰蓝，加两种渐变：**流转**（整体色调缓缓循环）和**环形**（彩色光环跟着吸积盘一起转）；也可以自己调颜色、环境、镜头
- **两分钟的宇宙循环**：一颗恒星靠近 → 被弯成爱因斯坦环 → 被撕碎，吸积盘涨潮、点燃 → 光的回声 → 新恒星诞生 → 归于死寂。也可以随时“召唤一颗恒星”
- **时间膨胀**：离黑洞越近，外面的星空闪得越快、越偏蓝
- **随机、分享、导入**：一键随机一个黑洞；“复制参数码”发给别人，粘贴到“导入”就能还原
- **4K 壁纸**和**一分钟宣传片**（mp4 带声音，高质量 1080p60 或快速 1080p30），都用你自己的显卡渲染
- 中文 / English 自动切换

### 运行

直接打开 `index.html` 即可，不需要安装任何东西。需要支持 WebGL2 的浏览器（新版 Chrome、Edge、Safari、Firefox）。有独立显卡会流畅很多，页面会自动调整分辨率保持流畅。

### 原理（简要）

- 光线按史瓦西度规的零测地线方程积分（速度 Verlet），在事件视界处被捕获
- 吸积盘是有厚度的体积介质：多层噪声丝缕、尘埃吸收带、多普勒增亮与色移、黑体色温
- 时间累积抗锯齿 + 亚像素抖动、多级辉光、AgX 色调映射
- 视频录制用 WebCodecs 逐帧离线编码，内置 [mp4-muxer](https://github.com/Vanilagy/mp4-muxer)（MIT）

### 致谢

与 [Claude](https://claude.ai)（Anthropic）一起制作。名字和造型致敬电影《星际穿越》中的黑洞“卡冈图雅”；本项目与电影及其版权方无关，没有使用任何电影素材。

---

## English

A single HTML file that traces light through a black hole's gravity, pixel by pixel, in a WebGL2 shader. The accretion disk, gravitational lensing, Doppler beaming and the warped starfield behind it are all computed live; there are no textures.

### What you can do

- **Drag** to orbit, **scroll / pinch** to zoom; switch to *move hole* and drag the black hole across the sky to watch it bend the starlight it passes
- **Five presets**: Abyss, Real, Ice, plus two gradients: **Cycle** (the palette slowly drifts) and **Ring** (a rainbow that turns with the disk); or tune color, environment and camera yourself
- **A two-minute cosmic cycle**: a star drifts in → bends into an Einstein ring → is torn apart, the disk swells and ignites → an echo of light spreads → new stars are born → silence. Or *summon a star* any time
- **Time dilation**: the closer you get, the faster and bluer the outside sky flickers
- **Randomize, share, import**: copy a settings code, send it, paste it into *Import* to restore the same black hole
- **4K wallpapers** and a **one-minute film** (mp4 with sound; high quality 1080p60 or fast 1080p30), rendered on your own GPU
- Chinese / English, chosen from your browser language

### Run it

Open `index.html`. Nothing to install. Needs a WebGL2 browser (recent Chrome, Edge, Safari, Firefox); a discrete GPU helps, and the page scales its resolution to stay smooth.

### How it works (briefly)

- Null geodesics of the Schwarzschild metric, integrated with velocity Verlet, captured at the horizon
- A volumetric disk: layered noise filaments, dust lanes, Doppler boost and shift, blackbody tint
- Temporal accumulation with sub-pixel jitter, multi-level bloom, AgX tone mapping
- The film recorder encodes frames offline with WebCodecs and the bundled [mp4-muxer](https://github.com/Vanilagy/mp4-muxer) (MIT)

### Credits

Made with [Claude](https://claude.ai) by Anthropic. The name and look pay tribute to Gargantua from *Interstellar*; this project is not affiliated with the film or its rights holders and uses no material from it.

## License

[MIT](LICENSE) © 2026 iLLyaaaaaa. Bundled mp4-muxer: MIT © 2023 Vanilagy.
