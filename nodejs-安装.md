## 下载
- [nodejs-zh_cn -( https://nodejs.org/zh-cn )](https://nodejs.org/zh-cn)

## 安装
## 配置
```sh
# 设置缓存
npm config set cache "E:\nodejs_install_path\node_cache"
# 设置全局模块
npm config set prefix "E:\nodejs_install_path\node_global"
# 换源
npm config set registry https://registry.npmmirror.com/
```
### 换源
```sh
# 1. 使用nrm
npm i -g nrm

nrm ls # 查看可用的源
#   npm ---------- https://registry.npmjs.org/
#   yarn --------- https://registry.yarnpkg.com/
#   tencent ------ https://mirrors.cloud.tencent.com/npm/
#   cnpm --------- https://r.cnpmjs.org/
#   taobao ------- https://registry.npmmirror.com/
#   npmMirror ---- https://skimdb.npmjs.com/registry/

nrm use taobao

# 2. 直接使用地址
npm config set registry https://registry.npmmirror.com/
```

## path配置
- node 安装目录
- node安装目录 下的 node_global 目录
