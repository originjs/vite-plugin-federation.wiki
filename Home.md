# Vite Module Federation

## 背景知识
* [Webpack Module Federation](https://webpack.js.org/concepts/module-federation/)
* [Webpack 5 Module Federation: JavaScript 架构的变革者](https://zhuanlan.zhihu.com/p/120462530)
* [三大应用场景调研，Webpack 新功能 Module Federation 深入解析](https://developer.aliyun.com/article/755252)
* [Webpack5 跨应用代码共享 - Module Federation](https://segmentfault.com/a/1190000024449390)


## 基本概念
![federation](D:\git\vite-plugin-federation.wiki\images\federation.png)
- Remote: 远程模块不属于当前构建，在运行时从所谓的容器加载。
- Host：消费其他 Remote 的本地模块。
- Shared: 共享模块是指既可重写的又可作为向嵌套容器提供重写的模块。它们通常指向每个构建中的相同模块，例如相同的库。
## 实现方案
* [Remote端暴露模块](./remote)
* [Host端消费Remote模块](./Host)
* [Shared共享](./shared)
* [CSS 样式模块](./Css in Remote)

