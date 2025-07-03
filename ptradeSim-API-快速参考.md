# ptradeSim API 快速参考

## 🚀 常用API速查表

### 📊 市场数据
```python
# 获取价格数据
get_price(stocks, fields=['close', 'volume'])
get_price('STOCK_A', fields=['open', 'high', 'low', 'close', 'change', 'pct_change'])

# 获取历史数据
get_history(20, field='close', security_list=['STOCK_A'])
get_history(240, frequency='1m', field=['close', 'volume'], is_dict=True)

# 获取实时数据
get_current_data(['STOCK_A', 'STOCK_B'])
get_market_snapshot(stocks, fields=['close', 'bid1', 'ask1'])

# 技术指标
get_technical_indicators(stocks, 'MA', period=20)
get_technical_indicators(stocks, ['MA', 'RSI', 'MACD'])
```

### 💰 财务数据
```python
# 基本面数据
get_fundamentals(stocks, 'valuation', fields=['pe_ratio', 'pb_ratio'])
get_fundamentals(stocks, 'income', fields=['revenue', 'net_income'])

# 财务报表
get_income_statement(stocks, fields=['revenue', 'net_income'])
get_balance_sheet(stocks, fields=['total_assets', 'total_equity'])
get_cash_flow(stocks, fields=['operating_cash_flow', 'free_cash_flow'])
get_financial_ratios(stocks, fields=['roe', 'current_ratio'])
```

### 🏢 股票信息
```python
# 股票列表和信息
get_Ashares()                                    # 获取所有A股
get_stock_info(stocks, field=['stock_name'])     # 股票信息
get_stock_name(stocks)                           # 股票名称
get_stock_status(stocks)                         # 股票状态
```

### 💼 交易操作
```python
# 下单交易
order('STOCK_A', 1000)          # 买入1000股
order('STOCK_A', -500)          # 卖出500股
order_target('STOCK_A', 2000)   # 调整到2000股
order_value('STOCK_A', 100000)  # 买入10万元
cancel_order(order_id)          # 取消订单
```

### 📊 账户信息
```python
# 账户查询
get_initial_cash(context, max_cash)    # 初始资金
get_num_of_positions(context)          # 持仓数量
```

### ⚙️ 系统配置
```python
# 系统设置
set_commission(0.0003, 5, 'stock')     # 设置手续费
set_universe(['STOCK_A', 'STOCK_B'])   # 设置股票池
set_limit_mode('strict')               # 设置限价模式
```

### 📝 日志输出
```python
# 日志记录
log.info("策略开始执行")
log.info(f"当前持仓: {len(positions)} 只股票")
log.warning("数据获取失败")
```

## 📋 字段速查表

### 价格数据字段
| 字段 | 说明 | 示例值 |
|------|------|--------|
| `open` | 开盘价 | 10.50 |
| `high` | 最高价 | 10.80 |
| `low` | 最低价 | 10.30 |
| `close` | 收盘价 | 10.65 |
| `volume` | 成交量 | 1000000 |
| `pre_close` | 前收盘价 | 10.44 |
| `change` | 涨跌额 | 0.21 |
| `pct_change` | 涨跌幅(%) | 2.01 |
| `amplitude` | 振幅(%) | 4.79 |
| `turnover_rate` | 换手率(%) | 3.25 |
| `amount` | 成交额(万元) | 10650 |
| `vwap` | 均价 | 10.58 |
| `high_limit` | 涨停价 | 11.48 |
| `low_limit` | 跌停价 | 9.40 |

### 财务数据字段
| 类别 | 字段 | 说明 |
|------|------|------|
| **估值** | `pe_ratio` | 市盈率 |
| | `pb_ratio` | 市净率 |
| | `market_cap` | 市值 |
| **盈利** | `revenue` | 营业收入 |
| | `net_income` | 净利润 |
| | `roe` | 净资产收益率 |
| | `roa` | 总资产收益率 |
| **资产** | `total_assets` | 总资产 |
| | `total_equity` | 股东权益 |
| | `current_ratio` | 流动比率 |
| **现金流** | `operating_cash_flow` | 经营现金流 |
| | `free_cash_flow` | 自由现金流 |

### 技术指标
| 指标 | 说明 | 参数 |
|------|------|------|
| `MA` | 移动平均线 | period=20 |
| `EMA` | 指数移动平均线 | period=20 |
| `MACD` | 指数平滑移动平均线 | fast=12, slow=26, signal=9 |
| `RSI` | 相对强弱指标 | period=14 |
| `BOLL` | 布林带 | period=20, std=2 |
| `KDJ` | 随机指标 | k_period=9, d_period=3 |

## 🎯 常用代码模板

### 策略框架模板
```python
def initialize(context):
    """策略初始化"""
    log.info("策略初始化")
    set_universe(['STOCK_A', 'STOCK_B'])
    set_commission(0.0003, 5, 'stock')

def before_trading_start(context, data):
    """交易前准备"""
    log.info("交易前分析")
    # 获取数据和分析逻辑

def handle_data(context, data):
    """主要交易逻辑"""
    log.info("执行交易")
    # 交易决策和执行
```

### 数据获取模板
```python
def get_market_data(stocks):
    """获取市场数据"""
    # 价格数据
    price_data = get_price(stocks, fields=['close', 'change', 'pct_change'])
    
    # 技术指标
    ma20 = get_technical_indicators(stocks, 'MA', period=20)
    rsi = get_technical_indicators(stocks, 'RSI', period=14)
    
    # 基本面数据
    fundamentals = get_fundamentals(stocks, 'valuation', 
                                   fields=['pe_ratio', 'pb_ratio'])
    
    return price_data, ma20, rsi, fundamentals
```

### 交易执行模板
```python
def execute_trades(context, buy_list, sell_list):
    """执行交易"""
    # 卖出操作
    for stock in sell_list:
        if stock in context.portfolio.positions:
            order_target(stock, 0)
            log.info(f"卖出 {stock}")
    
    # 买入操作
    cash_per_stock = context.portfolio.cash / len(buy_list)
    for stock in buy_list:
        order_value(stock, cash_per_stock)
        log.info(f"买入 {stock}，金额 {cash_per_stock}")
```

### 风险控制模板
```python
def risk_management(context):
    """风险控制"""
    total_value = context.portfolio.total_value
    
    for stock, position in context.portfolio.positions.items():
        # 单股持仓比例控制
        weight = position.value / total_value
        if weight > 0.2:  # 单股不超过20%
            target_value = total_value * 0.2
            order_value(stock, target_value - position.value)
            log.info(f"调整 {stock} 仓位，当前比例 {weight:.2%}")
        
        # 止损控制
        if position.pnl_ratio < -0.1:  # 止损10%
            order_target(stock, 0)
            log.info(f"止损卖出 {stock}，亏损 {position.pnl_ratio:.2%}")
```

## 🔍 调试技巧

### 数据检查
```python
def debug_data(data):
    """调试数据"""
    log.info(f"数据类型: {type(data)}")
    log.info(f"数据形状: {data.shape if hasattr(data, 'shape') else len(data)}")
    log.info(f"数据内容: {data.head() if hasattr(data, 'head') else data}")
```

### 持仓检查
```python
def debug_portfolio(context):
    """调试持仓"""
    log.info(f"总资产: {context.portfolio.total_value:.2f}")
    log.info(f"现金: {context.portfolio.cash:.2f}")
    log.info(f"持仓数量: {len(context.portfolio.positions)}")
    
    for stock, pos in context.portfolio.positions.items():
        log.info(f"{stock}: 数量={pos.amount}, 价值={pos.value:.2f}")
```

## ⚠️ 注意事项

1. **数据获取**：批量获取数据比逐个获取更高效
2. **错误处理**：使用try-catch处理数据获取异常
3. **日志记录**：使用log而不是print，支持中文输出
4. **内存管理**：避免在循环中重复获取大量历史数据
5. **交易限制**：注意A股100股为一手的交易规则

## 📚 更多资源

- [完整API文档](API_DOCUMENTATION.md)
- [策略示例](strategies/)
- [测试用例](tests/)
- [项目README](README.md)
