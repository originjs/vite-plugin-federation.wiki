## 概述

`Shared` 主要是为了 防止`host` 端和 `remote` 端多次加载相同依赖而设置的。

## 打包阶段

打包阶段依赖于 `rollup` 的打包功能，当你在 `rollup.config.js/vite.config.js` 中配置如下代码时

 ``` javascript
 plugins:[
   federation ({
     shared:['vue','vuex']
   })
 ]
 ```

`federation` 插件会在 `rollup options` 钩子时读取 `shared` 相关配置，然后将其作为入口文件打包，也就是将会把 `vue`、`vuex` 作为入口文件，类似于下面的配置，`__rf_input` 开头的是根据 `shared` 配置加入的入口文件，

r 表示 `rollup`，f 表示 `federation`

``` javascript
input:{
  index: 'src/index.js',
  __rf_input__vue: "vue",
  __rf_input__vuex: "vuex",
}
```



### vite 的特殊处理

如果没有配置 `manualChunks`，vite 默认会提供一个如下的 `manualChunks` 实现

```javascript
function createMoveToVendorChunkFn (config: ResolvedConfig): GetManualChunk {
  const cache = new Map<string, boolean>()
  return (id, { getModuleInfo }) => {
    if (
      id.includes ('node_modules') &&
      !isCSSRequest (id) &&
      staticImportedByEntry (id, getModuleInfo, cache)
    ) {
      return 'vendor'
    }
  }
}
```

简单理解就是如果 `moduleId` 包含了 `node_modules`，就会将这部分全部打包到 `vendor` 中，也就是将所有 `shared` 相关的配置全部打包到一个文件中。

我们需要的是每一个 `shared` 配置都单独打一个包，所以如果检测到用户配置了 `manualChunks` 函数实现（不论是用户配置的还是 `vite` 配置的），都将会代理这个函数，简要实现如下

``` javascript
if (typeof outputOption.manualChunks === 'function') {
  outputOption.manualChunks = new Proxy (outputOption.manualChunks, {
    apply (target, thisArg, argArray) {
      const moduleId = argArray [0]
      //  if id is in shareModuleIds , return id ,else return vite function value
      let find = ''
      for (const sharedMapElement of sharedMap) {
        //shared key,such as vue,vuex...
        const key = sharedMapElement [0]
        //shared values,such as version and so on
        const value = sharedMapElement [1]
        if (value.get ('dependencies')?.has (id)) {
          find = key
          break
        }
      }
      return find ? find : target (argArray [0], argArray [1])
    }
  })
}
```

也就是如果 `moduleId` 如果属于 `shared` 依赖，将会把这部分依赖放到对应的 `shared module` 中，不属于就继续走用户配置的配置函数，这样就能将 `shared` 从 `vite` 的 `vendor` 文件中抽离出来打成单独的 `chunk`



## 运行阶段

 在 `host` 端会将 `host` 端持有的 `shared` 信息挂载到 `window` 对象上，获取 `remote` 端暴露的组件时，组件会使用会优先查找 `window` 上是否有 `shared` 依赖，如果有，将会使用 `window` 上挂载的 `shared` 库，如果没有，才会使用自己的库。

查找的逻辑如下

```javascript
//import React from 'react' changed to dynamic import
let React = (await __rf_fn__import ('react'))['R']

async function __rf_fn__import (name) {
  // global object,It's better to use `globalThis`
  let __rf_var__global = window || node;
  const __rf_var__moduleMap = {'react': './__rf_input__react.js'}
  //if window exists shared module,import
  if (__rf_var__global.__rf_var__shared?.[name]) {
    if (!__rf_var__global.__rf_var__shared [name].lib) {
      __rf_var__global.__rf_var__shared [name].lib = await (__rf_var__global.__rf_var__shared [name].get ())
    }
    return __rf_var__global.__rf_var__shared [name].lib;
  } else {
    //window dont exists shared module,use mine
    return import (__rf_var__moduleMap [name])
  }
}
```



## 字段支持

### import：string | false

是否将当前的sharedItem加入shared，加入表示其他服务可以使用该shared，否则只能自己使用，不会对外暴露

