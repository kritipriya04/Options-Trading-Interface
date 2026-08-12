# Options Trading Interface Redesign

A product design project focused on improving the usability and information architecture of an options trading interface for both beginner and experienced users.

## Overview

Options chains contain a large amount of information such as strike prices, call/put prices, open interest, volume, implied volatility, and price changes. For new users, this can create significant cognitive overload, while experienced users often need quick access to advanced information.

This project explores a redesigned options interface that provides a simpler entry point for beginners while retaining advanced functionality for experienced traders.

## Problem Statement

Traditional options chain interfaces often display a large amount of information simultaneously, making it difficult for users to:

- Identify relevant strike prices
- Compare Call and Put contracts
- Understand important market metrics
- Navigate between basic and advanced information
- Quickly identify relevant contracts

The objective was to create an interface that improves information hierarchy without removing important trading information.

## Product Goals

- Reduce cognitive overload
- Improve options chain readability
- Separate essential and advanced information
- Make strike-price selection easier
- Support both beginner and experienced users
- Create a more intuitive trading workflow

## Key Features

### Simple View

Designed for users who need only the most important information.

Includes:

- Strike price
- Call/Put price
- Price change
- Basic contract information
- Simplified information hierarchy

### Advanced View

Designed for experienced users who require deeper market information.

Includes:

- Open Interest
- Volume
- Implied Volatility
- Bid/Ask information
- Additional contract metrics

### Interactive Strike Selection

Users can select a strike price to view relevant contract information and compare available Call and Put options.

## Product Approach

The project followed a product-design workflow:

1. Identify usability problems
2. Analyze existing options interfaces
3. Study competitor approaches
4. Define user requirements
5. Design information architecture
6. Create beginner and advanced user flows
7. Build an interactive wireframe
8. Evaluate the proposed experience

## Competitor Analysis

The competitor analysis focuses on how different trading platforms structure:

- Options chains
- Strike-price selection
- Market data
- Advanced trading information
- Navigation
- Information density

The analysis was used to identify common patterns and opportunities for improvement.

See `competitor-analysis.md` for the detailed analysis.

## Interactive Prototype

The prototype is implemented as a browser-based HTML interface.

To use the prototype:

1. Clone the repository.
2. Open `wireframe.html` in a modern web browser.
3. Switch between Simple and Advanced views.
4. Select different strike prices to explore the interface.

No backend or installation is required.

## Repository Structure

```text
project-1-options-interface/
│
├── README.md
├── PRD.md
├── competitor-analysis.md
└── wireframe.html
