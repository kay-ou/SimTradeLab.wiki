# ptradeSim API 使用示例

## 📊 市场数据获取示例

### 基础价格数据获取
```python
def get_basic_price_data():
    """获取基础价格数据示例"""
    stocks = ['STOCK_A', 'STOCK_B', 'STOCK_C']
    
    # 获取基础OHLCV数据
    basic_data = get_price(stocks, fields=['open', 'high', 'low', 'close', 'volume'])
    log.info(f"基础价格数据:\n{basic_data}")
    
    # 获取扩展市场数据
    extended_data = get_price(stocks, fields=['close', 'change', 'pct_change', 'amplitude'])
    log.info(f"扩展市场数据:\n{extended_data}")
    
    return basic_data, extended_data
```

### 历史数据获取
```python
def get_historical_data():
    """获取历史数据示例"""
    stocks = ['STOCK_A', 'STOCK_B']
    
    # 获取最近20天的收盘价
    hist_close = get_history(20, field='close', security_list=stocks)
    log.info(f"历史收盘价:\n{hist_close.tail()}")
    
    # 获取多字段历史数据
    hist_multi = get_history(10, field=['close', 'volume', 'change'], 
                            security_list=stocks, is_dict=True)
    
    for stock in stocks:
        close_prices = hist_multi[stock]['close']
        log.info(f"{stock} 最近收盘价: {close_prices[-5:]}")
    
    return hist_close, hist_multi
```

### 实时数据获取
```python
def get_realtime_data():
    """获取实时数据示例"""
    stocks = ['STOCK_A', 'STOCK_B']
    
    # 获取实时报价
    current_data = get_current_data(stocks)
    
    for stock in stocks:
        data = current_data[stock]
        log.info(f"{stock} 实时数据:")
        log.info(f"  当前价: {data['close']:.2f}")
        log.info(f"  涨跌幅: {data['pct_change']:.2f}%")
        log.info(f"  买一价: {data['bid1']:.2f}")
        log.info(f"  卖一价: {data['ask1']:.2f}")
        log.info(f"  成交量: {data['volume']:,}")
    
    # 获取市场快照
    snapshot = get_market_snapshot(stocks, 
                                  fields=['close', 'change', 'pct_change', 'volume'])
    log.info(f"市场快照:\n{snapshot}")
    
    return current_data, snapshot
```

### 技术指标计算
```python
def calculate_technical_indicators():
    """技术指标计算示例"""
    stocks = ['STOCK_A']
    
    # 计算移动平均线
    ma5 = get_technical_indicators(stocks, 'MA', period=5)
    ma20 = get_technical_indicators(stocks, 'MA', period=20)
    log.info(f"MA5 最新值: {ma5.iloc[-1, 0]:.2f}")
    log.info(f"MA20 最新值: {ma20.iloc[-1, 0]:.2f}")
    
    # 计算MACD指标
    macd = get_technical_indicators(stocks, 'MACD')
    log.info(f"MACD指标:\n{macd.tail(3)}")
    
    # 计算RSI指标
    rsi = get_technical_indicators(stocks, 'RSI', period=14)
    rsi_value = rsi.iloc[-1, 0]
    log.info(f"RSI值: {rsi_value:.2f}")
    
    if rsi_value > 70:
        log.info("RSI超买信号")
    elif rsi_value < 30:
        log.info("RSI超卖信号")
    
    # 计算布林带
    boll = get_technical_indicators(stocks, 'BOLL', period=20)
    log.info(f"布林带:\n{boll.tail(1)}")
    
    return ma5, ma20, macd, rsi, boll
```

## 💰 财务数据获取示例

### 基本面数据分析
```python
def analyze_fundamentals():
    """基本面数据分析示例"""
    stocks = ['STOCK_A', 'STOCK_B', 'STOCK_C']
    
    # 获取估值指标
    valuation = get_fundamentals(stocks, 'valuation', 
                               fields=['pe_ratio', 'pb_ratio', 'market_cap'])
    log.info(f"估值指标:\n{valuation}")
    
    # 筛选低估值股票
    low_pe_stocks = valuation[valuation['pe_ratio'] < 20].index.tolist()
    log.info(f"低PE股票: {low_pe_stocks}")
    
    # 获取盈利能力指标
    profitability = get_fundamentals(stocks, 'income', 
                                   fields=['revenue', 'net_income', 'roe', 'roa'])
    log.info(f"盈利能力:\n{profitability}")
    
    # 筛选高ROE股票
    high_roe_stocks = profitability[profitability['roe'] > 15].index.tolist()
    log.info(f"高ROE股票: {high_roe_stocks}")
    
    return valuation, profitability, low_pe_stocks, high_roe_stocks
```

### 财务报表分析
```python
def analyze_financial_statements():
    """财务报表分析示例"""
    stocks = ['STOCK_A']
    
    # 损益表分析
    income_stmt = get_income_statement(stocks, 
                                      fields=['revenue', 'net_income', 'gross_profit'])
    log.info(f"损益表数据:\n{income_stmt}")
    
    # 计算毛利率
    revenue = income_stmt.iloc[0]['revenue']
    gross_profit = income_stmt.iloc[0]['gross_profit']
    gross_margin = (gross_profit / revenue) * 100
    log.info(f"毛利率: {gross_margin:.2f}%")
    
    # 资产负债表分析
    balance_sheet = get_balance_sheet(stocks, 
                                    fields=['total_assets', 'total_liabilities', 'total_equity'])
    log.info(f"资产负债表:\n{balance_sheet}")
    
    # 计算资产负债率
    total_assets = balance_sheet.iloc[0]['total_assets']
    total_liabilities = balance_sheet.iloc[0]['total_liabilities']
    debt_ratio = (total_liabilities / total_assets) * 100
    log.info(f"资产负债率: {debt_ratio:.2f}%")
    
    # 现金流分析
    cash_flow = get_cash_flow(stocks, 
                             fields=['operating_cash_flow', 'free_cash_flow'])
    log.info(f"现金流数据:\n{cash_flow}")
    
    return income_stmt, balance_sheet, cash_flow
```

### 财务比率分析
```python
def analyze_financial_ratios():
    """财务比率分析示例"""
    stocks = ['STOCK_A', 'STOCK_B']
    
    # 获取关键财务比率
    ratios = get_financial_ratios(stocks, 
                                 fields=['current_ratio', 'quick_ratio', 'roe', 
                                        'roa', 'debt_to_equity', 'pe_ratio'])
    log.info(f"财务比率:\n{ratios}")
    
    # 流动性分析
    for stock in stocks:
        current_ratio = ratios.loc[stock, 'current_ratio']
        quick_ratio = ratios.loc[stock, 'quick_ratio']
        
        log.info(f"{stock} 流动性分析:")
        log.info(f"  流动比率: {current_ratio:.2f}")
        log.info(f"  速动比率: {quick_ratio:.2f}")
        
        if current_ratio > 2:
            log.info(f"  {stock} 流动性良好")
        elif current_ratio < 1:
            log.info(f"  {stock} 流动性风险")
    
    # 盈利能力分析
    for stock in stocks:
        roe = ratios.loc[stock, 'roe']
        roa = ratios.loc[stock, 'roa']
        
        log.info(f"{stock} 盈利能力:")
        log.info(f"  ROE: {roe:.2f}%")
        log.info(f"  ROA: {roa:.2f}%")
    
    return ratios
```

## 💼 交易策略示例

### 简单均线策略
```python
def moving_average_strategy(context, data):
    """简单均线策略示例"""
    stocks = ['STOCK_A', 'STOCK_B']
    
    # 计算短期和长期均线
    ma5 = get_technical_indicators(stocks, 'MA', period=5)
    ma20 = get_technical_indicators(stocks, 'MA', period=20)
    
    # 获取当前价格
    current_prices = get_price(stocks, fields=['close'])
    
    for stock in stocks:
        current_price = current_prices.loc[current_prices.index[-1], stock]
        ma5_value = ma5.iloc[-1, 0] if stock in ma5.columns else None
        ma20_value = ma20.iloc[-1, 0] if stock in ma20.columns else None
        
        if ma5_value and ma20_value:
            # 金叉买入信号
            if ma5_value > ma20_value and current_price > ma5_value:
                if stock not in context.portfolio.positions:
                    order_value(stock, 50000)  # 买入5万元
                    log.info(f"金叉买入信号: {stock}")
            
            # 死叉卖出信号
            elif ma5_value < ma20_value:
                if stock in context.portfolio.positions:
                    order_target(stock, 0)  # 全部卖出
                    log.info(f"死叉卖出信号: {stock}")
```

### 基本面选股策略
```python
def fundamental_stock_selection(context, data):
    """基本面选股策略示例"""
    # 获取股票池
    all_stocks = get_Ashares()[:20]  # 取前20只股票作为示例
    
    # 获取基本面数据
    fundamentals = get_fundamentals(all_stocks, 'valuation', 
                                   fields=['pe_ratio', 'pb_ratio'])
    profitability = get_fundamentals(all_stocks, 'income', 
                                    fields=['roe', 'roa'])
    
    # 合并数据
    combined_data = fundamentals.join(profitability)
    
    # 筛选条件
    selected_stocks = combined_data[
        (combined_data['pe_ratio'] < 25) &      # PE < 25
        (combined_data['pb_ratio'] < 3) &       # PB < 3
        (combined_data['roe'] > 10) &           # ROE > 10%
        (combined_data['roa'] > 5)              # ROA > 5%
    ].index.tolist()
    
    log.info(f"基本面筛选出的股票: {selected_stocks}")
    
    # 等权重买入
    if selected_stocks:
        target_weight = 1.0 / len(selected_stocks)
        total_value = context.portfolio.total_value
        
        for stock in selected_stocks:
            target_value = total_value * target_weight
            current_value = context.portfolio.positions.get(stock, 0)
            
            if hasattr(current_value, 'value'):
                current_value = current_value.value
            else:
                current_value = 0
                
            order_value(stock, target_value - current_value)
            log.info(f"调整 {stock} 仓位到 {target_weight:.2%}")
```

### 技术指标组合策略
```python
def technical_combo_strategy(context, data):
    """技术指标组合策略示例"""
    stocks = ['STOCK_A', 'STOCK_B']
    
    for stock in stocks:
        # 获取技术指标
        rsi = get_technical_indicators([stock], 'RSI', period=14)
        macd = get_technical_indicators([stock], 'MACD')
        boll = get_technical_indicators([stock], 'BOLL', period=20)
        
        # 获取当前价格
        current_price = get_price([stock], fields=['close']).iloc[-1, 0]
        
        if not rsi.empty and not macd.empty and not boll.empty:
            rsi_value = rsi.iloc[-1, 0]
            macd_dif = macd.iloc[-1, 0]  # MACD_DIF
            macd_dea = macd.iloc[-1, 1]  # MACD_DEA
            boll_upper = boll.iloc[-1, 0]  # BOLL_UPPER
            boll_lower = boll.iloc[-1, 2]  # BOLL_LOWER
            
            # 买入信号：RSI超卖 + MACD金叉 + 价格接近布林带下轨
            buy_signal = (rsi_value < 30 and 
                         macd_dif > macd_dea and 
                         current_price < boll_lower * 1.02)
            
            # 卖出信号：RSI超买 + 价格接近布林带上轨
            sell_signal = (rsi_value > 70 and 
                          current_price > boll_upper * 0.98)
            
            if buy_signal and stock not in context.portfolio.positions:
                order_value(stock, 30000)
                log.info(f"技术指标买入信号: {stock}")
                log.info(f"  RSI: {rsi_value:.2f}, MACD: {macd_dif:.4f}")
            
            elif sell_signal and stock in context.portfolio.positions:
                order_target(stock, 0)
                log.info(f"技术指标卖出信号: {stock}")
                log.info(f"  RSI: {rsi_value:.2f}, 价格: {current_price:.2f}")
```

## 🔍 数据分析示例

### 股票相关性分析
```python
def correlation_analysis():
    """股票相关性分析示例"""
    stocks = ['STOCK_A', 'STOCK_B', 'STOCK_C']
    
    # 获取历史收盘价
    hist_data = get_history(60, field='close', security_list=stocks)
    
    # 计算收益率
    returns = hist_data.pct_change().dropna()
    
    # 计算相关性矩阵
    correlation_matrix = returns.corr()
    log.info(f"股票相关性矩阵:\n{correlation_matrix}")
    
    # 找出高相关性股票对
    for i in range(len(stocks)):
        for j in range(i+1, len(stocks)):
            corr = correlation_matrix.iloc[i, j]
            if abs(corr) > 0.7:
                log.info(f"{stocks[i]} 与 {stocks[j]} 高度相关: {corr:.3f}")
    
    return correlation_matrix
```

### 波动率分析
```python
def volatility_analysis():
    """波动率分析示例"""
    stocks = ['STOCK_A', 'STOCK_B']
    
    # 获取历史数据
    hist_data = get_history(30, field='close', security_list=stocks)
    
    # 计算日收益率
    returns = hist_data.pct_change().dropna()
    
    # 计算波动率
    volatility = returns.std() * (252 ** 0.5)  # 年化波动率
    
    for stock in stocks:
        vol = volatility[stock]
        log.info(f"{stock} 年化波动率: {vol:.2%}")
        
        if vol > 0.3:
            log.info(f"  {stock} 高波动率股票")
        elif vol < 0.15:
            log.info(f"  {stock} 低波动率股票")
    
    return volatility
```

## 📊 风险管理示例

### 仓位管理
```python
def position_management(context):
    """仓位管理示例"""
    total_value = context.portfolio.total_value
    max_position_ratio = 0.2  # 单股最大仓位20%
    
    for stock, position in context.portfolio.positions.items():
        current_ratio = position.value / total_value
        
        log.info(f"{stock} 当前仓位: {current_ratio:.2%}")
        
        # 仓位过大时减仓
        if current_ratio > max_position_ratio:
            target_value = total_value * max_position_ratio
            reduce_amount = position.value - target_value
            order_value(stock, -reduce_amount)
            log.info(f"减仓 {stock}: {reduce_amount:.2f}元")
```

### 止损止盈
```python
def stop_loss_take_profit(context):
    """止损止盈示例"""
    stop_loss_ratio = -0.1   # 止损10%
    take_profit_ratio = 0.2  # 止盈20%
    
    for stock, position in context.portfolio.positions.items():
        pnl_ratio = position.pnl_ratio
        
        log.info(f"{stock} 盈亏比例: {pnl_ratio:.2%}")
        
        # 止损
        if pnl_ratio <= stop_loss_ratio:
            order_target(stock, 0)
            log.info(f"止损卖出 {stock}: 亏损 {pnl_ratio:.2%}")
        
        # 止盈
        elif pnl_ratio >= take_profit_ratio:
            order_target(stock, 0)
            log.info(f"止盈卖出 {stock}: 盈利 {pnl_ratio:.2%}")
```

## 🎯 完整策略示例

### 多因子选股策略
```python
def initialize(context):
    """多因子选股策略初始化"""
    log.info("多因子选股策略初始化")
    set_commission(0.0003, 5, 'stock')
    context.rebalance_period = 20  # 20天调仓一次
    context.day_count = 0

def before_trading_start(context, data):
    """交易前准备"""
    context.day_count += 1
    
    # 每20天进行一次选股
    if context.day_count % context.rebalance_period == 0:
        log.info("开始多因子选股")
        
        # 获取股票池
        stock_pool = get_Ashares()[:50]  # 前50只股票
        
        # 因子1：估值因子
        valuation = get_fundamentals(stock_pool, 'valuation', 
                                   fields=['pe_ratio', 'pb_ratio'])
        
        # 因子2：盈利因子
        profitability = get_fundamentals(stock_pool, 'income', 
                                       fields=['roe', 'roa'])
        
        # 因子3：技术因子
        technical_scores = {}
        for stock in stock_pool:
            try:
                rsi = get_technical_indicators([stock], 'RSI', period=14)
                if not rsi.empty:
                    rsi_value = rsi.iloc[-1, 0]
                    # RSI评分：30-70为正常区间
                    if 30 <= rsi_value <= 70:
                        technical_scores[stock] = 1
                    else:
                        technical_scores[stock] = 0
                else:
                    technical_scores[stock] = 0
            except:
                technical_scores[stock] = 0
        
        # 综合评分
        selected_stocks = []
        for stock in stock_pool:
            try:
                pe = valuation.loc[stock, 'pe_ratio']
                pb = valuation.loc[stock, 'pb_ratio']
                roe = profitability.loc[stock, 'roe']
                tech_score = technical_scores[stock]
                
                # 评分标准
                score = 0
                if pe < 20: score += 1
                if pb < 3: score += 1
                if roe > 10: score += 1
                score += tech_score
                
                if score >= 3:  # 至少3分
                    selected_stocks.append(stock)
                    
            except:
                continue
        
        log.info(f"选出 {len(selected_stocks)} 只股票: {selected_stocks[:10]}")
        context.target_stocks = selected_stocks[:10]  # 最多持有10只

def handle_data(context, data):
    """交易执行"""
    if hasattr(context, 'target_stocks'):
        # 卖出不在目标股票中的持仓
        for stock in list(context.portfolio.positions.keys()):
            if stock not in context.target_stocks:
                order_target(stock, 0)
                log.info(f"卖出 {stock}")
        
        # 等权重买入目标股票
        if context.target_stocks:
            target_weight = 0.9 / len(context.target_stocks)  # 90%仓位
            total_value = context.portfolio.total_value
            
            for stock in context.target_stocks:
                target_value = total_value * target_weight
                current_value = 0
                if stock in context.portfolio.positions:
                    current_value = context.portfolio.positions[stock].value
                
                order_value(stock, target_value - current_value)
```

这些示例展示了ptradeSim API的各种使用方法，从基础的数据获取到复杂的策略实现，为用户提供了全面的参考。
