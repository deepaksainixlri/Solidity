# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Structure

This repository contains two separate blockchain dApps:

### Root Level - Polygon Message Board
- Main application: `index.html` - A decentralized message board on Polygon blockchain
- Package configuration: `package.json` - Frontend-only application with static deployment
- Deployment configuration: `vercel.json` - Static site deployment with security headers

### SimpleBank/ - Decentralized Banking Application
- Main application: `SimpleBank/index.html` - Banking dApp with deposit/withdraw/transfer functionality
- API proxy: `SimpleBank/api/contract.js` - Vercel serverless function for Polygon RPC calls
- Package configuration: `SimpleBank/package.json` - Frontend with API backend
- Deployment configuration: `SimpleBank/vercel.json` - Static site with serverless API

## Development Commands

Both applications use the same development pattern:

```bash
# Development server (serves static files locally)
npm run dev

# Production deployment to Vercel
npm run deploy
```

## Architecture

### Frontend Architecture
- Pure HTML/CSS/JavaScript applications using ES6 modules
- Web3 integration via ethers.js loaded from CDN
- MetaMask wallet connection for user authentication
- Direct smart contract interaction on Polygon network

### Smart Contract Integration
- **Message Board**: Read/write messages to blockchain storage
- **SimpleBank**: Account management, deposits, withdrawals, and transfers
- Contract addresses and ABIs embedded directly in HTML files
- Uses Polygon Amoy testnet for development

### API Layer (SimpleBank only)
- `api/contract.js`: Serverless function that proxies RPC calls to Polygon network
- Handles CORS and provides a secure endpoint for blockchain interactions
- Endpoint: `https://rpc-amoy.polygon.technology/`

## Blockchain Integration

### Network Configuration
- **Network**: Polygon Amoy (testnet)
- **RPC URL**: https://rpc-amoy.polygon.technology/
- **Chain ID**: 80002

### Contract Addresses
- **SimpleBank**: `0xc9DBf9DcE4D1Eb39bD087674481F7E36501E71e0`
- **Message Board**: Contract address embedded in root `index.html`

## Deployment

Both applications are configured for Vercel deployment:
- Static HTML/CSS/JS files served directly
- SimpleBank includes serverless API functions
- Security headers configured for web3 compatibility
- CORS enabled for cross-origin requests