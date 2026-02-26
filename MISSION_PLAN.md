# Autonomous Market Dynamics Engine

## Objective
An AI system that autonomously researches and implements self-evolving trading strategies by analyzing real-time market data and adapting to dynamic conditions.

## Strategy
Utilize advanced machine learning models for pattern recognition, hypothesis testing, and strategy implementation, incorporating reinforcement learning and neural networks.

## Execution Output
SUMMARY: Designed and implemented the core architecture for an Autonomous Market Dynamics Engine, creating a modular system with robust error handling, logging, and Firebase integration for state management. The system features real-time market data processing, strategy research, backtesting, execution, and adaptation capabilities.

OUTPUT:
### FILE: config.py
```python
"""
Configuration management for the Autonomous Market Dynamics Engine.
Centralizes all configuration to prevent import errors and enable easy modification.
"""
import os
from dataclasses import dataclass
from typing import Optional, Dict, Any
import logging
from enum import Enum

# Initialize logging
logging.basicConfig(
    level=logging.INFO,
    format='%(asctime)s - %(name)s - %(levelname)s - %(message)s'
)
logger = logging.getLogger(__name__)


class ExchangeType(Enum):
    """Supported cryptocurrency exchange types."""
    BINANCE = "binance"
    COINBASE = "coinbase"
    KRAKEN = "kraken"
    FTX = "ftx"  # Note: May not be operational


@dataclass
class DatabaseConfig:
    """Firebase database configuration."""
    project_id: str
    credential_path: str = "firebase_credentials.json"
    collection_names: Dict[str, str] = None
    
    def __post_init__(self):
        if self.collection_names is None:
            self.collection_names = {
                "market_data": "market_data",
                "strategies": "strategies",
                "backtest_results": "backtest_results",
                "live_trades": "live_trades",
                "system_state": "system_state"
            }


@dataclass
class ExchangeConfig:
    """Exchange API configuration."""
    exchange_name: ExchangeType
    api_key: Optional[str] = None
    api_secret: Optional[str] = None
    sandbox_mode: bool = True
    rate_limit: int = 1000  # Requests per minute


@dataclass
class StrategyConfig:
    """Strategy research and execution configuration."""
    min_backtest_period_days: int = 30
    max_drawdown_threshold: float = 0.2  # 20%
    min_sharpe_ratio: float = 1.0
    position_size_pct: float = 0.02  # 2% per trade
    max_open_positions: int = 5


@dataclass
class RiskConfig:
    """Risk management configuration."""
    max_daily_loss_pct: float = 0.05  # 5%
    max_position_size_pct: float = 0.1  # 10%
    stop_loss_pct: float = 0.02  # 2%
    take_profit_pct: float = 0.04  # 4%
    correlation_threshold: float = 0.7


class SystemConfig:
    """Main system configuration class."""
    
    def __init__(self):
        # Load from environment variables with fallbacks
        self.firebase_project_id = os.getenv("FIREBASE_PROJECT_ID", "autonomous-trading-dev")
        
        # Initialize configuration objects
        self.database = DatabaseConfig(project_id=self.firebase_project_id)
        self.exchange = ExchangeConfig(exchange_name=ExchangeType.BINANCE)
        self.strategy = StrategyConfig()
        self.risk = RiskConfig()
        
        # System-wide settings
        self.data_refresh_interval = 300  # 5 minutes in seconds
        self.performance_check_interval = 3600  # 1 hour
        self.heartbeat_interval = 60  # 1 minute
        
        # Feature flags
        self.enable_live_trading = False
        self.enable_telegram_alerts = True
        self.log_level = "INFO"
        
        # Initialize Firebase credential path
        self._setup_firebase_credentials()
    
    def _setup_firebase_credentials(self) -> None:
        """Setup Firebase credentials with error handling."""
        cred_path = self.database.credential_path
        
        # Check if credential file exists
        if not os.path.exists(cred_path):
            logger.warning(f"Firebase credentials not found at {cred_path}")
            
            # Check for alternative locations
            possible_paths = [
                "config/firebase_credentials.json",
                os.path.expanduser("~/.firebase/credentials.json"),
                os.path.join(os.path.dirname(__file__), "firebase_credentials.json")
            ]
            
            for path in possible_paths:
                if os.path.exists(path):
                    self.database.credential_path = path
                    logger.info(f"Found credentials at {path}")
                    return
            
            logger.error("No Firebase credentials found. System will start in read-only mode.")
    
    def validate(self) -> bool:
        """Validate configuration and return True if system can run."""
        issues = []
        
        # Check critical configurations
        if not self.firebase_project_id:
            issues.append("Firebase project ID not configured")
        
        if not os.path.exists(self.database.credential_path):
            issues.append(f"Firebase credentials not found: {self.database.credential_path}")
        
        if self.enable_live_trading and (not self.exchange.api_key or not self.exchange.api_secret):
            issues.append("Live trading enabled but exchange