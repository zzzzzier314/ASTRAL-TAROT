# 塔罗牌图片说明

## 图片命名规则

请将78张韦特塔罗牌图片保存到此目录，命名规则如下：

- **大阿卡纳 (0-21)**: `0.jpg` 到 `21.jpg`
  - 0.jpg = 愚人
  - 1.jpg = 魔术师
  - 2.jpg = 女祭司
  - ... 以此类推

- **权杖 (22-35)**: `22.jpg` 到 `35.jpg`
- **圣杯 (36-49)**: `36.jpg` 到 `49.jpg`
- **宝剑 (50-63)**: `50.jpg` 到 `63.jpg`
- **星币 (64-77)**: `64.jpg` 到 `77.jpg`

## 下载方法

### 方法1: 从豆瓣相册手动下载

1. 访问: https://www.douban.com/photos/album/1635298144/
2. 按照上述命名规则保存每张图片
3. 保存到此目录: `public/images/tarot-cards/`

### 方法2: 使用Python脚本

运行脚本查看下载指南：
```bash
python scripts/download-tarot-images.py
```

### 方法3: 使用其他图片源

可以从以下网站下载韦特塔罗牌图片：
- https://www.tarot.com/tarot/decks/rider-waite
- https://www.learntarot.com/

## 注意事项

- 图片格式: JPG 或 PNG
- 建议尺寸: 宽度 300-500px
- 如果图片不存在，应用会显示占位符





