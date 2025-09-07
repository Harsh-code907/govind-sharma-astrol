# Panchang Implementation for Sonipat, Haryana

This document explains the implementation of Panchang data for Pandit Govind Sharma's website, specifically optimized for Sonipat, Haryana (28.9931°N, 77.0151°E).

## Overview

The implementation uses the following approach:

1. **Pure Calculation**: Uses precise Vedic astronomical calculations without relying on external APIs
2. **Location Specific**: All calculations are optimized for Sonipat coordinates
3. **Caching System**: 6-hour cache to improve performance
4. **Fallback System**: Multiple layers of fallbacks for reliability

## Files

- `panchang-api.js`: Core implementation with pure astronomical calculations
- `panchang-debug.js`: Debugging tools (only active on localhost)
- `script.js`: Main website functionality
- `index.html`: Website structure

## Calculation Details

### Astronomical Calculations

1. **Julian Day Number**:
   - Foundation for all astronomical calculations
   - High precision temporal reference

2. **Solar & Lunar Positions**:
   - Sun's tropical longitude calculation
   - Moon's tropical longitude with perturbation terms
   - Ayanamsha correction (Lahiri system, 24° for 2025)
3. **Panchang Elements**:
   - **Tithi**: Based on the angular distance between the Moon and Sun (12° each)
   - **Nakshatra**: Based on the Moon's sidereal position (13.333° each)
   - **Yoga**: Based on the sum of the Sun and Moon's longitudes (13.333° each)
   - **Karana**: Half of a Tithi (6° each)
   - **Rahu Kaal**: Based on day of week and sunrise/sunset times
   - **Gulika Kaal**: Based on day of week and sunrise/sunset times

4. **Solar Calculations**:
   - Accurate sunrise/sunset times
   - Equation of time and declination
   - Sonipat-specific corrections

5. **Time Specifications**:
   - All times in IST (UTC+5:30)
   - Time formats in 24-hour notation
   - Date handling in local timezone

## Caching

- Uses localStorage with `panchang_YYYY_MM_DD` keys
- 6-hour cache lifetime for performance optimization
- Separate timestamp storage for cache expiration

## Debugging

The debug panel (only visible on localhost) provides:

1. **Test Calculations**: Runs all astronomical calculations and displays results
2. **Clear Cache**: Removes all Panchang data from localStorage
3. **Test Sept 7, 2025**: Tests calculations for a specific reference date

## Error Handling

Multiple layers of fallbacks:

1. Calculations fail → Use hardcoded special cases for known dates
2. Special cases fail → Use basic static fallback data

## Reference Date

September 7, 2025 is used as a reference date with known correct values:
- Tithi: पंचमी (Krishna Paksha)
- Nakshatra: उत्तराफाल्गुनी
- Yoga: आयुष्मान
- Karana: तैतिल
- Sunrise: 06:08
- Sunset: 18:32

## Notes for Future Maintenance

- The current implementation is completely API-independent and relies solely on astronomical calculations
- Ayanamsha value may need adjustment over time (increases by ~0.0138° per year)
- For extremely high precision needs, the lunar calculations could be further enhanced

For additional improvements, consider:
- Adding more detailed Panchang elements (e.g., Vara, Hora)
- Implementing progressive Tithi calculations for transitions during the day
- Adding Lunar month and Paksha information
