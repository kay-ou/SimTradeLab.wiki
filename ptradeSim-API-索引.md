# ptradeSim API 索引

## 📚 文档导航

| 文档 | 描述 | 适用场景 |
|------|------|----------|
| [API_README.md](API_README.md) | API文档集合总览 | 了解文档结构和使用指南 |
| [API_DOCUMENTATION.md](API_DOCUMENTATION.md) | 完整API参考文档 | 查找具体API函数的详细说明 |
| [API_QUICK_REFERENCE.md](API_QUICK_REFERENCE.md) | API快速参考手册 | 快速查找常用API和代码模板 |
| [API_EXAMPLES.md](API_EXAMPLES.md) | API使用示例集合 | 学习如何使用API构建策略 |
| [test_api_documentation.py](test_api_documentation.py) | API测试验证脚本 | 验证API功能和文档准确性 |

## 🔍 按功能分类的API索引

### 📊 市场数据接口

#### 价格数据
- `get_price()` - 获取股票价格数据，支持15+字段
- `get_history()` - 获取历史数据，支持多时间频率
- `get_current_data()` - 获取实时市场数据
- `get_market_snapshot()` - 获取市场快照

#### 技术指标
- `get_technical_indicators()` - 计算技术指标
  - MA (移动平均线)
  - EMA (指数移动平均线)
  - MACD (指数平滑移动平均线)
  - RSI (相对强弱指标)
  - BOLL (布林带)
  - KDJ (随机指标)

### 💰 财务数据接口

#### 基本面数据
- `get_fundamentals()` - 获取基本面财务数据
  - valuation (估值指标)
  - income (盈利能力)
  - balance_sheet (资产负债)
  - cash_flow (现金流)
  - indicator (运营效率)

#### 财务报表
- `get_income_statement()` - 损益表数据
- `get_balance_sheet()` - 资产负债表数据
- `get_cash_flow()` - 现金流量表数据
- `get_financial_ratios()` - 财务比率数据

### 🏢 股票信息接口
- `get_Ashares()` - 获取A股股票列表
- `get_stock_info()` - 获取股票基本信息
- `get_stock_name()` - 获取股票名称
- `get_stock_status()` - 获取股票状态

### 💼 交易接口
- `order()` - 下单交易
- `order_target()` - 目标仓位下单
- `order_value()` - 按金额下单
- `cancel_order()` - 取消订单

### 📊 账户信息接口
- `get_initial_cash()` - 获取初始资金
- `get_num_of_positions()` - 获取持仓数量

### ⚙️ 系统配置接口
- `set_commission()` - 设置手续费
- `set_limit_mode()` - 设置限价模式
- `set_universe()` - 设置股票池

### 🔧 工具函数
- `is_trade()` - 判断是否为交易模式
- `get_research_path()` - 获取研究路径
- `clear_file()` - 清理文件
- `run_interval()` - 定时运行函数

### 📝 日志接口
- `log.info()` - 输出信息日志
- `log.warning()` - 输出警告日志

## 🎯 按使用场景的API推荐

### 📈 技术分析策略
```python
# 推荐API组合
get_price()                    # 获取价格数据
get_history()                  # 获取历史数据
get_technical_indicators()     # 计算技术指标
order()                        # 执行交易
```

### 📊 基本面选股策略
```python
# 推荐API组合
get_Ashares()                  # 获取股票池
get_fundamentals()             # 获取基本面数据
get_financial_ratios()         # 获取财务比率
order_value()                  # 按金额下单
```

### 🔍 数据分析研究
```python
# 推荐API组合
get_history()                  # 获取历史数据
get_current_data()             # 获取实时数据
get_income_statement()         # 获取财务报表
get_market_snapshot()          # 获取市场快照
```

### 💼 风险管理
```python
# 推荐API组合
get_num_of_positions()         # 获取持仓数量
get_initial_cash()             # 获取资金信息
order_target()                 # 调整仓位
cancel_order()                 # 取消订单
```

## 📋 常用字段速查

### 价格数据字段
| 字段 | 说明 | 类型 |
|------|------|------|
| open | 开盘价 | float |
| high | 最高价 | float |
| low | 最低价 | float |
| close | 收盘价 | float |
| volume | 成交量 | int |
| pre_close | 前收盘价 | float |
| change | 涨跌额 | float |
| pct_change | 涨跌幅(%) | float |
| amplitude | 振幅(%) | float |
| turnover_rate | 换手率(%) | float |
| amount | 成交额(万元) | float |
| vwap | 均价 | float |
| high_limit | 涨停价 | float |
| low_limit | 跌停价 | float |

### 财务数据字段
| 类别 | 主要字段 |
|------|----------|
| 估值 | pe_ratio, pb_ratio, ps_ratio, market_cap |
| 盈利 | revenue, net_income, roe, roa, gross_margin |
| 资产 | total_assets, total_equity, current_ratio |
| 现金流 | operating_cash_flow, free_cash_flow |
| 比率 | debt_to_equity, current_ratio, quick_ratio |

### 技术指标
| 指标 | 输出字段 | 默认参数 |
|------|----------|----------|
| MA | MA{period} | period=20 |
| EMA | EMA{period} | period=20 |
| MACD | MACD_DIF, MACD_DEA, MACD_HIST | fast=12, slow=26, signal=9 |
| RSI | RSI{period} | period=14 |
| BOLL | BOLL_UPPER, BOLL_MIDDLE, BOLL_LOWER | period=20, std=2 |
| KDJ | KDJ_K, KDJ_D, KDJ_J | k_period=9, d_period=3 |

## 🚀 快速开始指南

### 1. 查看API概览
```bash
# 查看API文档总览
cat API_README.md
```

### 2. 学习基础用法
```bash
# 查看快速参考
cat API_QUICK_REFERENCE.md
```

### 3. 深入了解API
```bash
# 查看完整文档
cat API_DOCUMENTATION.md
```

### 4. 学习实际应用
```bash
# 查看使用示例
cat API_EXAMPLES.md
```

### 5. 验证功能
```bash
# 运行测试
poetry run python test_api_documentation.py
```

## 📞 获取帮助

### 文档问题
- 查看 [API_README.md](API_README.md) 了解文档结构
- 运行 [test_api_documentation.py](test_api_documentation.py) 验证功能

### 使用问题
- 查看 [API_QUICK_REFERENCE.md](API_QUICK_REFERENCE.md) 快速参考
- 参考 [API_EXAMPLES.md](API_EXAMPLES.md) 中的示例

### 详细说明
- 查看 [API_DOCUMENTATION.md](API_DOCUMENTATION.md) 完整文档
- 查看项目 [README.md](README.md) 了解整体架构

---

**提示**: 建议按照 快速参考 → 使用示例 → 完整文档 的顺序学习API使用。
