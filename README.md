# 🌐 ProxyPool

### Proxy-Pool-Actions

部署在github的代理爬虫，供主代码调用

[主代码仓库](https://github.com/limingda1212/ProxyPool.git)

### Actions当前状态

- 爬取并验证新代理
![Proxy Pool Update](https://github.com/LiMingda-101212/Proxy-Pool-Actions/actions/workflows/Crawl-and-verify-new-proxies.yml/badge.svg)

- 重新验证已有代理
![Proxy Pool Update](https://github.com/LiMingda-101212/Proxy-Pool-Actions/actions/workflows/Update-existing-proxies.yml/badge.svg)

### csv代理池数据格式
```
类型,代理,分数,是否支持中国,是否支持国际,是否为透明代理,检测到的IP
Type,Proxy:Port,Score,China,International,Transparent,DetectedIP

Type -> 类型,支持http/socks
Proxy:Port -> 代理:端口(Proxy:Port)
Score -> 积分,0-100,直观反映代理稳定性
China -> 是否支持中国,True/False,使用中国的网站验证(现在用的Baidu)
International -> 是否支持国际,True/False,使用国际的网站验证(现在用的Google)
Transparent -> 是否为透明代理,True/False,与本机ip进行对比
DetectedIP -> 检测到的IP,unknown/ip/dict,有的可能很详细
```

### 项目结构
```
ProxyPool

├── <Github Actions> Proxy-Pool-Actions/    # github actions爬虫部署
│      ├── actions_main.py
│      ├── proxies.csv
│      ├── README.md
│      ├── data/
│      │      └── config.json
│      └── .github/workflows/
│                      ├── Crawl-and-verify-new-proxies.yml
│                      └── Update-existing-proxies.yml
│
└── <本地 Local> ProxyPool/
        ├── main.py                    # 主入口
        │
        ├── core/                      # 核心模块
        │   ├── __init__.py
        │   ├── config.py             # 配置读取/保存
        │   └── menu.py               # 主菜单
        │
        ├── collectors/               # 采集层
        │   ├── __init__.py
        │   ├── web_crawler.py       # 网页爬虫
        │   └── file_loader.py       # 文件加载
        │
        ├── validators/               # 验证层
        │   ├── __init__.py
        │   ├── base_validator.py    # 基础验证
        │   ├── browser_validator.py # 浏览器验证
        │   └── security_checker.py  # 安全验证
        │
        ├── schedulers/               # 调度层
        │   ├── __init__.py
        │   ├── manual_scheduler.py  # 手动调度
        │   ├── api_server.py        # API服务
        │   └── pool_monitor.py      # 代理池状态监控
        │
        ├── storage/                  # 存储层
        │   ├── __init__.py
        │   └── database.py          # 数据库操作
        │
        ├── sync/                     # 同步层
        │   ├── __init__.py
        │   └── github_sync.py       # GitHub同步
        │
        ├── utils/                    # 工具函数
        │   ├── __init__.py
        │   ├── helpers.py           # 通用工具
        │   ├── change_configs.py     # 修改设置
        │   ├── playwright_check.py    # 检查playwright安装
        │   ├── signal_manager.py     # 信号处理
        │   ├── use_api.py            # api使用
        │   └── interrupt_handler.py # 中断处理
        │
        ├── data/                     # 数据文件
        │   ├── config.json          # 配置文件
        │   ├── proxies.db          # 数据库文件
        │   ├── settings.py          # 数据存储
        │   └── web/                 # 网页文件
        │       └── index.html
        │
        └── interrupt/               # 中断记录目录
            └── *.csv
```

## 声明

*本项目仅限个人自己使用，禁止使用本项目进行营利和做其他违法事情，产生的一切后果本项目概不负责*
