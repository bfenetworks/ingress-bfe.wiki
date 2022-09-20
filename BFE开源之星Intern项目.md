# 项目信息
- [第一期招募信息](https://github.com/bfenetworks/bfe/wiki/BFE%E5%BC%80%E6%BA%90%E4%B9%8B%E6%98%9FIntern%E6%8B%9B%E5%8B%9F)
- [第一期项目进展](https://github.com/bfenetworks/bfe/wiki/BFE%E5%BC%80%E6%BA%90%E4%B9%8B%E6%98%9FIntern%E9%A1%B9%E7%9B%AE%E8%BF%9B%E5%B1%95)
- [第二期招募信息](https://github.com/bfenetworks/bfe/wiki/BFE%E5%BC%80%E6%BA%90%E4%B9%8B%E6%98%9FIntern%E4%BA%8C%E6%9C%9F%E6%8B%9B%E5%8B%9F)

# 项目详情

## 题目：BFE-Ingress 请求重定向 [![李楠]][loheagn] ![完成][] [![林明]][zhugelianglongming]

K8s 环境下在BFE-Ingress处理请求的过程中，根据用户的配置将满足特定条件的请求做重定向处理，即不将请求转发给后端服务，而直接以指定状态码加重定向URL的形式对请求进行响应。

- [Issue](https://github.com/bfenetworks/ingress-bfe/issues/53)
- [需求分析](https://github.com/bfenetworks/ingress-bfe/issues/53#issuecomment-1168283041)
- [方案设计](https://github.com/bfenetworks/ingress-bfe/issues/53#issuecomment-1168283261)
- [实现](https://github.com/bfenetworks/ingress-bfe/pull/72)
- 测试
  - [设计](https://github.com/bfenetworks/ingress-bfe/issues/53#issuecomment-1184611053)
  - [报告](https://bfenetworks.github.io/ingress-bfe/e2e-test/features/redirect.html)
- [总结](https://github.com/bfenetworks/ingress-bfe/discussions/74)


[李楠]: https://img.shields.io/badge/中选者-李楠-blue
[林明]: https://img.shields.io/badge/导师-林明-red
[loheagn]: https://github.com/loheagn
[zhugelianglongming]: https://github.com/zhugelianglongming
[完成]: https://img.shields.io/badge/状态-完成-brightgreen