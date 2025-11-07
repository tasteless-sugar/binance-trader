# Binance Trader (RC 2)

This is an experimental bot for auto trading the binance.com exchange. [@yasinkuyu](https://twitter.com/yasinkuyu)

![Screenshot](https://github.com/yasinkuyu/binance-trader/blob/master/img/screenshot.png)

## Configuration

1. [Signup](https://www.binance.com/?ref=10701111) for Binance
1. Enable Two-factor Authentication
1. Go API Center, [Create New](https://www.binance.com/userCenter/createApi.html) Api Key

        [✓] Read Info [✓] Enable Trading [X] Enable Withdrawals

1. Rename **config.sample.py** to `config.py` / **orders.sample.db** to `orders.db`
1. Get an API and Secret Key, insert into `config.py`

        API key for account access
        api_key = ''
        Secret key for account access
        api_secret = ''

        [API Docs](https://www.binance.com/restapipub.html) 
        
1. Optional: run as an excutable application in Docker containers

## Requirements

    sudo pip install requests
    
    Python 2.7
        import os
        import sys
        import time
        import config
        import argparse
        import threading
        import sqlite3

## Usage

### Basic Usage

    python trader.py --symbol XVGBTC

### Detailed Examples

#### 1. Beginner Examples - Profit Mode (Default)

**Example 1: Simple profit trading with auto-calculated quantity**
```bash
python trader.py --symbol XVGBTC --profit 1.3
```
- Trades XVG/BTC pair
- Targets 1.3% profit
- Automatically calculates minimum quantity based on MIN_NOTIONAL

**Example 2: Trading with specified quantity**
```bash
python trader.py --symbol XVGBTC --quantity 300 --profit 1.3
```
- Buys/sells 300 XVG coins
- Targets 1.3% profit per trade
- Uses BNB for commission (default)

**Example 3: Trading with BTC amount instead of quantity**
```bash
python trader.py --symbol XVGBTC --amount 0.0022 --profit 3
```
- Uses 0.0022 BTC to buy XVG
- Targets 3% profit
- Quantity is auto-calculated based on current price

#### 2. Intermediate Examples - Different Trading Pairs

**Example 4: Trading Ethereum pairs**
```bash
python trader.py --symbol NEOBTC --amount 0.1 --profit 1.1
```
- Trades NEO/BTC with 0.1 BTC
- Targets 1.1% profit

**Example 5: Trading USDT pairs**
```bash
python trader.py --symbol ETHUSDT --quantity 0.3 --profit 1.5
```
- Trades 0.3 ETH against USDT
- Targets 1.5% profit

**Example 6: Trading with Binance Coin**
```bash
python trader.py --symbol TBNBTC --quantity 50 --profit 3
```
- Trades 50 TBN coins against BTC
- Targets 3% profit

#### 3. Advanced Examples - Range Mode

**Example 7: Buy low, sell high with fixed prices**
```bash
python trader.py --symbol XVGBTC --mode range --quantity 300 --buyprice 0.00000780 --sellprice 0.00000790
```
- Buys when price drops to or below 0.00000780
- Sells when price rises to or above 0.00000790
- Uses quantity of 300 XVG

**Example 8: Range trading with BTC amount**
```bash
python trader.py --symbol XVGBTC --mode range --amount 0.0022 --buyprice 0.00000780 --sellprice 0.00000790
```
- Uses 0.0022 BTC for trading
- Buys at or below 0.00000780
- Sells at or above 0.00000790

#### 4. Expert Examples - Advanced Parameters

**Example 9: Trading with stop-loss protection**
```bash
python trader.py --symbol XVGBTC --quantity 300 --profit 1.3 --stop_loss 6
```
- Targets 1.3% profit
- If price drops by 6%, automatically sells at market price to minimize loss

**Example 10: Custom buy/sell price adjustments**
```bash
python trader.py --symbol XVGBTC --quantity 300 --profit 2 --increasing 0.00000002 --decreasing 0.00000002
```
- Increases buy price by 0.00000002 (to get filled faster)
- Decreases sell price by 0.00000002 (to get filled faster)

**Example 11: Debug mode with verbose output**
```bash
python trader.py --symbol XVGBTC --amount 0.002 --profit 1.5 --debug
```
- Outputs detailed logs every cycle
- Helpful for monitoring and troubleshooting

**Example 12: Limited trading cycles**
```bash
python trader.py --symbol XVGBTC --quantity 300 --profit 1.3 --loop 10
```
- Runs exactly 10 trading cycles then stops
- Useful for testing or limited trading sessions

**Example 13: Custom wait time between checks**
```bash
python trader.py --symbol XVGBTC --quantity 300 --profit 1.3 --wait_time 1.5
```
- Waits 1.5 seconds between each price check
- Slower checking (default is 0.7 seconds)

**Example 14: Using TOKEN commission instead of BNB**
```bash
python trader.py --symbol XVGBTC --quantity 300 --profit 1.3 --commision TOKEN
```
- Uses trading token commission (0.1%) instead of BNB (0.05%)
- Adjust profit calculations accordingly

**Example 15: Complete advanced setup**
```bash
python trader.py --symbol NEOBTC --amount 0.05 --profit 2.5 --stop_loss 5 --wait_time 1 --increasing 0.00000005 --decreasing 0.00000005 --debug
```
- Trades NEO/BTC with 0.05 BTC
- Targets 2.5% profit
- Stop-loss at 5% drop
- Custom price adjustments
- 1 second wait time
- Debug output enabled

#### 5. Using balance.py for Account Information

**Check all balances**
```bash
python balance.py
# Select option 3
```

**Check specific asset balance**
```bash
python balance.py
# Select option 4
# Enter asset symbol (e.g., BTC, ETH, XVG)
```

**Scan for profitable trading opportunities**
```bash
python balance.py
# Select option 2
# Enter base asset (e.g., BTC, ETH, BNB, USDT)
```

**View open orders**
```bash
python balance.py
# Select option 1
# Enter symbol (e.g., XVGBTC)
```

#### 6. Real-World Scenarios

**Scenario 1: Conservative Day Trading**
```bash
python trader.py --symbol ETHBTC --amount 0.01 --profit 0.5 --stop_loss 2 --wait_time 1
```
- Small position size (0.01 BTC)
- Conservative profit target (0.5%)
- Tight stop-loss (2%)
- Good for volatile markets

**Scenario 2: Aggressive Scalping**
```bash
python trader.py --symbol XVGBTC --quantity 1000 --profit 0.3 --increasing 0.00000003 --decreasing 0.00000003 --wait_time 0.5
```
- Higher quantity for small-cap coins
- Very small profit target (0.3%) for quick trades
- Aggressive price adjustments to ensure fills
- Fast cycle time (0.5 seconds)

**Scenario 3: Range-Bound Market Trading**
```bash
python trader.py --symbol BNBUSDT --mode range --amount 50 --buyprice 285.50 --sellprice 287.00
```
- Identifies support (285.50) and resistance (287.00)
- Buys at support, sells at resistance
- Good for sideways markets

**Scenario 4: Testing Strategy (Safe Mode)**
```bash
python trader.py --symbol ADABTC --amount 0.001 --profit 1.5 --loop 5 --debug
```
- Very small amount for testing (0.001 BTC)
- Limited to 5 cycles
- Debug mode to analyze behavior
- Perfect for strategy validation

**Scenario 5: Overnight/Long-term Trading**
```bash
python trader.py --symbol BTCUSDT --quantity 0.01 --profit 3 --stop_loss 8 --wait_time 5
```
- Larger profit target (3%) for longer holds
- Wider stop-loss (8%) to avoid noise
- Slower cycle time to reduce API calls

**Scenario 6: High-Frequency on Volatile Pairs**
```bash
python trader.py --symbol DOGEBTC --quantity 5000 --profit 1.2 --stop_loss 4 --wait_time 0.7 --prints True --debug
```
- High quantity for low-value coins
- Moderate profit target (1.2%)
- Stop-loss protection (4%)
- Full output for monitoring

### Parameter Reference

    --quantity     Buy/Sell Quantity (default 0) (If zero, auto calc)
    --amount       Buy/Sell BTC Amount (default 0)
    --symbol       Market Symbol (default XVGBTC or XVGETH)
    --profit       Target Profit Percentage (default 1.3)
    --stop_loss    Decrease sell price at loss Percentage (default 0)
    --orderid      Target Order Id (default 0)
    --wait_time    Wait Time (seconds) (default 0.7)
    --increasing   Buy Price Increasing  +(default 0.00000001)
    --decreasing   Sell Price Decreasing -(default 0.00000001)
    --prints       Scanning Profit Screen Print (default True)
    --loop         Loop (default 0 unlimited)
    
    --mode         Working modes profit or range (default profit)
                   profit: Profit Hunter. Find defined profit, buy and sell. (Ex: 1.3% profit)
                   range: Between target two price, buy and sell. (Ex: <= 0.00000780 buy - >= 0.00000790 sell )
                   
    --buyprice     Buy price (Ex: 0.00000780)
    --sellprice    Buy price (Ex: 0.00000790)

    Symbol structure;
        XXXBTC  (Bitcoin)
        XXXETH  (Ethereum)
        XXXBNB  (Binance Coin)
        XXXUSDT (Tether)

    All binance symbols are supported.

    Every coin can be different in --profit and --quantity.
    If quantity is empty --quantity is automatically calculated to the minimum qty.

### Tips and Best Practices

1. **Start Small**: Always test with small amounts first (`--amount 0.001` or `--loop 5`)
2. **Use Stop-Loss**: Protect your capital with `--stop_loss` especially in volatile markets
3. **Monitor with Debug**: Use `--debug` flag when testing new strategies
4. **Commission Optimization**: Use BNB for fees to reduce commission from 0.1% to 0.05%
5. **Adjust for Liquidity**: For low-liquidity pairs, increase `--wait_time` to avoid rate limits
6. **Price Filters**: If you get PRICE_FILTER errors, adjust `--increasing` and `--decreasing` values
7. **Quantity Validation**: If you get MIN_NOTIONAL errors, increase `--amount` or `--quantity`
8. **Market Conditions**:
   - Use **profit mode** for trending markets
   - Use **range mode** for sideways/consolidating markets
9. **Risk Management**: Never trade more than you can afford to lose
10. **Balance Checks**: Regularly run `balance.py` to monitor your positions

## Run in a Docker container

    docker build -t trader .

    docker run trader
 
## DISCLAIMER

    I am not responsible for anything done with this bot. 
    You use it at your own risk. 
    There are no warranties or guarantees expressed or implied. 
    You assume all responsibility and liability.
     
## Contributing

    Fork this Repo
    Commit your changes (git commit -m 'Add some feature')
    Push to the changes (git push)
    Create a new Pull Request
    
    Thanks all for your contributions...
    
    Contributors
        @WeSpeakCrypto
        @afoke
        @omerfarukz
        @plgonzalezrx8
    
## Troubleshooting

    Filter failure: MIN_NOTIONAL
    https://support.binance.com/hc/en-us/articles/115000594711-Trading-Rule

    Filter failure: PRICE_FILTER
    https://github.com/binance-exchange/binance-official-api-docs/blob/master/rest-api.md
    
    Timestamp for this request was 1000ms ahead of the server's time.
    https://github.com/yasinkuyu/binance-trader/issues/63#issuecomment-355857901
    
## Roadmap

    - MACD indicator (buy/sell)
    - Stop-Loss implementation
    - Working modes
      - profit: Find defined profit, buy and sell. (Ex: 1.3% profit)
      - range:  Between target two price, buy and sell. (Ex: <= 0.00100 buy - >= 0.00150 sell )
    - Binance/Bittrex/HitBTC Arbitrage  
    
    ...
    
    - October 7, 2017 Beta
    - January 6, 2018 RC
    - January 15, 2018 RC 1
    - January 20, 2018 RC 2
     
## License

Code released under the [MIT License](https://opensource.org/licenses/MIT).

---
