# 实现与验收示例

## 中文字体

先查项目排版变量。没有现成字体系统时可从下方开始，按组件作用域应用，保留图标字体和品牌字。留意 font 简写会覆盖 font-family。

```css
.page {
  font-family: "PingFang SC", "Microsoft YaHei", "Noto Sans CJK SC", system-ui, sans-serif;
}
.page :where(button, input, select, textarea, dialog) { font-family: inherit; }
.page h1 { font-weight: 600; line-height: 1.3; text-wrap: balance; }
```

分别检查短标题、两行标题、中文标点和中英混排。浮层挂在页面根节点之外时共享字体变量。检查实际字体回退，尤其留意英文字体里的中文翻译、播放器计时旁的小字。

## 苹果风玻璃控件

网页上用半透明底色、背景模糊和细边缘高光近似。先做好实色回退，再增强材质。下面仅适合深色背景，实际颜色根据主题和最差对比度调整。

```css
.glass-control {
  color: white;
  background: var(--control-solid, #263746);
  border: 1px solid rgb(255 255 255 / .22);
  box-shadow: inset 0 1px 0 rgb(255 255 255 / .16), 0 3px 8px rgb(0 0 0 / .12);
}
@supports ((backdrop-filter: blur(1px)) or (-webkit-backdrop-filter: blur(1px))) {
  .glass-control {
    background: var(--control-tint, rgb(36 55 70 / .78));
    -webkit-backdrop-filter: blur(16px) saturate(125%);
    backdrop-filter: blur(16px) saturate(125%);
  }
}
.glass-control:focus-visible { outline: 2px solid currentColor; outline-offset: 3px; }
@media (prefers-reduced-transparency: reduce), (prefers-contrast: more) {
  .glass-control {
    background: var(--control-solid, #263746);
    -webkit-backdrop-filter: none;
    backdrop-filter: none;
  }
}
```

纯色背景上模糊几乎不可见，可直接用主题色混合和细高光。避免多层玻璃和大面积光晕。主操作不突出时，先增加底色不透明度或调整明度。检查加载、按下、禁用、焦点和弹窗状态。保留系统的减少透明度选项，网页近似效果不能宣称等同原生实现。

## 移动分享页

以配音分享为例，先辨认作品和作者，再找到播放，最后看到试配与下载。保持产品指定的主次顺序。用真实长短标题和深浅封面检查正文、评分、声波、字幕与操作区的关系。避免仅靠装饰声波提示可播放。

可选测试尺寸为 320×568、375×812、390×844。检查大字模式、底部安全区和横向溢出。确认播放暂停、进度、录音授权失败、回放及下载目标。纯视觉任务只检查已有功能，不新增录音或自动播放。未经用户操作和授权不采集声音。
