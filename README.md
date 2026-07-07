# ColorLab NFC Web Classifier V5.1

这是单文件版：模型已经嵌入 `index.html`，不再依赖 `pH_model_v5.json`，可以直接双击打开。

## 直接运行

解压后双击：

```text
index.html
```

即可运行。

## 功能

- 内置你上传的 pH `.joblib` 模型导出的网页模型
- 手机拍照 / 相册选图
- 圆形 ROI + 7点分析
- pH 分类：
  - <5.5：低 pH
  - 5.5–6.5：正常
  - >6.5：高 pH
- 显示估计 pH、最近标准点、置信度、图像质量

## NFC 使用

把网页上传到静态网站后，NFC 写入：

```text
https://你的域名/index.html?patch=001&type=ph
```

如果只是本地演示，不需要 NFC，直接打开 `index.html` 即可。
