# N11.com Search Module Load Testing

## Project Overview
This project contains JMeter test scenarios for load testing the search module of https://www.n11.com/. The tests investigate the behavior of the search functionality and list results after search operations.

## Test Scenarios Analysis

### Current Test Scenarios ✅
1. **Main Page Load Test** - Tests the homepage loading
2. **Search Load Test** - Tests search functionality with various Turkish keywords:
   - telefon (phone)
   - laptop
   - ayakkabı (shoes)
   - kıyafet (clothing)
   - elektronik (electronics)
   - giyim (fashion)
   - ev-yasam (home-living)
   - spor (sports)
3. **Special Characters Test** - Tests search with special characters
4. **Search Result Validation** - Verifies search results contain expected content

### Test Coverage ✅
1. **Response Time Assertions** - Performance thresholds defined (< 3 seconds)
2. **Search Result Validation** - Verification of search results content
3. **Error Handling Tests** - Tests for special characters
4. **HTTP Headers Configuration** - Proper browser simulation
5. **Response Code Validation** - 200 status code assertions

## Test Plan Features

### Performance Testing
- Single user testing
- Response time assertions (< 3 seconds)
- Load testing with 1 user, 1 iteration

### Search Result Validation
- Verify search results contain "n11" website name
- Check response codes (200)
- Validate search functionality with Turkish keywords

### Error Handling
- Special characters in search queries
- Proper XML encoding for special characters
- Graceful error handling

## Requirements Compliance Check

### ✅ Met Requirements:
- JMeter test plan created
- Basic search functionality tested
- Multiple search keywords included
- HTTP headers configured
- Response assertions included
- Performance benchmarks defined
- Search result validation implemented
- Error handling coverage included

## Files Structure
```
burak_dogan_case_jmeter/
├── jmeter-test-plan.jmx          # JMeter test plan
├── README.md                      # This documentation
└── test-scenarios.md             # Detailed test scenarios
```

## How to Run Tests

1. Open JMeter
2. Load the test plan: `jmeter-test-plan.jmx`
3. Configure thread group settings for load testing
4. Run the test and analyze results

## Test Results Analysis

The test plan includes:
- **Aggregate Report**: Overall performance summary
- **View Results Tree**: Detailed request/response analysis
- **Response Time Analysis**: Performance metrics
- **Error Rate Monitoring**: Failed request tracking

## Current Scope

This test plan focuses on:
- Homepage load testing
- Search functionality with Turkish keywords
- Performance testing with single user
- Response code validation
- Special character handling
- Search result content verification 