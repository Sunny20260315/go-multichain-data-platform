# go-multichain-data-platform
企业级多链链上数据中台，对标区块链浏览器后端、交易所链上风控系统。

---

> 7年前端转型Go链开发实战项目，全程企业级工程化，解决区块回滚、RPC限流、断点续传、并发同步等真实业务痛点。

---

## ✨ 核心能力
- 多链支持：ETH / BSC / Polygon 主网&测试网区块同步
- 全量解析：普通转账、ERC20/ERC721合约交易、合约事件Topic解析
- 企业级保障：断点续传、幂等防重复、RPC限流、并发协程池、Redis热点缓存
- 对外服务：Gin RESTful API，支持地址交易查询、余额查询、大额交易监控
- 一键部署：Docker + Docker Compose 开箱即用
- 支持更多公链
- 接入 Prometheus 监控
- 增加链上异常交易检测

## 🛠️ 技术栈
- 核心：Go 1.22+, go-ethereum, ethclient
- 后端：Gin, Gorm, Redis
- 存储：MySQL, Redis
- 工程化：Zap日志、Viper配置、定时任务、Docker

## 📊 架构图
待补充

## 🚀 快速开始
```bash
git clone https://github.com/Sunny20260315/go-multichain-data-platform.git
cd go-multichain-data-platform
docker-compose up -d
```

## ⭐ Star
如果对你学习 Go 链开发、企业级实战有帮助，欢迎 Star，持续更新更多链上实战功能！

## 🤝 贡献
欢迎 Issue / PR，一起完善企业级链上服务最佳实践。
