1. 代码规范------------------------webpack打包时检测语法规范eslint团队开发时规范性，以vue/cli-plugin-eslint为例，本地环境和生产环境需区分提升编译速度
2. js语法糖------------------------babel全家桶
3. 静态文件的引用------------------add-asset-html-webpack-plugin（add-asset-html-webpack-plugin相当于html-webpack-tags-plugin再加上一个copy-webpack-plugin），在页面打包后而外引用的静态目录，暴露全家变量等，html-webpack-tags-plugin不会复制文件，而add-asset-html-webpack-plugin会将文件先复制到dist目录下
4. css补全前缀---------------------autoprefixer
5. 编译缓存------------------------https://www.cnblogs.com/zhonglinfeng666/p/13388809.html
6. 强制区分大小写-------------------强制执行所有必须模块的整个路径，匹配磁盘上实际路径的确切大小写。意味着可以忽略大小写的问题，避免大小写问题引起的麻烦。有时你会发现 Mac 上 webpack 编译没有问题，但是到 linux 机器上就不行了，这是因为 Mac 系统是大小写不敏感 的，避免的办法是使用 case-sensitive-paths-webpack-plugin 模块
7. 命令行颜色-----------------------chalk用来在命令行输出不同颜色文字
8. css与sass（less）----------------样式转换loader，根据团队熟练情况选择
9. eslint-friendly-formatter-------可以让eslint的错误信息出现在终端上
10. 将css模块和js模块分开打包---------extract-text-webpack-plugin,在生产环境中我们通常会利用浏览器的缓存来提高用户体验，用上了webpack的hash,分开打包管理不同hash
11. 图片hash处理---------------------使用file-loader打包的图片会给每张图片都生成一个随机的hash值作为图片的名字
12. webpack错误提示------------------Friendly-errors-webpack-plugin识别某些类别的webpack错误，并清理，聚合和优先级，以提供更好的开发人员体验
13. webpack编辑速度提升--------------happypack将文件解析任务分解成多个子进程并发执行
14. 内联css和js----------------------html-webpack-inline-source-plugin 是 html-webpack-plugin 的第三方扩展插件，通过增加一个 {inlineSource: 'regex string'} 选项来内联你的静态文件到 html 中
15. html-webpack-plugin-------------不多说
16. webpack的一些插件----------------webpack-merge配置分类，webpack-dev-sever本地代理服务，webpack-parallel-uglify-plugin开启多个子进程，把对多个文件压缩的工作分别给多个子进程去完成，但是每个子进程还是通过UglifyJS去压缩代码
17. 一些命令行或操作cmd的包-----------shell rimraf
18. 压缩css资源----------------------optimize-css-assets-webpack-plugin
19. 自动获取电脑空闲端口--------------portfinder
20. import引用样式-------------------postcss全家桶
21. 控制版本号-----------------------semver
22. 压缩js优化-----------------------uglifyjs-webpack-plugin
23. 其他loader-----------------------看情况引用