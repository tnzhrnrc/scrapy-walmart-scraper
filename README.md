# Scrapy Walmart 抓取教程：从零搭建稳定的沃尔玛商品数据采集系统，怎样绕过反爬才是关键？

去年我接了个比价项目，需要每天抓取沃尔玛上三千多个 SKU 的价格和库存。听起来不难对吧？我用 Scrapy 写了个爬虫，跑了不到二十分钟就被封 IP 了。换代理池，过了一天又被封。折腾了整一周，才摸清楚沃尔玛反爬的套路。

这篇文章就是我踩完坑之后的完整记录——从 Scrapy 项目搭建、沃尔玛页面结构解析，到最终用 ScraperAPI 彻底解决 IP 轮换和验证码问题的全流程。

> **ScraperAPI**——专为大规模网页抓取设计的代理 API 服务，自动处理 IP 轮换、浏览器指纹、验证码破解，一行代码接入 Scrapy。我现在所有商业抓取项目都跑在它上面。

>

## 为什么沃尔玛是最难抓的电商之一

沃尔玛的反爬机制比亚马逊还激进。几个核心难点：

1. **动态渲染**——商品详情页大量内容通过 JavaScript 异步加载，传统 requests 拿到的 HTML 是空壳

2. **行为检测**——请求频率、鼠标轨迹、TLS 指纹都在监控范围内

3. **IP 信誉系统**——数据中心 IP 基本秒封，住宅代理也会在高频请求后被标记

4. **验证码拦截**——PerimeterX（现在叫 HUMAN）的 Bot 检测，触发后整个 IP 段都会被拉黑

我试过自建代理池。成本高、维护累，而且沃尔玛的封禁策略更新很快，上周还能用的方案这周就失效了。

## Scrapy 项目基础搭建

先把骨架搭起来。假设你已经装好了 Python 3.8+ 和 Scrapy：

```bash

scrapy startproject walmart_scraper

cd walmart_scraper

scrapy genspider walmart www.walmart.com

```

项目结构：

```

walmart_scraper/

├── scrapy.cfg

└── walmart_scraper/

├── __init__.py

├── items.py

├── middlewares.py

├── pipelines.py

├── settings.py

└── spiders/

└── walmart.py

```

### 定义数据模型

在 `items.py` 里定义你要抓的字段：

```python

import scrapy

class WalmartItem(scrapy.Item):

product_name = scrapy.Field()

price = scrapy.Field()

original_price = scrapy.Field()

rating = scrapy.Field()

review_count = scrapy.Field()

availability = scrapy.Field()

seller = scrapy.Field()

product_url = scrapy.Field()

sku_id = scrapy.Field()

```

## 沃尔玛页面结构解析

沃尔玛的商品页有两种数据获取路径：

**路径一：HTML 内嵌 JSON**

沃尔玛会在页面源码中嵌入一个 `<script id="__NEXT_DATA__">` 标签，里面是完整的商品 JSON 数据。这是最稳定的提取方式：

```python

import json

import scrapy

from walmart_scraper.items import WalmartItem

class WalmartSpider(scrapy.Spider):

name = "walmart"

def start_requests(self):

urls = [

"https://www.walmart.com/ip/某商品ID",

]

for url in urls:

yield scrapy.Request(url=url, callback=self.parse)

def parse(self, response):

script_tag = response.xpath(

'//script[@id="__NEXT_DATA__"]/text()'

).get()

if not script_tag:

self.logger.warning(f"未找到数据脚本: {response.url}")

return

data = json.loads(script_tag)

product_data = data.get("props", {}).get("pageProps", {}).get("initialData", {}).get("data", {}).get("product", {})

item = WalmartItem()

item["product_name"] = product_data.get("name", ")

item["price"] = product_data.get("priceInfo", {}).get("currentPrice", {}).get("price")

item["original_price"] = product_data.get("priceInfo", {}).get("wasPrice", {}).get("price")

item["rating"] = product_data.get("averageRating")

item["review_count"] = product_data.get("numberOfReviews")

item["availability"] = product_data.get("availabilityStatus", "")

item["product_url"] = response.url

yield item

```

**路径二：搜索结果页批量抓取**

如果你要抓某个品类下的所有商品，需要从搜索页入手：

```python

def parse_search(self, response):

script_tag = response.xpath(

'//script[@id="__NEXT_DATA__"]/text()'

).get()

if script_tag:

data = json.loads(script_tag)

items = data.get("props", {}).get("pageProps", {}).get("initialData", {}).get("searchResult", {}).get("itemStacks", [])

for stack in items:

for product in stack.get("items", []):

product_url = f"https://www.walmart.com/ip/{product.get('id', '')}"

yield scrapy.Request(

url=product_url,

callback=self.parse

)

```

这段代码在本地跑，大概率第三页就会被拦截。接下来才是重点。

## 接入 ScraperAPI 解决反爬问题

我试过的方案对比：

- 免费代理池：成功率不到 10%，速度慢到没法用

- 自建住宅代理：月成本 300 美元起，还要自己维护轮换逻辑

- ScraperAPI：一行代码接入，成功率稳定在 95% 以上

ScraperAPI 的工作原理很简单——你把目标 URL 发给它的 API 端点，它帮你处理 IP 轮换、浏览器指纹模拟、验证码自动破解，然后把干净的 HTML 返回给你。

### 方式一：直接修改请求 URL

最简单的接入方式，改一下 `start_requests`：

```python

class WalmartSpider(scrapy.Spider):

name = "walmart"

api_key = "你的ScraperAPI密钥"

def start_requests(self):

target_urls = [

"https://www.walmart.com/ip/某商品ID",

"https://www.walmart.com/search?q=laptop",

]

for url in target_urls:

api_url = f"http://api.scraperapi.com?api_key={self.api_key}&url={url}&render=true"

yield scrapy.Request(url=api_url, callback=self.parse)

```

`render=true` 参数会启用无头浏览器渲染，确保 JavaScript 动态加载的内容也能拿到。

### 方式二：通过 Scrapy 中间件接入（推荐）

如果你的爬虫已经写好了，不想改每个请求，用中间件更优雅：

```python

# middlewares.py

from urllib.parse import urlencode

class ScraperAPIMiddleware:

SCRAPERAPI_URL = "http://api.scraperapi.com"

def __init__(self, api_key):

self.api_key = api_key

@classmethod

def from_crawler(cls, crawler):

return cls(

api_key=crawler.settings.get("SCRAPERAPI_KEY")

)

def process_request(self, request, spider):

params = {

"api_key": self.api_key,

"url": request.url,

"render": "true","country_code": "us",

}

request = request.replace(

url=f"{self.SCRAPERAPI_URL}?{urlencode(params)}"

)

return None

```

在 `settings.py` 中启用：

```python

SCRAPERAPI_KEY = "你的ScraperAPI密钥"

DOWNLOADER_MIDDLEWARES = {

"walmart_scraper.middlewares.ScraperAPIMiddleware": 350,

}

# 降低并发，避免触发 API 限流

CONCURRENT_REQUESTS = 5

DOWNLOAD_DELAY = 1

```

### 方式三：ScraperAPI 的异步批量端点

如果你要抓几万个 URL，用异步批量接口效率更高。提交任务后轮询结果：

```python

import requests

import json

def submit_batch_job(urls, api_key):

payload = {

"apiKey": api_key,

"urls": urls,

"apiParams": {

"render": "true",

"country_code": "us"

}

}

response = requests.post(

"https://async.scraperapi.com/batchjobs",

json=payload

)

return response.json()

```

我那个比价项目最终用的就是这个方案。三千个 SKU，每天凌晨跑一次，四十分钟内全部完成。

## 实战技巧：提高抓取成功率

几个我踩坑后总结的经验：

### 请求头伪装

即使用了 ScraperAPI，合理的请求头仍然有帮助：

```python

# settings.py

DEFAULT_REQUEST_HEADERS = {

"Accept": "text/html,application/xhtml+xml,application/xml;q=0.9,*/*;q=0.8",

"Accept-Language": "en-US,en;q=0.9",

"Accept-Encoding": "gzip, deflate, br",

}

```

### 错误重试策略

网络抓取不可能 100% 成功，合理的重试机制很重要：

```python

# settings.py

RETRY_TIMES = 3

RETRY_HTTP_CODES = [500, 502, 503, 504, 408, 429]

# 自定义重试中间件

DOWNLOADER_MIDDLEWARES = {

"scrapy.downloadermiddlewares.retry.RetryMiddleware": 90,

"walmart_scraper.middlewares.ScraperAPIMiddleware": 350,

}

```

### 数据存储管道

抓到的数据存到 JSON Lines 或数据库：

```python

# pipelines.py

import json

class JsonLinePipeline:

def open_spider(self, spider):

self.file = open("walmart_products.jsonl", "w", encoding="utf-8")

def close_spider(self, spider):

self.file.close()

def process_item(self, item, spider):

line = json.dumps(dict(item), ensure_ascii=False) + "\n"

self.file.write(line)

return item

```

### 增量抓取逻辑

每天全量抓太浪费。我的做法是维护一个 SKU 列表，只抓价格变动过的：

```python

import redis

class DuplicateFilterPipeline:

def __init__(self):

self.redis_client = redis.Redis(host="localhost", port=6379, db=0)

def process_item(self, item, spider):

sku = item.get("sku_id")

price = item.get("price")

cached_price = self.redis_client.get(f"walmart:{sku}:price")

if cached_price and float(cached_price) == price:

# 价格没变，跳过

return item

# 价格变了，更新缓存并标记

self.redis_client.set(f"walmart:{sku}:price", price)

item["price_changed"] = True

return item

```

## ScraperAPI 套餐选择指南

根据你的抓取规模选合适的方案。我从 Hobby 起步，项目跑起来后升到了 Business。

| 套餐名 | 月请求量 | 并发数 | 地理定位 | 价格 | 适合人群 | 专属链接 |
| --- | --- | --- | --- | --- | --- | --- |
| Free Trial | 5,000 次 | 5 | 支持 | 免费 | 刚开始学爬虫、验证可行性 | |
| Hobby | 100,000 次 | 20 | 支持 | $49/月 | 个人项目、小规模数据监控 | |
| Startup | 500,000 次 | 50 | 支持 | $149/月 | 中型电商监控、SEO 数据采集 | |
| Business | 3,000,000 次 | 100 | 支持 | $299/月 | 大规模商业抓取、多站点监控 | |
| Enterprise | 自定义 | 自定义 | 全球节点 | 联系销售 | 企业级数据管线、定制需求 | |

## 常见问题

### Scrapy 抓沃尔玛一直返回 403 怎么办？

403 说明你的请求被沃尔玛的反爬系统识别了。最常见的原因是 IP 信誉差或缺少浏览器指纹。接入 ScraperAPI 后把 `render` 参数设为 `true`，它会用真实浏览器环境发起请求，基本能解决这个问题。我之前每天被封几十次，换了之后稳定跑了三个月没出过问题。

### ScraperAPI 的 render 参数什么时候需要开？

沃尔玛的商品页和搜索结果页都建议开。虽然开了之后每次请求消耗的额度会多一些（大约 10 个 credit），但不开的话很多动态内容拿不到，得不偿失。如果你只抓静态页面（比如某些分类列表页），可以关掉省额度。

### 抓取频率设多少合适？

我的经验是通过 ScraperAPI 抓取时，并发 5-10、每次请求间隔 1-2 秒就够了。不需要太激进——ScraperAPI 内部已经做了 IP 轮换和请求分散，你这边控制好总并发就行。我跑三千个 SKU，设 `CONCURRENT_REQUESTS = 5`，四十分钟跑完。

### 沃尔玛的数据结构会经常变吗？

会。大概每两三个月沃尔玛会调整一次前端结构。`__NEXT_DATA__` 里的 JSON 路径可能会变。我的做法是写一个简单的监控脚本，每天抓一个固定商品验证数据完整性，一旦字段缺失就触发告警。

### 抓到的数据可以商用吗？

这个要看你的具体用途和所在地区的法律。价格监控、市场调研在大多数地区是合法的商业行为。但不要抓用户隐私数据，也不要用抓到的内容直接复制发布。

### ScraperAPI 和自建代理池比，长期成本哪个低？

我算过一笔账。自建住宅代理池，光代理费每月至少 200-300 美元，加上服务器、维护时间、封禁后的调试成本，实际月支出在 500 美元以上。ScraperAPI 的 Business 套餐 299 美元给三百万次请求，对大多数项目来说绰绰有余，而且省下来的时间可以做更有价值的事。

## 完整项目代码汇总

把上面的代码整合起来，一个可以直接跑的完整爬虫：

```python

# spiders/walmart.py

import json

import scrapy

from walmart_scraper.items import WalmartItem

class WalmartSpider(scrapy.Spider):

name = "walmart"

custom_settings = {

"CONCURRENT_REQUESTS": 5,

"DOWNLOAD_DELAY": 1,

"RETRY_TIMES": 3,

}

def __init__(self, search_query=None, *args, **kwargs):

super().__init__(*args, **kwargs)

self.search_query = search_query or "laptop"

def start_requests(self):

url = f"https://www.walmart.com/search?q={self.search_query}"

yield scrapy.Request(url=url, callback=self.parse_search)

def parse_search(self, response):

script_tag = response.xpath(

'//script[@id="__NEXT_DATA__"]/text()'

).get()

if not script_tag:

self.logger.error("搜索页数据提取失败")

return

data = json.loads(script_tag)

search_data = (

data.get("props", {})

.get("pageProps", {})

.get("initialData", {})

.get("searchResult", {})

item_stacks = search_data.get("itemStacks", [])

for stack in item_stacks:

for product in stack.get("items", []):

product_id = product.get("id")

if product_id:

product_url = f"https://www.walmart.com/ip/{product_id}"

yield scrapy.Request(

url=product_url,

callback=self.parse_product

)

# 翻页

pagination = search_data.get("paginationV2", {})

next_page = pagination.get("next")

if next_page:

yield scrapy.Request(

url=f"https://www.walmart.com{next_page}",

callback=self.parse_search

)

def parse_product(self, response):

script_tag = response.xpath(

'//script[@id="__NEXT_DATA__"]/text()'

).get()

if not script_tag:

return

data = json.loads(script_tag)

product = (

data.get("props", {})

.get("pageProps", {})

.get("initialData", {})

.get("data", {})

.get("product", {})

)

item = WalmartItem()

item["product_name"] = product.get("name", "")

item["price"] = (

product.get("priceInfo", {})

.get("currentPrice", {})

.get("price")

)

item["original_price"] = (

product.get("priceInfo", {})

.get("wasPrice", {})

.get("price")

)

item["rating"] = product.get("averageRating")

item["review_count"] = product.get("numberOfReviews")

item["availability"] = product.get("availabilityStatus", "")

item["seller"] = (

product.get("seller", {}).get("name", "Walmart")

)

item["product_url"] = response.url

item["sku_id"] = product.get("usItemId", "")

yield item

```

运行命令：

```bash

scrapy crawl walmart -a search_query="wireless earbuds" -o results.jsonl

```

配合 ScraperAPI 中间件，这套代码可以稳定抓取沃尔玛上任意品类的商品数据。我用它跑了半年，中间只因为沃尔玛改版调整过一次 JSON 路径。

---

如果你也在做电商数据抓取，我的建议是：别在反爬对抗上浪费时间。把精力放在数据清洗和业务逻辑上，反爬这块交给专业工具。ScraperAPI 提供 5000 次免费请求，足够你验证整个流程是否跑通。

👉 [现在注册 ScraperAPI，免费额度直接开始你的沃尔玛抓取项目](https://www.scraperapi.com/?fp_ref=coupons)
