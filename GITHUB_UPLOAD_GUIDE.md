# 第一次发布到 GitHub：操作清单

## 1. 创建仓库

1. 登录 GitHub。
2. 右上角点击 `+`，选择 `New repository`。
3. Repository name 填写：`gesture-vision-studio`。
4. Description 可填写：

   `基于 MediaPipe 的浏览器端实时手势交互工作室，支持空中绘画、蜘蛛侠特效、热视线/掌心激光、面部遮挡、背景虚化与闭眼定格。`

5. 选择 `Public`。
6. 不要勾选自动创建 README、License 或 .gitignore，因为压缩包中已经包含。
7. 点击 `Create repository`。

## 2. 上传文件

1. 进入新仓库。
2. 点击 `uploading an existing file`；如果看不到，点击 `Add file` → `Upload files`。
3. 解压下载的 ZIP。
4. 把解压后的文件和 `assets` 文件夹拖到上传区域。
5. Commit message 填写：`Initial release`。
6. 点击 `Commit changes`。

注意：上传的是压缩包里面的文件，不是把 ZIP 文件本身上传到仓库。

## 3. 开启 GitHub Pages

1. 打开仓库的 `Settings`。
2. 左侧选择 `Pages`。
3. 在 `Build and deployment` 中，将 `Source` 设为 `Deploy from a branch`。
4. Branch 选择 `main`，目录选择 `/(root)`。
5. 点击 `Save`。
6. 等待几分钟，刷新 Pages 页面，GitHub 会显示访问地址。

地址通常是：

```text
https://<你的 GitHub 用户名>.github.io/gesture-vision-studio/
```

## 4. 首次测试

1. 用 Chrome 或 Edge 打开 Pages 地址。
2. 点击“授权摄像头并启动”。
3. 浏览器询问权限时选择“允许”。
4. 第一次加载 MediaPipe 模型可能需要等待数秒。

## 5. 推荐仓库 Topics

进入仓库首页，点击 About 区域的齿轮，添加：

```text
mediapipe
computer-vision
hand-tracking
face-landmarks
gesture-recognition
javascript
html5
canvas
webcam
github-pages
```

## 6. 后续更新

修改 `index.html` 后，在仓库中打开该文件并点击铅笔图标编辑，或者再次使用 `Add file` → `Upload files` 上传同名文件覆盖。提交后，GitHub Pages 会自动重新发布。
