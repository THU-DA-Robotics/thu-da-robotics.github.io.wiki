Welcome to the thu-da-robotics.github.io wiki!

## 本地渲染
* 安装docker
* 在repo根目录运行```docker compose -f docker-compose-slim.yml up```
* 等到终端显示```Server address: http://0.0.0.0:8080```，即可在该地址查看网页

## 提交更改

`master` 分支被保护规则锁定，不能直接 commit。
请 fork 出一个新分支，做出更改后提交 pull request。

请确保自己的提交中不包含 `Gemfile.lock` 和 `package-lock.json` 两个包管理器的版本锁定文件，否则会影响在线编译。

## 添加 Publication

在 `_bibliography/papers.bib` 中增加相应条目即可。
建议加入一个头图，放在 `assets/img/publication_preview` 下，在 bibtex 中仿照现有条目引入。

## 引用图像和视频

利用模板自带的控件 `figure.liquid` 和 `video.liquid`，可参考 `_post` 中的几个示例文件。

图像：https://github.com/alshedivat/al-folio/blob/b4f90ff416b5961136cb9ed59e4edbcdf02109c1/_posts/2015-05-15-images.md?plain=1#L33

视频：https://github.com/alshedivat/al-folio/blob/b4f90ff416b5961136cb9ed59e4edbcdf02109c1/_posts/2023-04-24-videos.md?plain=1#L17