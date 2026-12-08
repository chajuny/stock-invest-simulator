# 📈 Stock Invest Simulator

A lightweight real-time stock market simulator for portfolio analysis and investment strategy testing.

## Features

- Real-time stock price tracking (AAPL, GOOGL, MSFT, ETH, BTC)
- Clean dark-mode dashboard UI
- REST API for programmatic access
- Docker support for easy deployment
- Configurable data providers via YAML config

## Quick Start

```bash
git clone https://github.com/YOUR_USERNAME/stock-invest-simulator.git
cd stock-invest-simulator
docker-compose up -d
```

Then open `http://localhost:5000` in your browser.

## Manual Setup

```bash
pip install -r requirements.txt
python app.py
```

## API Endpoints

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/` | GET | Dashboard UI |
| `/api/stocks` | GET | JSON stock data |
| `/api/health` | GET | Service health check |

## Configuration

Edit `config.yml` to customize data providers and update intervals.

## Tech Stack

- Python 3.12 / Flask
- PyYAML for configuration
- Docker + Docker Compose
- Responsive CSS Grid UI

## Screenshots

![Dashboard](https://via.placeholder.com/800x400?text=Stock+Dashboard)

## License

MIT License - See [LICENSE](LICENSE) for details.
