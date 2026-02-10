# Design Document: Retail AI MVP

## Overview

The Retail AI MVP is a cloud-based intelligent platform that empowers Indian kirana stores and small retailers with AI-driven inventory management, conversational business insights, and market intelligence. The system is architected for accessibility, supporting low-end devices, intermittent connectivity, and multilingual voice interactions.

### Key Design Principles

1. **Accessibility First**: Design for low-literacy users with voice-first interactions
2. **Resilience**: Handle intermittent connectivity gracefully with offline capabilities
3. **Performance**: Optimize for low-end devices and slow networks
4. **Simplicity**: Minimize cognitive load with conversational interfaces
5. **Scalability**: Support growth from hundreds to thousands of retailers

### Technology Stack

- **Backend**: Python with FastAPI for API services
- **LLM Integration**: OpenAI GPT-4 or Google Gemini for conversational AI
- **Time-Series Forecasting**: Prophet or ARIMA models via statsmodels
- **Database**: PostgreSQL for transactional data, Redis for caching
- **Message Queue**: RabbitMQ for asynchronous processing
- **WhatsApp Integration**: Twilio WhatsApp Business API
- **Speech Processing**: Google Cloud Speech-to-Text and Text-to-Speech
- **Deployment**: AWS (Lambda, ECS, RDS, S3, CloudFront)

## Architecture

### High-Level Architecture

```mermaid
graph TB
    subgraph "Client Layer"
        WA[WhatsApp Client]
        WEB[Web Interface]
    end
    
    subgraph "API Gateway Layer"
        AG[API Gateway]
        WH[WhatsApp Webhook Handler]
    end
    
    subgraph "Application Layer"
        CA[Conversational Assistant Service]
        IE[Inventory Engine Service]
        MI[Market Intelligence Service]
        AUTH[Authentication Service]
    end
    
    subgraph "AI/ML Layer"
        LLM[LLM Service - GPT-4/Gemini]
        STT[Speech-to-Text Service]
        TTS[Text-to-Speech Service]
        FC[Forecasting Engine]
    end
    
    subgraph "Data Layer"
        PG[(PostgreSQL)]
        REDIS[(Redis Cache)]
        S3[(S3 Storage)]
    end
    
    subgraph "Integration Layer"
        MQ[Message Queue]
        TWILIO[Twilio WhatsApp API]
    end
    
    WA --> WH
    WEB --> AG
    WH --> CA
    AG --> CA
    AG --> IE
    AG --> MI
    AG --> AUTH
    
    CA --> LLM
    CA --> STT
    CA --> TTS
    CA --> IE
    CA --> MI
    
    IE --> FC
    IE --> PG
    IE --> REDIS
    
    MI --> PG
    MI --> REDIS
    
    FC --> PG
    
    CA --> MQ
    IE --> MQ
    MI --> MQ
    
    MQ --> TWILIO
    TWILIO --> WA
    
    PG --> S3
```

### Component Interaction Flow

**Query Processing Flow:**
1. User sends message via WhatsApp or web interface
2. Webhook handler receives and validates the message
3. Message is routed to Conversational Assistant
4. If voice input, Speech-to-Text converts to text
5. LLM processes query and determines intent
6. Appropriate service (Inventory/Market Intelligence) is called
7. Response is generated and formatted
8. If voice output requested, Text-to-Speech converts response
9. Response is sent back via WhatsApp or web interface

**Forecasting Flow:**
1. Scheduled job triggers daily forecasting
2. Inventory Engine retrieves historical sales data
3. Forecasting Engine applies time-series models
4. Forecasts are stored in database
5. Reorder points are recalculated
6. Alerts are generated for items below reorder point
7. Alerts are queued for delivery via WhatsApp

## Components and Interfaces

### 1. Conversational Assistant Service

**Responsibilities:**
- Parse and understand natural language queries in Hindi and English
- Maintain conversation context across multiple interactions
- Route queries to appropriate backend services
- Format responses for different output channels
- Handle voice input/output processing

**Key Interfaces:**

```python
class ConversationalAssistant:
    def process_query(
        self,
        user_id: str,
        query: str,
        language: str,
        context: ConversationContext
    ) -> QueryResponse:
        """
        Process a natural language query and generate a response.
        
        Args:
            user_id: Unique identifier for the retailer
            query: The natural language query text
            language: Language code ('hi' or 'en')
            context: Previous conversation context
            
        Returns:
            QueryResponse containing answer and metadata
        """
        pass
    
    def process_voice_input(
        self,
        user_id: str,
        audio_data: bytes,
        language: str
    ) -> QueryResponse:
        """
        Process voice input and generate a response.
        
        Args:
            user_id: Unique identifier for the retailer
            audio_data: Raw audio bytes
            language: Language code ('hi' or 'en')
            
        Returns:
            QueryResponse with text and optional audio response
        """
        pass
    
    def extract_intent(
        self,
        query: str,
        language: str
    ) -> Intent:
        """
        Extract the intent from a natural language query.
        
        Args:
            query: The natural language query text
            language: Language code ('hi' or 'en')
            
        Returns:
            Intent object with type and parameters
        """
        pass
```

**Data Models:**

```python
@dataclass
class ConversationContext:
    user_id: str
    session_id: str
    previous_queries: List[str]
    previous_intents: List[Intent]
    language: str
    timestamp: datetime

@dataclass
class Intent:
    intent_type: str  # 'sales_query', 'inventory_query', 'price_query', etc.
    entities: Dict[str, Any]  # Extracted entities (SKU, date range, etc.)
    confidence: float

@dataclass
class QueryResponse:
    text: str
    audio_url: Optional[str]
    metadata: Dict[str, Any]
    suggested_followups: List[str]
```

### 2. Inventory Engine Service

**Responsibilities:**
- Generate demand forecasts for all SKUs
- Calculate and maintain reorder points
- Track expiry dates and generate alerts
- Compute SKU performance metrics
- Manage inventory levels and transactions

**Key Interfaces:**

```python
class InventoryEngine:
    def generate_forecast(
        self,
        sku_id: str,
        forecast_horizon_days: int = 30
    ) -> Forecast:
        """
        Generate demand forecast for a SKU.
        
        Args:
            sku_id: Unique identifier for the SKU
            forecast_horizon_days: Number of days to forecast
            
        Returns:
            Forecast object with predictions and confidence intervals
        """
        pass
    
    def calculate_reorder_point(
        self,
        sku_id: str,
        service_level: float = 0.95
    ) -> ReorderPoint:
        """
        Calculate optimal reorder point for a SKU.
        
        Args:
            sku_id: Unique identifier for the SKU
            service_level: Desired service level (0-1)
            
        Returns:
            ReorderPoint with quantity and timing
        """
        pass
    
    def check_expiry_alerts(
        self,
        user_id: str,
        days_threshold: int = 7
    ) -> List[ExpiryAlert]:
        """
        Check for products approaching expiry.
        
        Args:
            user_id: Unique identifier for the retailer
            days_threshold: Days before expiry to alert
            
        Returns:
            List of expiry alerts
        """
        pass
    
    def get_sku_performance(
        self,
        sku_id: str,
        period_days: int = 30
    ) -> SKUPerformance:
        """
        Calculate performance metrics for a SKU.
        
        Args:
            sku_id: Unique identifier for the SKU
            period_days: Analysis period in days
            
        Returns:
            SKUPerformance with metrics
        """
        pass
```

**Data Models:**

```python
@dataclass
class Forecast:
    sku_id: str
    predictions: List[float]  # Daily demand predictions
    dates: List[date]
    confidence_intervals: List[Tuple[float, float]]
    accuracy_score: float
    model_used: str

@dataclass
class ReorderPoint:
    sku_id: str
    reorder_quantity: int
    reorder_level: int
    lead_time_days: int
    safety_stock: int

@dataclass
class ExpiryAlert:
    sku_id: str
    sku_name: str
    quantity: int
    expiry_date: date
    days_until_expiry: int
    recommended_action: str

@dataclass
class SKUPerformance:
    sku_id: str
    turnover_rate: float
    profit_contribution: float
    stockout_days: int
    average_daily_sales: float
    trend: str  # 'increasing', 'stable', 'decreasing'
```

### 3. Forecasting Engine

**Responsibilities:**
- Apply time-series forecasting models
- Handle cold-start scenarios with limited data
- Evaluate and improve forecast accuracy
- Adapt to seasonal patterns and trends

**Key Interfaces:**

```python
class ForecastingEngine:
    def train_model(
        self,
        sku_id: str,
        historical_data: pd.DataFrame
    ) -> ForecastModel:
        """
        Train a forecasting model for a SKU.
        
        Args:
            sku_id: Unique identifier for the SKU
            historical_data: DataFrame with date and sales columns
            
        Returns:
            Trained ForecastModel
        """
        pass
    
    def predict(
        self,
        model: ForecastModel,
        horizon_days: int
    ) -> np.ndarray:
        """
        Generate predictions using a trained model.
        
        Args:
            model: Trained forecasting model
            horizon_days: Number of days to predict
            
        Returns:
            Array of predictions
        """
        pass
    
    def evaluate_accuracy(
        self,
        predictions: np.ndarray,
        actuals: np.ndarray
    ) -> float:
        """
        Calculate forecast accuracy.
        
        Args:
            predictions: Predicted values
            actuals: Actual values
            
        Returns:
            Accuracy score (0-1)
        """
        pass
    
    def handle_cold_start(
        self,
        category: str,
        similar_skus: List[str]
    ) -> ForecastModel:
        """
        Generate initial forecast for new SKU without history.
        
        Args:
            category: Product category
            similar_skus: List of similar SKU IDs
            
        Returns:
            Initial ForecastModel based on category patterns
        """
        pass
```

### 4. Market Intelligence Service

**Responsibilities:**
- Track local market prices
- Analyze demand trends by category
- Generate pricing recommendations
- Detect significant market changes

**Key Interfaces:**

```python
class MarketIntelligenceService:
    def track_market_prices(
        self,
        sku_id: str,
        location: str
    ) -> MarketPriceData:
        """
        Get current market price data for a SKU.
        
        Args:
            sku_id: Unique identifier for the SKU
            location: Geographic location identifier
            
        Returns:
            MarketPriceData with price ranges and statistics
        """
        pass
    
    def generate_pricing_recommendation(
        self,
        sku_id: str,
        cost: float,
        desired_margin: float
    ) -> PricingRecommendation:
        """
        Generate competitive pricing recommendation.
        
        Args:
            sku_id: Unique identifier for the SKU
            cost: Retailer's cost for the product
            desired_margin: Desired profit margin (0-1)
            
        Returns:
            PricingRecommendation with suggested price and rationale
        """
        pass
    
    def analyze_category_trends(
        self,
        category: str,
        period_days: int = 7
    ) -> CategoryTrend:
        """
        Analyze demand trends for a product category.
        
        Args:
            category: Product category identifier
            period_days: Analysis period in days
            
        Returns:
            CategoryTrend with trend direction and insights
        """
        pass
```

**Data Models:**

```python
@dataclass
class MarketPriceData:
    sku_id: str
    min_price: float
    max_price: float
    median_price: float
    sample_size: int
    last_updated: datetime

@dataclass
class PricingRecommendation:
    sku_id: str
    recommended_price: float
    market_position: str  # 'low', 'medium', 'high'
    expected_margin: float
    rationale: str

@dataclass
class CategoryTrend:
    category: str
    trend_direction: str  # 'up', 'down', 'stable'
    growth_rate: float
    top_products: List[str]
    insights: str
```

### 5. WhatsApp Interface Handler

**Responsibilities:**
- Handle WhatsApp webhook events
- Format messages for WhatsApp constraints
- Support text, voice, and image inputs
- Manage conversation state
- Queue and deliver notifications

**Key Interfaces:**

```python
class WhatsAppHandler:
    def handle_incoming_message(
        self,
        webhook_data: Dict[str, Any]
    ) -> None:
        """
        Process incoming WhatsApp message.
        
        Args:
            webhook_data: Webhook payload from Twilio
        """
        pass
    
    def send_message(
        self,
        user_id: str,
        message: str,
        media_url: Optional[str] = None
    ) -> bool:
        """
        Send a message to a user via WhatsApp.
        
        Args:
            user_id: Unique identifier for the retailer
            message: Text message to send
            media_url: Optional media attachment URL
            
        Returns:
            Success status
        """
        pass
    
    def format_for_whatsapp(
        self,
        response: QueryResponse
    ) -> str:
        """
        Format a response for WhatsApp message constraints.
        
        Args:
            response: QueryResponse to format
            
        Returns:
            Formatted message string
        """
        pass
```

### 6. Authentication Service

**Responsibilities:**
- Handle user registration and authentication
- Manage OTP-based multi-factor authentication
- Maintain user sessions
- Control access to resources

**Key Interfaces:**

```python
class AuthenticationService:
    def register_user(
        self,
        phone_number: str,
        business_name: str,
        language_preference: str
    ) -> User:
        """
        Register a new retailer.
        
        Args:
            phone_number: User's phone number
            business_name: Name of the retail business
            language_preference: Preferred language ('hi' or 'en')
            
        Returns:
            Created User object
        """
        pass
    
    def send_otp(
        self,
        phone_number: str
    ) -> bool:
        """
        Send OTP for authentication.
        
        Args:
            phone_number: User's phone number
            
        Returns:
            Success status
        """
        pass
    
    def verify_otp(
        self,
        phone_number: str,
        otp: str
    ) -> AuthToken:
        """
        Verify OTP and generate auth token.
        
        Args:
            phone_number: User's phone number
            otp: One-time password
            
        Returns:
            AuthToken for authenticated session
        """
        pass
```

## Data Models

### Core Entities

```python
@dataclass
class User:
    user_id: str
    phone_number: str
    business_name: str
    language_preference: str
    location: str
    subscription_tier: str
    created_at: datetime
    last_active: datetime

@dataclass
class SKU:
    sku_id: str
    user_id: str
    name: str
    category: str
    cost: float
    selling_price: float
    current_stock: int
    reorder_point: int
    lead_time_days: int
    expiry_date: Optional[date]
    created_at: datetime

@dataclass
class SalesTransaction:
    transaction_id: str
    user_id: str
    sku_id: str
    quantity: int
    unit_price: float
    total_amount: float
    timestamp: datetime

@dataclass
class InventoryTransaction:
    transaction_id: str
    user_id: str
    sku_id: str
    transaction_type: str  # 'purchase', 'sale', 'adjustment', 'expiry'
    quantity_change: int
    timestamp: datetime
    notes: Optional[str]
```

### Database Schema

**Users Table:**
```sql
CREATE TABLE users (
    user_id UUID PRIMARY KEY,
    phone_number VARCHAR(15) UNIQUE NOT NULL,
    business_name VARCHAR(255) NOT NULL,
    language_preference VARCHAR(2) DEFAULT 'en',
    location VARCHAR(255),
    subscription_tier VARCHAR(50) DEFAULT 'mvp',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    last_active TIMESTAMP,
    INDEX idx_phone (phone_number)
);
```

**SKUs Table:**
```sql
CREATE TABLE skus (
    sku_id UUID PRIMARY KEY,
    user_id UUID REFERENCES users(user_id),
    name VARCHAR(255) NOT NULL,
    category VARCHAR(100),
    cost DECIMAL(10, 2),
    selling_price DECIMAL(10, 2),
    current_stock INTEGER DEFAULT 0,
    reorder_point INTEGER,
    lead_time_days INTEGER DEFAULT 7,
    expiry_date DATE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    INDEX idx_user_sku (user_id, sku_id),
    INDEX idx_expiry (expiry_date)
);
```

**Sales Transactions Table:**
```sql
CREATE TABLE sales_transactions (
    transaction_id UUID PRIMARY KEY,
    user_id UUID REFERENCES users(user_id),
    sku_id UUID REFERENCES skus(sku_id),
    quantity INTEGER NOT NULL,
    unit_price DECIMAL(10, 2) NOT NULL,
    total_amount DECIMAL(10, 2) NOT NULL,
    timestamp TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    INDEX idx_user_time (user_id, timestamp),
    INDEX idx_sku_time (sku_id, timestamp)
);
```

**Forecasts Table:**
```sql
CREATE TABLE forecasts (
    forecast_id UUID PRIMARY KEY,
    sku_id UUID REFERENCES skus(sku_id),
    forecast_date DATE NOT NULL,
    predicted_demand DECIMAL(10, 2),
    confidence_lower DECIMAL(10, 2),
    confidence_upper DECIMAL(10, 2),
    model_used VARCHAR(50),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    INDEX idx_sku_date (sku_id, forecast_date)
);
```

## Correctness Properties


*A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

### Inventory Intelligence Properties

**Property 1: Forecast Generation Completeness**
*For any* SKU with at least 30 days of historical sales data, generating a forecast should produce predictions for all requested days in the forecast horizon.
**Validates: Requirements 1.1**

**Property 2: Reorder Alert Triggering**
*For any* SKU where current inventory level is less than or equal to the reorder point, the system should generate a reorder alert.
**Validates: Requirements 1.2**

**Property 3: Expiry Alert Detection**
*For any* SKU with an expiry date within the specified threshold (default 7 days), the system should generate an expiry alert.
**Validates: Requirements 1.3**

**Property 4: Reorder Point Sensitivity**
*For any* SKU, increasing demand variability or lead time should increase the calculated reorder point, while all other factors remain constant.
**Validates: Requirements 1.4**

**Property 5: Performance Metrics Completeness**
*For any* SKU with at least 30 days of sales history, calculating performance should return all required metrics (turnover rate, profit contribution, stockout days, average daily sales, trend).
**Validates: Requirements 1.5**

**Property 6: Cold Start Forecasting**
*For any* new SKU without historical sales data, the system should generate a forecast using category-level patterns from similar SKUs.
**Validates: Requirements 1.7**

### Conversational Assistant Properties

**Property 7: Multi-Channel Query Processing**
*For any* valid query submitted through any supported channel (WhatsApp, web, voice), the system should process it and generate a response.
**Validates: Requirements 2.1, 2.5, 3.1**

**Property 8: Voice Response Availability**
*For any* query where voice output is requested, the system should provide both text and audio response options.
**Validates: Requirements 2.6**

### WhatsApp Integration Properties

**Property 9: WhatsApp Message Format Compliance**
*For any* query response sent via WhatsApp, the formatted message should comply with WhatsApp constraints (message length, formatting rules).
**Validates: Requirements 3.2**

**Property 10: Multi-Modal Input Support**
*For any* input type (text, voice note, image) sent via WhatsApp, the system should accept and process it appropriately.
**Validates: Requirements 3.3**

**Property 11: Alert Delivery via WhatsApp**
*For any* generated alert (expiry or reorder), the system should queue and deliver a notification via WhatsApp to the affected retailer.
**Validates: Requirements 3.4**

**Property 12: Report Delivery**
*For any* report request via WhatsApp, the system should deliver the report as either a formatted message or downloadable file.
**Validates: Requirements 3.5**

**Property 13: Conversation Context Preservation**
*For any* sequence of messages in a conversation, the system should maintain context such that follow-up queries can reference previous interactions.
**Validates: Requirements 3.6**

### Market Intelligence Properties

**Property 14: Market Price Aggregation**
*For any* SKU with available market price data, the system should calculate and return price ranges (min, max, median) across all data points.
**Validates: Requirements 4.1**

**Property 15: Pricing Recommendation Factors**
*For any* SKU, the pricing recommendation should be influenced by the retailer's cost, desired margin, and current market prices.
**Validates: Requirements 4.2, 4.5**

**Property 16: Category Trend Analysis**
*For any* product category with sales data, weekly trend analysis should produce a trend direction (up, down, stable) and growth rate.
**Validates: Requirements 4.3**

**Property 17: Price Change Detection**
*For any* SKU where market price changes by more than a defined threshold, the system should generate and send a notification to affected retailers.
**Validates: Requirements 4.4**

### Offline and Resilience Properties

**Property 18: Query Queueing During Offline**
*For any* query submitted when internet connectivity is unavailable, the system should queue the query and process it when connectivity is restored.
**Validates: Requirements 5.3**

**Property 19: Data Caching**
*For any* frequently accessed data, after the first retrieval, subsequent requests should be served from cache until cache expiration.
**Validates: Requirements 5.4**

**Property 20: Offline Data Access**
*For any* retailer, the most recent 7 days of sales and inventory data should be accessible without network connectivity.
**Validates: Requirements 5.6**

### Onboarding and Data Import Properties

**Property 21: First-Use Guidance**
*For any* feature, contextual guidance should be shown on first use and not shown on subsequent uses for the same user.
**Validates: Requirements 6.3**

**Property 22: Multi-Format Data Import**
*For any* valid data file in supported formats (Excel, CSV), the import function should successfully parse and load the data.
**Validates: Requirements 6.4**

**Property 23: Cold Start Onboarding**
*For any* new retailer without historical sales data, the system should trigger a simplified setup flow using category estimates.
**Validates: Requirements 6.5**

### Security and Privacy Properties

**Property 24: OTP Authentication Requirement**
*For any* authentication attempt, the system should require successful OTP verification before granting access.
**Validates: Requirements 7.3**

**Property 25: Data Anonymization in Aggregation**
*For any* aggregated market intelligence data, individual retailer identifiers should not be present in the output.
**Validates: Requirements 7.5**

**Property 26: Data Export and Deletion**
*For any* retailer, the system should provide functions to export all their data and to permanently delete all their data.
**Validates: Requirements 7.6**

### Error Handling and Reliability Properties

**Property 27: Error Logging and Notification**
*For any* system error that occurs, the error should be logged with full context and an administrator notification should be sent.
**Validates: Requirements 8.3**

**Property 28: Automated Backup Execution**
*For any* 24-hour period, the system should execute at least one automated backup of all data.
**Validates: Requirements 8.4**

**Property 29: Graceful Degradation**
*For any* component failure, the system should continue to provide core functionality with reduced capabilities rather than complete failure.
**Validates: Requirements 8.5**

### Multilingual Properties

**Property 30: Dual Language Support**
*For any* user interaction, the system should accept and process input in both Hindi and English.
**Validates: Requirements 9.1**

**Property 31: Language Switch Context Preservation**
*For any* conversation where the user switches language mid-conversation, the system should maintain the conversation context across the language change.
**Validates: Requirements 9.2**

**Property 32: Indian Number Formatting**
*For any* number or currency value displayed to users, the formatting should follow Indian conventions (lakhs, crores, ₹ symbol).
**Validates: Requirements 9.4**

### Analytics and Reporting Properties

**Property 33: Daily Sales Summary Generation**
*For any* 24-hour period, the system should automatically generate a sales summary for each active retailer.
**Validates: Requirements 10.1**

**Property 34: Key Metrics Calculation**
*For any* retailer with sales history, the system should calculate and display all key metrics (stockout rate, expiry loss percentage, inventory turnover).
**Validates: Requirements 10.3**

**Property 35: Significant Change Highlighting**
*For any* performance metric that changes by more than a defined threshold, the system should highlight the change and provide contextual explanation.
**Validates: Requirements 10.4**

**Property 36: Period Comparison**
*For any* two time periods, the system should calculate and display comparative performance metrics.
**Validates: Requirements 10.5**

**Property 37: SKU Performance Ranking**
*For any* set of SKUs, the system should rank them by performance metrics and identify top and bottom performers.
**Validates: Requirements 10.6**

### Subscription and Billing Properties

**Property 38: Trial Period Enforcement**
*For any* new user, access should be granted during the 14-day trial period and restricted after trial expiration unless a subscription is activated.
**Validates: Requirements 11.2**

**Property 39: Usage Limit Notification**
*For any* retailer whose usage approaches or exceeds fair use limits, the system should send a notification before applying additional charges.
**Validates: Requirements 11.3**

**Property 40: Subscription Plan Support**
*For any* retailer, the system should support both monthly and annual subscription plan options.
**Validates: Requirements 11.5**

## Error Handling

### Error Categories

1. **Input Validation Errors**
   - Invalid query format
   - Unsupported language
   - Malformed data in imports
   - Invalid date ranges

2. **Data Errors**
   - Insufficient historical data for forecasting
   - Missing SKU information
   - Inconsistent inventory records

3. **External Service Errors**
   - LLM API failures
   - Speech-to-Text service unavailable
   - WhatsApp API errors
   - Database connection failures

4. **Business Logic Errors**
   - Negative inventory calculations
   - Invalid pricing recommendations
   - Forecast accuracy below threshold

### Error Handling Strategies

**Graceful Degradation:**
```python
def process_query_with_fallback(query: str, user_id: str) -> QueryResponse:
    """
    Process query with fallback strategies for service failures.
    """
    try:
        # Try primary LLM service
        return llm_service.process(query, user_id)
    except LLMServiceError:
        try:
            # Fallback to secondary LLM service
            return fallback_llm_service.process(query, user_id)
        except Exception:
            # Fallback to rule-based processing
            return rule_based_processor.process(query, user_id)
```

**Retry Logic with Exponential Backoff:**
```python
def send_whatsapp_message_with_retry(
    user_id: str,
    message: str,
    max_retries: int = 3
) -> bool:
    """
    Send WhatsApp message with exponential backoff retry.
    """
    for attempt in range(max_retries):
        try:
            return whatsapp_api.send_message(user_id, message)
        except TransientError as e:
            if attempt < max_retries - 1:
                wait_time = 2 ** attempt
                time.sleep(wait_time)
            else:
                # Queue for later delivery
                message_queue.enqueue(user_id, message)
                return False
```

**User-Friendly Error Messages:**
```python
ERROR_MESSAGES = {
    "insufficient_data": {
        "en": "I need at least 30 days of sales history to generate accurate forecasts. Would you like to set up using category estimates?",
        "hi": "सटीक पूर्वानुमान के लिए मुझे कम से कम 30 दिनों का बिक्री इतिहास चाहिए। क्या आप श्रेणी अनुमानों का उपयोग करके सेटअप करना चाहेंगे?"
    },
    "service_unavailable": {
        "en": "I'm having trouble connecting right now. Your query has been saved and I'll respond as soon as I'm back online.",
        "hi": "मुझे अभी कनेक्ट करने में परेशानी हो रही है। आपका प्रश्न सहेज लिया गया है और मैं ऑनलाइन होते ही जवाब दूंगा।"
    }
}
```

### Logging and Monitoring

**Structured Logging:**
```python
import structlog

logger = structlog.get_logger()

def log_error(error: Exception, context: Dict[str, Any]):
    """
    Log error with structured context.
    """
    logger.error(
        "system_error",
        error_type=type(error).__name__,
        error_message=str(error),
        user_id=context.get("user_id"),
        component=context.get("component"),
        timestamp=datetime.utcnow().isoformat(),
        stack_trace=traceback.format_exc()
    )
```

**Health Checks:**
```python
class HealthCheckService:
    def check_system_health(self) -> HealthStatus:
        """
        Check health of all system components.
        """
        return HealthStatus(
            database=self._check_database(),
            llm_service=self._check_llm_service(),
            whatsapp_api=self._check_whatsapp_api(),
            cache=self._check_cache(),
            overall_status=self._calculate_overall_status()
        )
```

## Testing Strategy

### Dual Testing Approach

The testing strategy employs both unit tests and property-based tests to ensure comprehensive coverage:

- **Unit tests**: Verify specific examples, edge cases, and error conditions
- **Property tests**: Verify universal properties across all inputs
- Together, they provide comprehensive coverage where unit tests catch concrete bugs and property tests verify general correctness

### Property-Based Testing

**Framework**: We will use **Hypothesis** for Python, which is the standard property-based testing library.

**Configuration**: Each property test will run a minimum of 100 iterations to ensure thorough coverage through randomization.

**Test Tagging**: Each property-based test will include a comment tag referencing the design document property:
```python
# Feature: retail-ai-mvp, Property 1: Forecast Generation Completeness
```

**Implementation Principle**: Each correctness property in this design document will be implemented by a SINGLE property-based test.

### Test Categories

**1. Inventory Intelligence Tests**

Unit Tests:
- Test forecast generation with exactly 30 days of data (boundary case)
- Test reorder alert with inventory exactly at reorder point (boundary case)
- Test expiry alert with expiry exactly 7 days away (boundary case)
- Test forecast accuracy calculation with known data
- Test cold start with empty category data (error case)

Property Tests:
- Property 1: Forecast completeness for any SKU with sufficient data
- Property 2: Reorder alert triggering for any inventory below threshold
- Property 3: Expiry alert detection for any SKU within threshold
- Property 4: Reorder point sensitivity to input parameters
- Property 5: Performance metrics completeness
- Property 6: Cold start forecasting fallback

**2. Conversational Assistant Tests**

Unit Tests:
- Test specific Hindi query examples
- Test specific English query examples
- Test ambiguous query handling
- Test unsupported query types (error case)
- Test query with missing context (error case)

Property Tests:
- Property 7: Multi-channel query processing for any valid query
- Property 8: Voice response availability for any query requesting audio

**3. WhatsApp Integration Tests**

Unit Tests:
- Test message exactly at WhatsApp length limit (boundary case)
- Test message exceeding WhatsApp length limit (edge case)
- Test voice note processing
- Test image input processing
- Test malformed webhook data (error case)

Property Tests:
- Property 9: WhatsApp format compliance for any response
- Property 10: Multi-modal input support for any input type
- Property 11: Alert delivery for any generated alert
- Property 12: Report delivery for any report request
- Property 13: Context preservation across any message sequence

**4. Market Intelligence Tests**

Unit Tests:
- Test price aggregation with single data point (edge case)
- Test price aggregation with identical prices (edge case)
- Test pricing recommendation with zero margin (boundary case)
- Test trend analysis with flat sales (edge case)

Property Tests:
- Property 14: Market price aggregation for any price dataset
- Property 15: Pricing recommendation factors for any SKU
- Property 16: Category trend analysis for any category
- Property 17: Price change detection for any significant change

**5. Offline and Resilience Tests**

Unit Tests:
- Test query queueing with single offline query
- Test cache hit on second access
- Test cache miss on first access
- Test offline access with exactly 7 days of data (boundary case)

Property Tests:
- Property 18: Query queueing for any offline query
- Property 19: Data caching for any frequently accessed data
- Property 20: Offline data access for any recent data

**6. Security and Privacy Tests**

Unit Tests:
- Test OTP verification with correct code
- Test OTP verification with incorrect code (error case)
- Test OTP expiration (boundary case)
- Test data export format
- Test data deletion completeness

Property Tests:
- Property 24: OTP requirement for any authentication attempt
- Property 25: Data anonymization for any aggregated data
- Property 26: Data export and deletion for any retailer

**7. Multilingual Tests**

Unit Tests:
- Test specific Hindi phrases
- Test specific English phrases
- Test code-mixed query examples
- Test unsupported language (error case)

Property Tests:
- Property 30: Dual language support for any interaction
- Property 31: Language switch context preservation
- Property 32: Indian number formatting for any number

**8. Analytics and Reporting Tests**

Unit Tests:
- Test daily summary with zero sales (edge case)
- Test metrics with single transaction (edge case)
- Test comparison with identical periods (edge case)
- Test ranking with single SKU (edge case)

Property Tests:
- Property 33: Daily sales summary generation
- Property 34: Key metrics calculation for any retailer
- Property 35: Significant change highlighting
- Property 36: Period comparison for any two periods
- Property 37: SKU performance ranking for any SKU set

### Integration Tests

- End-to-end query flow from WhatsApp to response
- Forecast generation and alert delivery pipeline
- User onboarding and first query flow
- Data import and immediate query on imported data
- Offline mode transition and query queueing
- Multi-language conversation flow

### Performance Tests

- Response time under load (100 concurrent users)
- Query processing time on 2G/3G simulated networks
- Database query performance with large datasets
- Cache hit rate measurement
- Memory usage on low-end device simulation

### Example Property-Based Test

```python
from hypothesis import given, strategies as st
import pytest

# Feature: retail-ai-mvp, Property 1: Forecast Generation Completeness
@given(
    historical_data=st.lists(
        st.floats(min_value=0, max_value=1000),
        min_size=30,
        max_size=365
    ),
    forecast_horizon=st.integers(min_value=1, max_value=90)
)
def test_forecast_generation_completeness(historical_data, forecast_horizon):
    """
    Property: For any SKU with at least 30 days of historical sales data,
    generating a forecast should produce predictions for all requested days.
    
    Validates: Requirements 1.1
    """
    # Arrange
    sku_id = "test-sku"
    inventory_engine = InventoryEngine()
    
    # Create SKU with historical data
    dates = [date.today() - timedelta(days=i) for i in range(len(historical_data))]
    sales_data = pd.DataFrame({
        'date': dates,
        'quantity': historical_data
    })
    
    # Act
    forecast = inventory_engine.generate_forecast(
        sku_id=sku_id,
        forecast_horizon_days=forecast_horizon
    )
    
    # Assert
    assert len(forecast.predictions) == forecast_horizon
    assert len(forecast.dates) == forecast_horizon
    assert all(pred >= 0 for pred in forecast.predictions)
    assert forecast.accuracy_score >= 0 and forecast.accuracy_score <= 1
```

### Test Data Management

**Synthetic Data Generation:**
- Use Faker library for generating realistic Indian names, addresses, phone numbers
- Generate realistic sales patterns with seasonality and trends
- Create diverse product catalogs across categories

**Test Fixtures:**
- Sample kirana store inventory (50-100 SKUs)
- Historical sales data (90 days)
- Market price data for common products
- Sample queries in Hindi and English

### Continuous Testing

- Run unit tests on every commit
- Run property tests on every pull request
- Run integration tests nightly
- Run performance tests weekly
- Monitor test coverage (target: 80%+ code coverage)

## Deployment Architecture

### AWS Infrastructure

```mermaid
graph TB
    subgraph "Edge Layer"
        CF[CloudFront CDN]
    end
    
    subgraph "API Layer"
        APIGW[API Gateway]
        ALB[Application Load Balancer]
    end
    
    subgraph "Compute Layer"
        LAMBDA[Lambda Functions]
        ECS[ECS Fargate Containers]
    end
    
    subgraph "Data Layer"
        RDS[(RDS PostgreSQL)]
        ELASTICACHE[(ElastiCache Redis)]
        S3[(S3 Buckets)]
    end
    
    subgraph "Message Layer"
        SQS[SQS Queues]
        SNS[SNS Topics]
    end
    
    subgraph "Monitoring"
        CW[CloudWatch]
        XRAY[X-Ray]
    end
    
    CF --> APIGW
    APIGW --> LAMBDA
    APIGW --> ALB
    ALB --> ECS
    
    LAMBDA --> RDS
    LAMBDA --> ELASTICACHE
    LAMBDA --> S3
    LAMBDA --> SQS
    
    ECS --> RDS
    ECS --> ELASTICACHE
    ECS --> S3
    ECS --> SQS
    
    SQS --> SNS
    
    LAMBDA --> CW
    ECS --> CW
    LAMBDA --> XRAY
    ECS --> XRAY
```

### Service Deployment Strategy

**API Gateway + Lambda** (for lightweight, stateless operations):
- WhatsApp webhook handling
- Authentication and OTP verification
- Simple query routing
- Alert notifications

**ECS Fargate** (for stateful, compute-intensive operations):
- Conversational Assistant (LLM integration)
- Forecasting Engine
- Market Intelligence processing
- Report generation

**Scheduled Jobs** (CloudWatch Events + Lambda):
- Daily forecast generation
- Daily sales summaries
- Weekly trend analysis
- Automated backups

### Scalability Considerations

- **Horizontal Scaling**: ECS services auto-scale based on CPU/memory utilization
- **Database Scaling**: RDS read replicas for query distribution
- **Caching Strategy**: Redis for session data, query results, and frequently accessed data
- **Async Processing**: SQS queues for non-blocking operations (alerts, reports)
- **CDN**: CloudFront for static assets and API response caching

### Cost Optimization

- Use Lambda for sporadic, low-latency operations (pay per invocation)
- Use ECS Spot instances for batch processing jobs
- Implement aggressive caching to reduce database queries
- Use S3 Intelligent-Tiering for backup storage
- Set up CloudWatch alarms for cost anomalies

### Monitoring and Observability

**Key Metrics:**
- API response time (p50, p95, p99)
- Error rate by endpoint
- LLM API latency and cost
- Database query performance
- Cache hit rate
- WhatsApp message delivery rate
- Forecast accuracy over time

**Alerting:**
- Response time > 2 seconds
- Error rate > 1%
- Database connection pool exhaustion
- LLM API failures
- WhatsApp API failures
- Forecast accuracy < 85%

## Security Considerations

### Authentication and Authorization

- JWT tokens for API authentication
- OTP-based multi-factor authentication via SMS
- Role-based access control (retailer, admin, support)
- API rate limiting per user (100 requests/minute)

### Data Protection

- TLS 1.3 for all data in transit
- AES-256 encryption for data at rest
- Database encryption using AWS RDS encryption
- S3 bucket encryption for backups
- Secrets management using AWS Secrets Manager

### Privacy Compliance

- Data anonymization for market intelligence aggregation
- User consent tracking for data sharing
- Data retention policies (7 years for financial data)
- Right to data portability (export functionality)
- Right to be forgotten (data deletion functionality)

### Security Best Practices

- Input validation and sanitization
- SQL injection prevention (parameterized queries)
- XSS prevention (output encoding)
- CSRF protection for web interface
- Regular security audits and penetration testing
- Dependency vulnerability scanning
- Least privilege principle for IAM roles

## Future Enhancements (Post-MVP)

1. **Advanced Analytics**
   - Predictive analytics for customer behavior
   - Basket analysis for product recommendations
   - Seasonal trend detection and planning

2. **Supplier Integration**
   - Direct ordering from suppliers
   - Automated purchase order generation
   - Supplier performance tracking

3. **Customer Engagement**
   - Loyalty program management
   - Customer segmentation
   - Targeted promotions

4. **Financial Management**
   - Profit and loss tracking
   - Cash flow forecasting
   - Tax calculation and filing assistance

5. **Multi-Store Support**
   - Chain management for retailers with multiple locations
   - Centralized inventory visibility
   - Inter-store transfer optimization

6. **Mobile App**
   - Native Android app for better offline support
   - Barcode scanning for inventory management
   - Push notifications for alerts
