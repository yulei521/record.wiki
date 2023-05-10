## polyfills

`polyfill`和`代码编译(renderLegacyChunks)`是两个概念， 前者是添加额外的代码来使得旧浏览器支持某些特性，后者是把浏览器不认识的语法转化为可以运行的语法。主流的 polyfills 库为 [[core-js](https://link.juejin.cn/?target=https%3A%2F%2Fgithub.com%2Fzloirock%2Fcore-js)](https://link.juejin.cn/?target=https%3A%2F%2Fgithub.com%2Fzloirock%2Fcore-js)。

### babel语法转译

对于部分新语法，单靠 polyfill 是无法实现的，类似的新语法，由于依赖浏览器内核的词法解析，低版本浏览器是无法通过补丁形式解决的。例如

- [[optional-chaining ( a?.b )](https://link.juejin.cn/?target=https%3A%2F%2Fbabeljs.io%2Fdocs%2Fen%2Fbabel-plugin-proposal-optional-chaining)](https://link.juejin.cn?target=https%3A%2F%2Fbabeljs.io%2Fdocs%2Fen%2Fbabel-plugin-proposal-optional-chaining)
- [[nullish-coalescing-operator ( a ?? 10 )](https://link.juejin.cn/?target=https%3A%2F%2Fbabeljs.io%2Fdocs%2Fen%2Fbabel-plugin-proposal-nullish-coalescing-operator)](https://link.juejin.cn?target=https%3A%2F%2Fbabeljs.io%2Fdocs%2Fen%2Fbabel-plugin-proposal-nullish-coalescing-operator)
- [[logical-assignment-operators ( a ||= 10 )](https://link.juejin.cn/?target=https%3A%2F%2Fbabeljs.io%2Fdocs%2Fen%2Fbabel-plugin-proposal-logical-assignment-operators)](https://link.juejin.cn?target=https%3A%2F%2Fbabeljs.io%2Fdocs%2Fen%2Fbabel-plugin-proposal-logical-assignment-operators)

这种语法只能通过语法转译，在构建时就返回低版本浏览器能够运行的代码，主流的转译工具就是 [[babel](https://link.juejin.cn/?target=https%3A%2F%2Fbabeljs.io%2F)](https://link.juejin.cn/?target=https%3A%2F%2Fbabeljs.io%2F) 。

#### 原理

+ 构建时，通过词法分析，将其解析为抽象语法树
+ 抽象语法树转换为兼容低版本浏览器的抽象语法树
+ 用新的抽象语法树生成低版本的js代码即可

## @babel/preset-env

基于 core-js 封装的上层插件 [[@babel/preset-env](https://link.juejin.cn/?target=https%3A%2F%2Fbabeljs.io%2Fdocs%2Fen%2Fbabel-preset-env)](https://link.juejin.cn/?target=https%3A%2F%2Fbabeljs.io%2Fdocs%2Fen%2Fbabel-preset-env)，通过在文件中 (.browserslist) 声明浏览器版本，设置最低兼容的语法版本来控制 polyfills 的代码体积，避免引入过多且不必要的 polyfills。

## polyfill.io

无论是 core-js 还是 @babel/preset-env，都是在构建时生成 polyfills 代码，无论低版本浏览器还是高版本浏览器加载的是一样的代码，无法进一步优化。Vite 官网提到的 [[polyfill.io](https://link.juejin.cn/?target=https%3A%2F%2Fpolyfill.io%2Fv3%2F)](https://link.juejin.cn/?target=https%3A%2F%2Fpolyfill.io%2Fv3%2F) 可以在浏览器运行时（runtime），动态加载 polyfills。通过服务端识别请求头 User-agent，并按需返回 polyfills。

polyfill.io 缺点：

- 需要请求第三方的 URL，由于 polyfills 需要在所有业务代码之前执行的特点，如果出现外网波动，可能会造成后续代码阻塞，导致更长的白屏（可以通过私有化部署解决）
- 国内浏览器 User-agent 可能识别不准确（例子中 2345 的双核浏览器，还有一些偏门的浏览器可能会有隐患）

## runtime

`runtime`的**核心思想是以引入替换的方式来解决兼容性问题**。

`@babel/runtime`只能处理语法替换;

`@babel/runtime-corejs2`相比较`@babel/runtime`增加了`core-js@2`来支持全局构造函数和静态方法兼容;

`@babel/runtime-corejs3`相比较`@babel/runtime-corejs2`**支持了实例方法的兼容**，同时还支持对`ECMAScript`提案的`api`进行模拟。



##  @babel/plugin-transform-runtime

`@babel/plugin-transform-runtime`就是为了方便`@babel/runtime`的使用。通过`ast`的分析，自动识别并替换代码中的新`api`，解决手动`require`的烦恼。

+ [babel深入理解](https://juejin.cn/post/6844903886654799885)