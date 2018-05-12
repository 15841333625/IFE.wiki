# 用 webpack4 快速搭建开发san helloworld
目标：
* 支持js、css格式的解析
* 区分 development / production 环境
* 使用npm scripts设罝dev、test、build命令
* 写一个san组件并在浏览器中显示hello world
* 使用babel-loader进行js代码转换

## 使用 npm 初始化生成 package.json 文件
   这里使用的是国内的淘宝镜像 cnpm<br/>
`
$ cnpm init -y
`<br/>
   ![init](images/2_1.png)
## 安装 webpack
`
$ cnpm install webpack webpack-cli --save-dev 
`<br/>
   关于 --save-dev，webpack文档中给的解释为> 在安装一个要打包到生产环境的安装包时，你应该使用 npm install --save，如果你在安装一个用于开发环境的安装包（例如，linter, 测试库等），你应该使用 npm install --save-dev。
### 新建 src 和 dist 文件夹
   在 src 文件夹中新建 index.js，在 dist 文件夹中新建 index.html 文件，目录为<br/>
   ![content](images/2_3.png)<br/>src 中保存源文件，dist 中为 webpack 生成的压缩后的文件，index.html 中的代码为<br>
 ```  
    <!DOCTYPE html>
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
 ```
### 新建webpack.config.js文件
  webpack.config.js中的内容为<br/>
  
```
const path = require('path');

module.exports = {
  entry: './src/index.js',  //入口地址
  output: {
    filename: 'bundle.js',  //在dist文件夹中生成的压缩后的js文件
    path: path.resolve(__dirname, 'dist')
  },
  module: {
      rules: [
        {
            test: /.js$/,
            exclude: /node_modules/,
            use: {
                loader: "babel-loader" // 将 ES6 编译成 ES5
            }
        },
        {
            test: /.san$/,
            exclude: /node_modules/,
            use: {
                loader: "san-loader" // 编译 san 语法
            }
        },
        {
            test: /.css$/,
            exclude: /node_modules/,
            use: [ 'style-loader', 'css-loader' ] // 将编译完成的css插入html中
        }
      ]
   }
};
```

将package.json中的scrips改为<br/>
```
"scripts": {
    "test": "echo \"Error: no test specified\" && exit 1",
    "dev": "webpack --mode development",
    "build": "webpack --mode production"
},
```

## 安装babel
### 新建.babelrc文件
内容为<br/>
```
{
    "presets": [
        "env"
    ]
}
```
### 命令行：
`
$ cnpm install --save-dev babel-loader babel-core
`<br/>
`
$ cnpm install babel-preset-env --save-dev
`<br/>
**注意**: 因为 npm 2.x 下载依赖的关系，在使用 npm 2.x 运行 Babel 6.x 的项目时，可能会引起性能问题。
## 使用San写一个helloworld
### 使用npm安装San
命令行中输入<br/>
`
$ cnpm install --save-dev san
`
### 安装San loader
`
$ cnpm install --save-dev san-loader
`
### 编写San应用
在index.js中编写:<br/>
```
import san from 'san';
var MyApp = san.defineComponent({
    template: '<p>Hello {{name}}!</p>',

    initData: function () {
        return {
            name: 'World'
        };
    }
});

var myApp = new MyApp();
myApp.attach(document.body);
```
### 安装css loader
`
$ cnpm install --save-dev style-loader css-loader 
`
## 最后就可以运行啦
`
$ cnpm run build
`