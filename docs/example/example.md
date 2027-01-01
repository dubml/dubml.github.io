> 未完成撰写的文档，因为版本迭代过快，跟新版本会存在一定差异，后续会进行补充完善。

| 服务名称 | 语言 | 端口 | 数据库 | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| frontend (gateway) | Go | 8080 | 无 | 静态托管 Vue 3 单页应用并转发 `/api/*` |
| ad | Go | 9001 | 无 | 广告推荐服务 |
| cart | Python | 9002 | SQLite (`online_bontique_demo/data/cart-service.db`) | 购物车管理服务 |
| checkout | Go | 9003 | 无 | 结算与订单编排服务 |
| currency | Rust | 9004 | SQLite (`online_bontique_demo/data/currency-service.db`) | 货币转换服务 |
| email | PHP | 9005 | 无 | 订单邮件通知模拟服务 |
| payment | PHP | 9006 | 无 | 支付交易模拟服务 |
| product-catalogs | Rust | 9007 | SQLite (`online_bontique_demo/data/product-catalogs-service.db`) | 商品目录服务 |
| recommendation | Go | 9008 | 无 | 商品推荐服务 |
| shipping | PHP | 9009 | 无 | 物流运费与发货服务 |