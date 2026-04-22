# Personal Website - 个人品牌主页

## 文件位置

当前文件存储在终端的以下位置：
```
/Users/cherishlin/personal website/
```

## 目录结构

```
personal website/
├── index.html          # 主页面文件
├── README.md           # 本说明文件
└── images/             # 图片文件夹
    ├── avatar.jpg      # 封面头像（建议尺寸 600x600）
    ├── about.jpg       # 关于我页面照片（建议尺寸 800x1000）
    └── travel/         # 旅行照片文件夹
        ├── qinghai.jpg   # 青海
        ├── lijiang.jpg   # 丽江
        ├── guilin.jpg    # 桂林
        ├── anhui.jpg     # 安徽
        ├── jeju.jpg      # 济州岛
        ├── nanjing.jpg   # 南京
        ├── suzhou.jpg    # 苏州
        ├── guizhou.jpg   # 贵州
        ├── seoul.jpg     # 首尔
        ├── dalian.jpg    # 大连
        ├── qingdao.jpg   # 青岛
        ├── weihai.jpg    # 威海
        ├── yantai.jpg    # 烟台
        ├── xingan.jpg    # 兴安盟
        ├── hongkong.jpg  # 香港
        └── okinawa.jpg   # 冲绳
```

## 如何添加真实照片

### 1. 准备照片
- **封面头像** (`images/avatar.jpg`): 建议使用正方形比例，如 600x600px
- **关于我照片** (`images/about.jpg`): 建议竖版比例，如 800x1000px
- **旅行照片** (`images/travel/` 文件夹内): 建议统一比例 3:4，如 600x800px

### 2. 替换照片
将准备好的照片复制到对应的文件夹，并确保文件名与上述列表一致。

如果没有提供照片，网页会自动使用 Unsplash 的精美风景图片作为备用。

## 功能特性

### 响应式布局
- 完美适配电脑、平板、手机等各种设备
- 自动调整字体大小、间距和布局

### 横向翻页导航
- **键盘**: ← → 方向键、空格键
- **触摸**: 左右滑动（移动端）
- **鼠标**: 滚轮滚动、点击导航点
- **按钮**: 页面底部左右箭头

### CoverFlow 3D 轮播（旅行日记）
- 居中卡片最大、最亮、最清晰
- 两侧卡片逐级缩小、变暗、旋转
- **自动播放**: 每 3 秒自动切换
- **触摸滑动**: 移动端支持左右滑动切换
- **无限循环**: 到达最后一张后回到第一张
- **点击暂停**: 点击 "AUTO PLAY" 可暂停/继续

### 交互效果
- 按钮悬停放大、变色
- 图片悬停放大
- 卡片悬停上浮、阴影加深
- 平滑的页面切换动画

## 预览方式

### 方法 1: 直接在浏览器打开
```bash
open "/Users/cherishlin/personal website/index.html"
```

### 方法 2: 使用本地服务器
```bash
cd "/Users/cherishlin/personal website"
python3 -m http.server 8000
```
然后在浏览器访问 `http://localhost:8000`

### 方法 3: 使用 VS Code Live Server 插件
在 VS Code 中右键点击 `index.html`，选择 "Open with Live Server"

## 自定义修改

### 修改个人信息
编辑 `index.html` 文件中的文本内容：
- 封面标题、描述、统计数据
- 关于我的介绍文字
- 标签内容
- 联系方式（邮箱、社交媒体账号）

### 修改配色
在 `<style>` 标签内找到 `:root` 部分，修改颜色变量：
```css
:root {
  --color-primary: #8B4513;        /* 主色调 - 深红棕 */
  --color-bg: #FAF8F5;             /* 背景色 - 浅米白 */
  --color-text-primary: #2D2D2D;   /* 主要文字 */
  /* ... */
}
```

### 修改轮播速度
在 JavaScript 中找到 `startAutoPlay` 方法，修改时间（毫秒）：
```javascript
this.autoPlayInterval = setInterval(() => {
  if (this.isAutoPlaying) {
    this.next();
  }
}, 3000);  // 改为想要的时间，如 5000 表示 5 秒
```

## 浏览器兼容性

- Chrome / Edge / Safari / Firefox 最新版
- iOS Safari (iPhone / iPad)
- Android Chrome

## 注意事项

1. 图片文件建议使用 JPG 格式，文件大小控制在 500KB 以内以保证加载速度
2. 如果某些旅行地点不需要，可以在 `index.html` 的 JavaScript 部分删除对应的数据
3. 如需添加更多旅行地点，在 `travelData` 数组中添加新的对象即可

## 技术栈

- HTML5
- CSS3 (Flexbox + Grid + 自定义属性)
- Vanilla JavaScript (ES6+)
- 无外部依赖
