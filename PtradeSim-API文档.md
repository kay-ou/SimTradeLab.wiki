Welcome to the ptradeSim wiki!

# ptradeSim API 文档

## 📋 概述

ptradeSim 是一个功能强大的量化交易回测框架，提供了丰富的API接口来支持策略开发。本文档详细介绍了所有可用的API函数及其使用方法。

## 🚀 快速开始

### 基本使用方式

在策略文件中，所有API函数都会自动注入到策略的命名空间中，可以直接调用：

```python
def before_trading_start(context, data):
    # 直接调用API函数，无需导入
    stocks = get_Ashares()
    price_data = get_price(stocks[:5], fields=['close', 'volume'])
    log.info(f"获取到 {len(stocks)} 只股票的数据")
```

## 📊 市场数据接口

### get_price()
获取股票价格数据，支持多种字段和时间频率。

**函数签名：**
```python
get_price(security, start_date=None, end_date=None, frequency='1d', fields=None, count=None)
```

**参数说明：**
- `security`: 股票代码或股票代码列表
- `start_date`: 开始日期
- `end_date`: 结束日期  
- `frequency`: 数据频率 ('1d', '1m', '5m', '15m', '30m', '1h')
- `fields`: 需要的字段列表
- `count`: 返回的数据条数

**支持的字段：**
- **基础价格**: `open`, `high`, `low`, `close`, `volume`
- **扩展字段**: `pre_close`, `change`, `pct_change`, `amplitude`, `turnover_rate`, `vwap`, `amount`, `high_limit`, `low_limit`

**返回值：** pandas.DataFrame

**使用示例：**
```python
# 获取基础价格数据
basic_data = get_price(['STOCK_A', 'STOCK_B'], fields=['open', 'high', 'low', 'close'])

# 获取扩展市场数据
extended_data = get_price('STOCK_A', fields=['close', 'change', 'pct_change', 'turnover_rate'])
```

### get_history()
获取历史数据，支持多种时间频率和数据格式。

**函数签名：**
```python
get_history(count, frequency='1d', field='close', security_list=None, fq=None, 
           include=False, is_dict=False, start_date=None, end_date=None)
```

**参数说明：**
- `count`: 获取的数据条数
- `frequency`: 数据频率 ('1d', '1m', '5m', '15m', '30m', '1h', '1w', '1M')
- `field`: 需要的字段，可以是字符串或列表
- `security_list`: 股票代码列表
- `fq`: 复权类型 ('pre', 'post', None)
- `include`: 是否包含当前时间点
- `is_dict`: 是否返回字典格式
- `start_date`: 开始日期
- `end_date`: 结束日期

**返回值：** dict 或 pandas.DataFrame

**使用示例：**
```python
# 获取最近20天的收盘价
hist_data = get_history(20, field='close', security_list=['STOCK_A', 'STOCK_B'])

# 获取分钟级数据（字典格式）
minute_data = get_history(240, frequency='1m', field=['close', 'volume'], 
                         security_list=['STOCK_A'], is_dict=True)
```

### get_current_data()
获取当前实时市场数据。

**函数签名：**
```python
get_current_data(security=None)
```

**参数说明：**
- `security`: 股票代码或股票代码列表，如果为None则返回所有股票

**返回值：** dict，包含实时市场数据

**数据字段：**
- **基础数据**: `open`, `high`, `low`, `close`, `volume`
- **买卖盘**: `bid1-5`, `ask1-5`, `bid1_volume-5`, `ask1_volume-5`
- **涨跌数据**: `pre_close`, `change`, `pct_change`
- **成交数据**: `amount`, `turnover_rate`
- **其他**: `high_limit`, `low_limit`, `amplitude`, `vwap`

**使用示例：**
```python
# 获取实时数据
current_data = get_current_data(['STOCK_A', 'STOCK_B'])
print(f"STOCK_A当前价格: {current_data['STOCK_A']['close']}")
print(f"STOCK_A买一价: {current_data['STOCK_A']['bid1']}")
```

### get_market_snapshot()
获取市场快照数据。

**函数签名：**
```python
get_market_snapshot(security=None, fields=None)
```

**参数说明：**
- `security`: 股票代码或股票代码列表
- `fields`: 需要的字段列表

**返回值：** pandas.DataFrame

**使用示例：**
```python
# 获取市场快照
snapshot = get_market_snapshot(['STOCK_A', 'STOCK_B'], 
                              fields=['close', 'bid1', 'ask1', 'volume'])
```

### get_technical_indicators()
计算技术指标。

**函数签名：**
```python
get_technical_indicators(security, indicators, period=20, **kwargs)
```

**参数说明：**
- `security`: 股票代码或股票代码列表
- `indicators`: 指标名称或指标名称列表
- `period`: 计算周期，默认20
- `**kwargs`: 其他指标参数

**支持的指标：**
- **趋势指标**: `MA` (移动平均线), `EMA` (指数移动平均线)
- **动量指标**: `MACD` (指数平滑移动平均线), `RSI` (相对强弱指标)
- **波动率指标**: `BOLL` (布林带)
- **摆动指标**: `KDJ` (随机指标)

**返回值：** pandas.DataFrame

**使用示例：**
```python
# 计算移动平均线
ma_data = get_technical_indicators(['STOCK_A'], 'MA', period=20)

# 计算MACD指标
macd_data = get_technical_indicators(['STOCK_A'], 'MACD', 
                                   fast_period=12, slow_period=26, signal_period=9)

# 计算多个指标
multi_indicators = get_technical_indicators(['STOCK_A'], ['MA', 'RSI', 'BOLL'])
```

## 💰 财务数据接口

### get_fundamentals()
获取基本面财务数据。

**函数签名：**
```python
get_fundamentals(stocks, table, fields=None, date=None, start_year=None, 
                end_year=None, report_types=None, merge_type=None, date_type=None)
```

**参数说明：**
- `stocks`: 股票代码或股票代码列表
- `table`: 数据表类型 ('valuation', 'income', 'balance_sheet', 'cash_flow', 'indicator')
- `fields`: 需要的字段列表，如果为None则返回所有字段
- `date`: 查询日期
- 其他参数: 兼容性参数

**数据表类型：**
- **valuation**: 估值指标 - 市值、PE、PB、PS、PCF、换手率
- **income**: 盈利能力 - 营收、净利润、毛利润、营业利润、EPS、ROE、ROA
- **balance_sheet**: 资产负债 - 总资产、总负债、股东权益、流动资产/负债
- **cash_flow**: 现金流 - 经营/投资/筹资现金流、自由现金流
- **indicator**: 运营效率 - 各类周转率、ROE、ROA

**返回值：** pandas.DataFrame

**使用示例：**
```python
# 获取估值指标
valuation = get_fundamentals(['STOCK_A', 'STOCK_B'], 'valuation', 
                           fields=['pe_ratio', 'pb_ratio', 'market_cap'])

# 获取盈利能力指标
income = get_fundamentals(['STOCK_A'], 'income',
                         fields=['revenue', 'net_income', 'roe'])
```

### get_income_statement()
获取损益表数据。

**函数签名：**
```python
get_income_statement(stocks, fields=None, date=None, count=4)
```

**参数说明：**
- `stocks`: 股票代码或股票代码列表
- `fields`: 需要的字段列表
- `date`: 查询日期
- `count`: 返回的报告期数量，默认4期

**支持字段：**
- `revenue`: 营业收入
- `cost_of_revenue`: 营业成本
- `gross_profit`: 毛利润
- `operating_expenses`: 营业费用
- `operating_profit`: 营业利润
- `interest_expense`: 利息费用
- `profit_before_tax`: 税前利润
- `income_tax`: 所得税费用
- `net_income`: 净利润
- `eps_basic`: 基本每股收益
- `eps_diluted`: 稀释每股收益

**使用示例：**
```python
# 获取损益表数据
income_stmt = get_income_statement(['STOCK_A'],
                                  fields=['revenue', 'net_income', 'eps_basic'])
```

### get_balance_sheet()
获取资产负债表数据。

**函数签名：**
```python
get_balance_sheet(stocks, fields=None, date=None, count=4)
```

**支持字段：**
- **资产类**: `total_assets`, `current_assets`, `cash_and_equivalents`, `accounts_receivable`, `inventory`
- **负债类**: `total_liabilities`, `current_liabilities`, `accounts_payable`, `short_term_debt`
- **权益类**: `total_equity`, `share_capital`, `retained_earnings`

**使用示例：**
```python
# 获取资产负债表数据
balance_sheet = get_balance_sheet(['STOCK_A'],
                                 fields=['total_assets', 'total_liabilities', 'total_equity'])
```

### get_cash_flow()
获取现金流量表数据。

**函数签名：**
```python
get_cash_flow(stocks, fields=None, date=None, count=4)
```

**支持字段：**
- **经营活动**: `operating_cash_flow`, `net_income_cf`, `depreciation`
- **投资活动**: `investing_cash_flow`, `capital_expenditure`, `acquisitions`
- **筹资活动**: `financing_cash_flow`, `debt_issuance`, `dividends_paid`
- **汇总**: `free_cash_flow`, `net_cash_change`

**使用示例：**
```python
# 获取现金流数据
cash_flow = get_cash_flow(['STOCK_A'],
                         fields=['operating_cash_flow', 'free_cash_flow'])
```

### get_financial_ratios()
获取财务比率数据。

**函数签名：**
```python
get_financial_ratios(stocks, fields=None, date=None)
```

**支持字段：**
- **流动性比率**: `current_ratio`, `quick_ratio`, `cash_ratio`
- **杠杆比率**: `debt_to_equity`, `debt_to_assets`, `equity_ratio`
- **盈利能力**: `gross_margin`, `operating_margin`, `net_margin`, `roe`, `roa`
- **效率比率**: `asset_turnover`, `inventory_turnover`, `receivables_turnover`
- **估值比率**: `pe_ratio`, `pb_ratio`, `ps_ratio`, `dividend_yield`

**使用示例：**
```python
# 获取财务比率
ratios = get_financial_ratios(['STOCK_A'],
                             fields=['current_ratio', 'roe', 'pe_ratio'])
```

## 🏢 股票信息接口

### get_Ashares()
获取A股股票列表。

**函数签名：**
```python
get_Ashares(date=None)
```

**参数说明：**
- `date`: 查询日期

**返回值：** list，股票代码列表

**使用示例：**
```python
# 获取所有A股股票
all_stocks = get_Ashares()
log.info(f"共有 {len(all_stocks)} 只股票")
```

### get_stock_info()
获取股票基本信息。

**函数签名：**
```python
get_stock_info(stocks, field=None)
```

**参数说明：**
- `stocks`: 股票代码或股票代码列表
- `field`: 需要的字段列表

**支持字段：**
- `stock_name`: 股票名称
- `listed_date`: 上市日期
- `de_listed_date`: 退市日期

**返回值：** dict

**使用示例：**
```python
# 获取股票信息
stock_info = get_stock_info(['STOCK_A'], field=['stock_name', 'listed_date'])
```

### get_stock_name()
获取股票名称。

**函数签名：**
```python
get_stock_name(stocks)
```

**使用示例：**
```python
# 获取股票名称
names = get_stock_name(['STOCK_A', 'STOCK_B'])
```

### get_stock_status()
获取股票状态。

**函数签名：**
```python
get_stock_status(stocks, query_type='ST', query_date=None)
```

**参数说明：**
- `stocks`: 股票代码或股票代码列表
- `query_type`: 查询类型
- `query_date`: 查询日期

**返回值：** dict，股票状态字典

## 💼 交易接口

### order()
下单交易。

**函数签名：**
```python
order(security, amount)
```

**参数说明：**
- `security`: 股票代码
- `amount`: 交易数量（正数买入，负数卖出）

**返回值：** bool，是否成功

**使用示例：**
```python
# 买入1000股
order('STOCK_A', 1000)

# 卖出500股
order('STOCK_A', -500)
```

### order_target()
目标仓位下单。

**函数签名：**
```python
order_target(security, amount)
```

**参数说明：**
- `security`: 股票代码
- `amount`: 目标持仓数量

**使用示例：**
```python
# 调整持仓到2000股
order_target('STOCK_A', 2000)
```

### order_value()
按金额下单。

**函数签名：**
```python
order_value(security, value)
```

**参数说明：**
- `security`: 股票代码
- `value`: 交易金额

**使用示例：**
```python
# 买入10万元的股票
order_value('STOCK_A', 100000)
```

### cancel_order()
取消订单。

**函数签名：**
```python
cancel_order(order_param)
```

**参数说明：**
- `order_param`: 订单参数

## 📊 账户信息接口

### get_initial_cash()
获取初始资金。

**函数签名：**
```python
get_initial_cash(context, max_cash)
```

**参数说明：**
- `context`: 策略上下文
- `max_cash`: 最大资金限制

**返回值：** float，初始资金

### get_num_of_positions()
获取持仓数量。

**函数签名：**
```python
get_num_of_positions(context)
```

**参数说明：**
- `context`: 策略上下文

**返回值：** int，持仓股票数量

## ⚙️ 系统配置接口

### set_commission()
设置手续费。

**函数签名：**
```python
set_commission(commission_ratio, min_commission, type)
```

### set_limit_mode()
设置限价模式。

**函数签名：**
```python
set_limit_mode(mode)
```

### set_universe()
设置股票池。

**函数签名：**
```python
set_universe(stocks)
```

**参数说明：**
- `stocks`: 股票代码或股票代码列表

**使用示例：**
```python
# 设置股票池
set_universe(['STOCK_A', 'STOCK_B', 'STOCK_C'])
```

## 🔧 工具函数

### is_trade()
判断是否为交易模式。

**函数签名：**
```python
is_trade()
```

**返回值：** bool，回测模式下返回False

### get_research_path()
获取研究路径。

**函数签名：**
```python
get_research_path()
```

**返回值：** str，研究路径

### clear_file()
清理文件。

**函数签名：**
```python
clear_file(file_path)
```

**参数说明：**
- `file_path`: 文件路径

### run_interval()
定时运行函数。

**函数签名：**
```python
run_interval(context, func, seconds)
```

**参数说明：**
- `context`: 策略上下文
- `func`: 要运行的函数
- `seconds`: 间隔秒数

## 📝 日志接口

### log
日志对象，支持中文输出。

**可用方法：**
- `log.info(message)`: 输出信息日志
- `log.warning(message)`: 输出警告日志

**使用示例：**
```python
def before_trading_start(context, data):
    log.info("开始执行交易前准备")

    stocks = get_Ashares()
    log.info(f"获取到 {len(stocks)} 只股票")

    if len(stocks) == 0:
        log.warning("没有获取到股票数据")
```

## 📋 完整策略示例

```python
def initialize(context):
    """策略初始化"""
    log.info("策略初始化开始")

    # 设置股票池
    set_universe(['STOCK_A', 'STOCK_B', 'STOCK_C'])

    # 设置手续费
    set_commission(0.0003, 5, 'stock')

    log.info("策略初始化完成")

def before_trading_start(context, data):
    """交易前准备"""
    log.info("开始执行交易前分析")

    # 获取股票池
    stocks = ['STOCK_A', 'STOCK_B']

    # 获取基本面数据
    fundamentals = get_fundamentals(stocks, 'valuation',
                                   fields=['pe_ratio', 'pb_ratio'])
    log.info(f"基本面数据: {fundamentals}")

    # 获取技术指标
    ma_data = get_technical_indicators(stocks, 'MA', period=20)
    log.info(f"MA20数据: {ma_data.tail(1)}")

    # 获取实时数据
    current_data = get_current_data(stocks)
    for stock in stocks:
        price = current_data[stock]['close']
        change_pct = current_data[stock]['pct_change']
        log.info(f"{stock}: 价格={price:.2f}, 涨跌幅={change_pct:.2f}%")

def handle_data(context, data):
    """主要交易逻辑"""
    log.info("执行交易逻辑")

    # 获取当前持仓
    positions = context.portfolio.positions
    log.info(f"当前持仓数量: {len(positions)}")

    # 简单的买入逻辑示例
    if len(positions) < 2:
        # 买入股票
        order_value('STOCK_A', 50000)
        log.info("买入STOCK_A，金额50000元")
```

## 🎯 最佳实践

### 1. 数据获取优化
```python
# 推荐：批量获取数据
stocks = ['STOCK_A', 'STOCK_B', 'STOCK_C']
price_data = get_price(stocks, fields=['close', 'volume'])

# 避免：逐个获取数据
# for stock in stocks:
#     price = get_price(stock, fields=['close'])
```

### 2. 错误处理
```python
def safe_get_data(stocks):
    try:
        data = get_fundamentals(stocks, 'valuation')
        return data
    except Exception as e:
        log.warning(f"获取数据失败: {e}")
        return None
```

### 3. 日志使用
```python
# 推荐：使用中文日志
log.info("开始执行策略逻辑")
log.info(f"当前持仓: {len(context.portfolio.positions)} 只股票")

# 避免：使用print
# print("Strategy started")
```

## 📚 相关文档

- [策略开发指南](strategies/README.md)
- [回测引擎文档](ptradeSim/README.md)
- [测试文档](tests/README.md)

---

**注意：** 本文档基于ptradeSim当前版本编写，API可能会随版本更新而变化。建议查看最新的代码实现获取准确信息。

