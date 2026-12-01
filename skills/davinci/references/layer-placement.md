# 把设计稿换算为图层属性

先读取目标画板的宽高和当前图层。参考图和目标画板等比例时，位置与尺寸都乘以同一倍率；画幅变化时按该画幅的设计稿分别定位。以下坐标均为画布像素。

- 图片：从素材详情读取原始宽高。目标宽为 w 时，高为 w × 原高 / 原宽。若素材有透明边，按可见内容的偏移修正图层左上角。要让可见左缘落在 X，未旋转时图层 x = X − 缩放后的左侧透明边宽。
- 文字：用 width 控制折行范围，fontSize、fontFamily、fontWeight、lineHeight、fill 设置字形与颜色。图片标题作为图片层放置。
- 前后关系：先查看现有叠放顺序，用 layer z 或 layer order 调整；用 rotation、opacity 匹配设计稿的角度和透明度。
- 人像素材的 placement、gesture_target 和 p_strategy.keep / avoid 可通过 davinci lib show 查看，核对裁切位置与需保留的手势。

例如，把一个 2:3 的人像放在 (560, 160)，宽 600 像素，并按设计稿设置标题的文字框和字号：

```sh
davinci -p P -b B exec '[{"type":"updateLayer","id":"人像","props":{"x":560,"y":160,"width":600,"height":900}},{"type":"updateLayer","id":"主标题","props":{"x":72,"y":150,"width":760,"fontSize":150}}]'
davinci -p P -b B render -o preview.png
```

按实际图层 id 或名称替换示例。渲染后和设计稿对照，尤其留意透明留白、旋转后的可见边缘和字体换行。
