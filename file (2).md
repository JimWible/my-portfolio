# 📖 User Guide - Retail Site Selection Analytics

## Getting Started

### 1. Set Anchor Location
- Enter the address of an anchor retailer (Walmart, Kroger, etc.)
- Or input latitude/longitude coordinates directly
- The application will create a 1-mile analysis radius around this anchor

### 2. Analysis Parameters
- **Radius:** Adjust analysis area (0.5 to 3.0 miles)
- **Retail Type:** Select your business category for optimized scoring

### 3. Site Selection
- Click anywhere on the map within the blue analysis circle
- Click "Analyze This Location" to generate comprehensive report
- Add multiple sites for comparison

## Understanding the Metrics

### Demographics Tab
- **Population:** Total residents within analysis radius
- **Median Income:** Average household income in the area
- **Education Level:** Percentage with college degrees
- **Age Demographics:** Average age and distribution

### Traffic & Access Tab
- **Daily Traffic Count:** Average vehicles per day on nearby roads
- **Peak Hour Volume:** Traffic during busiest hours
- **Walk Score:** Pedestrian accessibility rating (0-100)
- **Transit Score:** Public transportation access

### Market Analysis Tab
- **Competition Density:** Number of similar businesses nearby
- **Market Gaps:** Underserved business categories
- **Tapestry Segmentation:** ESRI lifestyle and spending patterns

### Site Scoring
Our proprietary algorithm weighs:
- Population density (20%)
- Traffic volume (20%)
- Income levels (15%)
- Competition factors (15%)
- Accessibility (15%)
- Market characteristics (15%)

## Best Practices

### For Grocery Stores
- Look for population density >15,000 within 1 mile
- Median income >$50,000
- Limited direct competition (≤2 other grocers)
- High traffic counts >25,000 daily

### For Restaurants
- High pedestrian traffic areas (Walk Score >70)
- Complementary businesses nearby
- Evening traffic patterns
- Higher density of young professionals

### For Gas Stations
- Major traffic arteries with >30,000 daily count
- Highway access or main commuter routes
- Limited nearby competition
- Right-side positioning for traffic flow

## Interpreting Results

### Site Score Ranges
- **90-100:** Excellent location with optimal characteristics
- **80-89:** Very good site with strong fundamentals  
- **70-79:** Good location with some trade-offs
- **60-69:** Marginal site requiring careful analysis
- **<60:** Poor location not recommended

### Data Quality Indicators
- Real API data is always preferred over estimated values
- Check "Data Source" indicators for each metric
- Cross-reference multiple data points for validation

## Troubleshooting

### Map Not Loading
- Check internet connection
- Ensure valid coordinates are entered
- Try refreshing the page

### No Analysis Data
- Verify API keys are correctly configured
- Check that location is within United States
- Ensure sufficient API quota remains

### Inaccurate Results
- Verify the anchor location is correct
- Check analysis radius setting
- Consider local market factors not captured in data
