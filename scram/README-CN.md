# wang-crypto-scram

纯 Wang 客户端 SCRAM-SHA-256 挑战/证明/签名辅助包。`Start` 生成首帧，`BuildFinal` 校验服务器挑战并生成证明，`VerifyServerFinal` 校验签名。仅明确可打印 ASCII 用户名/密码，独立新鲜随机 nonce、严格属性顺序、规范 Base64 盐及4096–100000次迭代。拒绝降级、无隐式随机、无网络、无外部 C 依赖、无 SHA1/PLUS/SASLprep 全量实现。调用方必须保证传输可信、单次会话顺序、认证完成前不发送业务请求、失败不重放，不记录证明或凭证。

已验证 RFC7677 精确向量、错误密码/签名及异常挑战，Mac VM/native 各2/2。详见 [English README](README.md)。
