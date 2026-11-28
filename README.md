# 圣诞教堂贺卡

一张动态网页圣诞贺卡：点击教堂大门，门向里打开，金色星光从门里飘出，拼成 “Merry Christmas” 和「圣诞快乐」，同时播放纯音乐版《普世欢腾》。

## 文件说明

| 文件 | 说明 |
| --- | --- |
| `index.html` | 贺卡页面（HTML、CSS、JavaScript 都在这个文件里） |
| `church.jpg` | 教堂外景原图（大门开合时使用） |
| `church-tall.jpg` | 补出上方夜空的教堂外景，用作卡片画面 |
| `interior.jpg` | 教堂内景图（已调色） |
| `.nojekyll` | 让 GitHub Pages 直接发布文件，不经过 Jekyll 处理 |

## 部署到 GitHub Pages

1. 在 GitHub 新建一个仓库，例如 `christmas-card`，设为 Public。
2. 把这个文件夹里的全部文件上传到仓库根目录（网页上可以用 **Add file → Upload files**，直接把文件拖进去）。
3. 打开仓库的 **Settings → Pages**。
4. 在 **Build and deployment** 下，Source 选择 **Deploy from a branch**，Branch 选择 `main`，文件夹选择 `/ (root)`，点 **Save**。
5. 等一两分钟，页面顶部会显示网址，一般是 `https://你的用户名.github.io/christmas-card/`。

## 本地预览

直接双击 `index.html` 就能在浏览器里打开。

## 说明

- 背景音乐是用 Web Audio API 在浏览器里实时合成的，没有音频文件。因为浏览器的限制，要先点一下大门或「播放音乐」按钮才会出声。
- 花体字 Great Vibes 和毛笔字马善政从 Google Fonts 加载。如果访问者的网络打不开 Google，文字会换成系统字体，动画效果不受影响。
