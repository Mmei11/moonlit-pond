# 一池晚星 · Moonlit Pond

把一颗星星投进池塘。锦鲤游过来，轻轻一碰，那颗星星就飞回了夜空。

**[在浏览器里玩《一池晚星》](https://mmei11.github.io/moonlit-pond/)**　·　[手机扫码](#手机扫码)　·　[看看另一款游戏《云朵邮局》](https://github.com/Mmei11/cloud-post#readme)

[![一池晚星网页版。圆月映在池面，五条锦鲤游向发光的星星，岸边的小屋亮着灯。](docs/images/pond.jpg)](https://mmei11.github.io/moonlit-pond/)

## 今晚，想在池边做点什么？

**喂星**　轻点水面，等锦鲤吃掉星星。每吃一颗，夜空就亮起一个星点。七颗连成一幅星图，你会收到一张晚安笺。第一张叫「小鲸」。

> 鲸鱼也要浮上来，<br>
> 慢慢换一口气。

**戏水**　选中「戏水」，用手指或鼠标在月亮的倒影上慢慢画个圈。停下来，看涟漪一圈圈散开。也可以试着点一下夜空，会有流星划过。

**放灯**　写下一句想留在今天的话，或者留一盏空灯。河灯会漂向远处，字会先一步淡去。游戏不会保存或上传河灯上的文字。

<p align="center">
  <img src="docs/images/lantern.jpg" width="31%" alt="河灯载着「把明天留给明天」漂向远岸">
  <img src="docs/images/constellation.jpg" width="31%" alt="七颗星连成小鲸，夜空划过流星">
  <img src="docs/images/goodnight.jpg" width="31%" alt="打开晚安笺，重读小鲸的短句">
</p>
<p align="center"><sub>手机竖屏画面 · 放出河灯　／　点亮星图　／　翻开晚安笺</sub></p>

## 手机扫码

<a href="https://mmei11.github.io/moonlit-pond/"><img align="right" width="118" src="docs/images/play.png" alt="扫码打开一池晚星网页版"></a>

用手机相机扫码，或[直接打开池塘](https://mmei11.github.io/moonlit-pond/)。手机和电脑都能玩，无需登录。

没有倒计时。喂到一半就关掉页面也没关系，回到同一浏览器可以接着玩。点右上角的书本，随时翻看已收集的晚安笺，共有 **12 幅星图**。

电脑上可用 <kbd>1</kbd> 喂星、<kbd>2</kbd> 戏水、<kbd>3</kbd> 放灯。焦点在池塘时，按空格也能在水面互动。

<br clear="right">

## 制作手记

锦鲤转弯时，鱼头先朝向星星，身体的 23 个关节依次跟上，越靠近尾巴摆幅越大。画面里的游鱼、水波和星光都由 Canvas 2D 实时绘制。水滴声和星星的轻响用 Web Audio 合成，可以随时静音。

<details>
<summary>本地运行与存档</summary>

在仓库根目录运行以下命令，无需安装前端依赖。

```sh
python3 -m http.server 8000
```

打开 [localhost:8000](http://localhost:8000/)。游戏逻辑和样式在 `index.html` 中，横屏与竖屏分别使用 `pond.webp` 和 `pond-portrait.webp`。线上版本由 GitHub Pages 从 `main` 分支根目录发布。

星图进度、晚安笺和音效偏好保存在当前浏览器的 `localStorage`，不会跨设备同步。清除站点数据会重置收藏。

</details>

---

**下一站 · [云朵邮局](https://mmei11.github.io/cloud-post/)**　从月下的池塘飞到晚霞里，给云上的小岛送一封信。
