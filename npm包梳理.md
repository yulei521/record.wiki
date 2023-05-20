### dotenv
[dotenv](https://www.npmjs.com/package/dotenv) Dotenv 是一个零依赖的模块，它能将环境变量中的变量从 .env 文件加载到 process.env 中。
```
const result = dotenv.config({ path: '.env' })

if (result.error) {
  throw result.error
}

console.log(result.parsed)
```
