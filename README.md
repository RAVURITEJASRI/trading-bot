 HEAD
# Binance Futures Testnet Trading Bot

A simple Python-based CLI trading bot that places **MARKET** and **LIMIT** orders on the Binance Futures **Testnet (USDT-M)**.

---

## Features

* Place **MARKET** and **LIMIT** orders
* Supports both **BUY** and **SELL**
* Command-line interface (CLI)
* Input validation
* Structured code (modular design)
* Logging of requests, responses, and errors
* Exception handling for API & network issues

---

##  Tech Stack

* Python 3.x
* python-binance
* argparse
* logging

---

## Project Structure

```
trading_bot/
│
├── bot/
│   ├── client.py
│   ├── orders.py
│   ├── validators.py
│   ├── logging_config.py
│
├── cli.py
├── .env
├── requirements.txt
├── README.md
├── bot.log
```

---

##  Setup Instructions

### 1. Clone the Repository

```
git clone https://github.com/RAVURITEJASRI/trading-bot.git
cd trading-bot
```

### 2. Create Virtual Environment (optional)

```
python -m venv venv
venv\Scripts\activate   # Windows
```

### 3. Install Dependencies

```
pip install -r requirements.txt
```

### 4. Configure API Keys

Create a `.env` file:

```
API_KEY=your_testnet_api_key
API_SECRET=your_testnet_secret
```

Make sure:

* You are using **Binance Futures Testnet keys**
* Futures trading permission is enabled

---

##  How to Run

### MARKET Order

```
python cli.py --symbol BTCUSDT --side BUY --type MARKET --quantity 0.001
```

### LIMIT Order

```
python cli.py --symbol BTCUSDT --side SELL --type LIMIT --quantity 0.001 --price 60000
```

---

##  Sample Output

### Request

```
 Order Request:
{'symbol': 'BTCUSDT', 'side': 'BUY', 'type': 'MARKET', 'quantity': 0.001}
```

### Success Response

```
 SUCCESS
{
  'orderId': 12345678,
  'status': 'FILLED',
  'executedQty': '0.001',
  'avgPrice': '65000.00'
}
```

### Failure Example

```
FAILED
Invalid API-key, IP, or permissions for action
```

---

##  Logging

* Logs are stored in `bot.log`
* Includes:

  * Order requests
  * API responses
  * Errors

---

##  Assumptions

* Only **USDT-M Futures** is supported
* Only **MARKET** and **LIMIT** orders implemented
* Internet connection is required
* Binance Testnet environment is used

---

##  Test Cases

✔ MARKET order executed successfully
✔ LIMIT order placed successfully

Log file includes both test cases.

---

##  Requirements

```
python-binance
python-dotenv
```

---

##  Future Improvements (Optional)

* Stop-Limit orders
* Better CLI UX (interactive prompts)
* Web UI dashboard
* Order history tracking

---

##  License

This project is for evaluation purposes only.

---
=======
# trading-bot
This project is for evaluation purposes only
 4a940b43fc4aee6c561ce4d7f71e497d66904f32
