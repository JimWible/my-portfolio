# 🔑 API Setup Guide

This guide walks you through setting up all the required API keys for the Retail Site Selection Analytics application.

## Required APIs

### 1. US Census Bureau API (Free)
**Purpose:** Official demographic data, population, income, education statistics

**Setup:**
1. Visit: https://api.census.gov/data/key_signup.html
2. Fill out the form with your organization details
3. Receive API key via email (usually instant)
4. **Cost:** Free
5. **Limits:** 500 requests per day

### 2. Google Places API
**Purpose:** Business location data, competition analysis

**Setup:**
1. Go to [Google Cloud Console](https://console.cloud.google.com)
2. Create new project or select existing one
3. Enable "Places API"
4. Create credentials (API Key)
5. Restrict the key to "Places API" for security
6. **Cost:** $17 per 1,000 requests
7. **Free Tier:** $200 monthly credit

### 3. ESRI Demographics API
**Purpose:** Advanced market segmentation, Tapestry lifestyle data

**Setup:**
1. Visit: https://developers.arcgis.com
2. Create developer account
3. Create new application
4. Note your Client ID and Client Secret
5. **Cost:** Varies by usage tier
6. **Free Tier:** Limited requests for development

### 4. Walk Score API (Optional)
**Purpose:** Walkability, transit, and bike scores

**Setup:**
1. Visit: https://www.walkscore.com/professional/api.php
2. Request API access (approval required)
3. Receive API key
4. **Cost:** Contact for pricing

## Configuration

1. Copy `.streamlit/secrets.toml.example` to `.streamlit/secrets.toml`
2. Add your API keys to the secrets file
3. Never commit `secrets.toml` to version control

## State DOT Integration

The application includes frameworks for integrating with state Department of Transportation traffic data:

- **Texas DOT:** TxDOT Traffic Count Database
- **California DOT:** PeMS (Performance Measurement System)  
- **Florida DOT:** Traffic Monitoring Systems

Each state requires specific API credentials and endpoints.

## Fallback Mode

If APIs are unavailable, the application will run in demo mode with simulated data, allowing you to test functionality without API keys.
