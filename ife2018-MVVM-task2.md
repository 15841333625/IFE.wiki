# 用 webpack4 快速搭建开发san helloworld
目标：
* 支持js、css格式的解析
* 区分 development / production 环境
* 使用npm scripts设罝dev、test、build命令
* 写一个san组件并在浏览器中显示hello world
* 使用babel-loader进行js代码转换

## 使用 npm 初始化生成 package.json 文件
   这里使用的是国内的淘宝镜像 cnpm<br/>
   ![init](images/2_1.png)
## 安装 webpack 到项目中<br/>
   ![install webpack](images/2_2.png)<br/>
   关于 --save-dev，webpack文档中给的解释为> 在安装一个要打包到生产环境的安装包时，你应该使用 npm install --save，如果你在安装一个用于开发环境的安装包（例如，linter, 测试库等），你应该使用 npm install --save-dev。
### 新建 src 和 dist 文件夹
   在 src 文件夹中新建 index.js，在 dist 文件夹中新建 index.html 文件，目录为<br/>
   ![contents](images/2_3.png)<br/>src 中保存源文件，dist 中为 webpack 生成的压缩后的文件，index.html 中的代码为<br>
   `<!DOCTYPE html>
    <html lang="en">
    <head>
		<meta charset="utf-8">
		<meta name="viewport" content="width=device-width, initial-scale=1.0">
		<title>task2</title>
    </head>

    <body>
    <script src="bundle.js"></script>
    </body>
    </html>
    `