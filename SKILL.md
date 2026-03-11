---
name: hongkong-stock-analysis
description: 港股（恒生）投资分析工具，提供股票筛选、个股深度分析、行业对比和估值计算功能。基于价值投资理论，使用多数据源获取公开财务数据。
version: 1.0.0
author: 港股小助手
metadata:
  clawdbot:
    emoji: "📈"
    requires:
      bins:
        - python
        - curl
---

# Hong Kong Stock Analysis Skill

基于价值投资理论的港股（恒生）分析工具包。

## 🌟 功能特性

### 核心功能
- **实时行情**：腾讯财经 API + AkShare + Yahoo Finance 自动切换
- **基本面分析**：PE、PB、ROE、股息率等指标
- **技术分析**：MA、RSI、MACD 等技术指标
- **52周分析**：价格区间、距高低位置
- **投资建议**：风险评估、操作建议

### 数据源（自动切换）
1. 腾讯财经 API (推荐)
2. AkShare
3. Yahoo Finance

## 📊 使用示例

### 港股分析
```
用户: 分析港股 03466
AI: 使用 get_hk_stock() 获取数据，生成分析报告
```

## 🔧 核心函数

```python
import requests
import yfinance as yf
import akshare as ak

def get_hk_stock(code):
    '''获取港股数据 - 自动多数据源'''
    
    # 1. 腾讯财经 API (港股/ETF/REIT 推荐)
    code_tx = 'hk' + str(code).zfill(5)
    try:
        url = f'https://qt.gtimg.cn/q={code_tx}'
        r = requests.get(url, timeout=5)
        
        # 处理返回格式: "v_hk03466="100~恒生高息股~..."
        text = r.text
        if 'v_pv_none_match' in text:
            return None, 'No data'
        
        # 去掉前缀 v_hkXXXX=" 后再分割
        if '=' in text:
            text = text.split('=')[1].strip('"')
            parts = text.split('~')
        else:
            parts = text.split('~')
        
        # 解析数据，处理可能的空值
        price = float(parts[3]) if parts[3] and parts[3] != '0' else 0
        yesterday = float(parts[4]) if parts[4] and parts[4] != '0' else price
        open_price = float(parts[5]) if parts[5] and parts[5] != '0' else price
        high = float(parts[9]) if parts[9] and parts[9] != '0' else price
        # 最低价可能返回 0，用当前价或最高价代替
        low = float(parts[10]) if parts[10] and parts[10] != '0' else min(price, yesterday) if price else 0
        
        return {
            'name': parts[1],
            'price': price,
            'yesterday': yesterday,
            'open': open_price,
            'high': high,
            'low': low,
            'vol': float(parts[6]) if parts[6] else 0,
            'high52': float(parts[33]) if parts[33] else 0,
            'low52': float(parts[34]) if parts[34] else 0,
            'source': 'Tencent'
        }, 'Tencent'
    except Exception as e:
        pass
    
    # 2. AkShare
    try:
        code_6 = '0' + str(code).zfill(5)
        df = ak.stock_hk_hist(symbol=code_6)
        if df is not None and not df.empty:
            return parse_akshare(df), 'AkShare'
    except:
        pass
    
    # 3. Yahoo Finance
    try:
        ticker = yf.Ticker(str(code).zfill(4) + '.HK')
        hist = ticker.history(period='1mo')
        if not hist.empty:
            return parse_yfinance(hist), 'Yahoo Finance'
    except:
        pass
    
    return None, 'Failed'

def analyze_stock(code):
    '''综合分析港股'''
    data, source = get_hk_stock(code)
    if data is None:
        return "无法获取数据"
    
    # 计算指标
    change = data['price'] - data['yesterday']
    change_pct = change / data['yesterday'] * 100
    range_pos = (data['price'] - data['low52']) / (data['high52'] - data['low52']) * 100
    
    # 生成报告
    report = f"""
# 港股分析报告: {code}.HK {data['name']}

## 📊 行情数据
| 项目 | 数值 |
|------|------|
| 当前价 | {data['price']:.3f} HKD |
| 昨收价 | {data['yesterday']:.3f} HKD |
| 涨跌幅 | {change_pct:+.2f}% |
| 52周高 | {data['high52']:.3f} HKD |
| 52周低 | {data['low52']:.3f} HKD |

## 📍 位置分析
- 距52周高点: {(data['price']-data['high52'])/data['high52']*100:.1f}%
- 距52周低点: {(data['price']-data['low52'])/data['low52']*100:.1f}%
- 当前处于52周区间: {range_pos:.0f}%

## 💡 投资建议
"""
    
    if range_pos < 20:
        report += "✅ 价格接近52周低位，可能存在低估机会\n"
    elif range_pos > 80:
        report += "⚠️ 价格接近52周高位，注意回调风险\n"
    
    report += f"数据来源: {source}\n"
    
    return report
```

## 常用港股代码

| 代码 | 名称 | 类型 |
|------|------|------|
| 0700 | 腾讯控股 | 科技 |
| 9988 | 阿里巴巴-SW | 电商 |
| 03466 | 恒生高息股 | ETF |
| 09988 | 阿里巴巴-SW | 电商 |
| 00700 | 腾讯控股 | 科技 |

## ⚠️ 风险提示

- 港股无涨跌幅限制
- 汇率风险 (港币挂钩美元)
- 老千股风险
- 流动性风险

---
*本工具仅供参考，不构成投资建议*
