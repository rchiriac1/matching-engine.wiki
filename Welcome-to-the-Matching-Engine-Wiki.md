This project implements a high-performance, multi-symbol order matching engine, designed to simulate the logic used by real-time trading systems in professional environments.

Core Features
Order Types Supported: GTC (Good Till Cancel), IOC (Immediate or Cancel), FOK (Fill or Kill)

Efficient Matching: Maintains price-time priority using custom PriorityQueue structures

Modular Design: GTC, FOK, and IOC matchers separated into dedicated strategy classes

Symbol-Specific Routing: Each symbol is managed via its own OrderBook

Full Lifecycle Support: Add, cancel, update, and expire orders based on timestamps

Logging: Uses structured logging via java.util.logging.Logger

Testing: All major classes are unit tested with JUnit 5

Test Coverage
OrderBookTest: Validates order insertion, matching logic, expiration, and updates

MatcherTest: Unit tests for GTC, FOK, and IOC matching strategies

MatchingEngineTest: Tests per-symbol routing, order delegation, and state coordination

Next Steps
Add a REST API layer with Spring Boot (in progress on the api branch)

Expose endpoints for submitting, updating, and cancelling orders

Build a basic frontend to visualize the order book and trade history

Add integration and stress tests to simulate high-frequency trading loads

Optionally persist trade and order history for analysis
