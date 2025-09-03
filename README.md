FAST TradingView Indicator
==========================

This repository contains the Pine Script code for the "FAST" indicator, a comprehensive oscillator designed for the TradingView platform. It amalgamates a wide array of technical analysis tools to produce a single, unified score that reflects market sentiment.

How it Works
------------

The FAST indicator is a multi-faceted oscillator that does not overlay on the price chart but appears in its own pane. It calculates a final\_result by scoring and weighting various technical analysis components. A positive score suggests bullish sentiment, while a negative score indicates bearish sentiment. The magnitude of the score represents the strength of that sentiment.

The core components of the indicator are:

*   **Volume Weighted Average Price (VWAP):** Calculates a score based on the closing price's distance from the daily VWAP. The further the price moves from the VWAP, the more saturated the score becomes. This component is only included if volume data is available for the asset.
    
*   **Central Pivot Range (CPR):** A score is generated based on the closing price's position relative to the CPR (Top Central Pivot and Bottom Central Pivot). Prices far above the CPR contribute to a positive score, and prices far below contribute to a negative one.
    
*   **Fibonacci Pivots:** The indicator calculates 16 levels of Fibonacci resistance and 16 levels of support. It then generates a granular score based on which pivot level the current price is trading near, providing a detailed measure of support and resistance pressure.
    
*   **Oscillators:** A suite of standard oscillators is used to measure momentum and overbought/oversold conditions:
    
    *   Relative Strength Index (RSI)
        
    *   Stochastic Oscillator (Stoch)
        
    *   Stochastic RSI (StochRSI)
        
    *   Williams %R (WPR)
        
    *   Money Flow Index (MFI)
        
*   **Heiken Ashi:** The script analyzes Heiken Ashi candles to determine the underlying trend, assigning a strong bullish (+100) or bearish (-100) score based on the candle pattern.
    
*   **Candlestick Pattern Recognition:** A major feature of this indicator is its ability to automatically detect a wide range of bullish and bearish candlestick patterns, such as:
    
    *   Engulfing (Bullish/Bearish)
        
    *   Hammer and Hanging Man
        
    *   Doji and Doji Stars
        
    *   Morning and Evening Stars
        
    *   Three White Soldiers / Three Black Crows
        
    *   When a pattern is detected, it assigns a score. The indicator has a memory feature that will hold the last pattern's signal for several bars if no new pattern emerges.
        

How to Use
----------

To use the "FAST" indicator on your TradingView charts, follow these simple steps:

1.  **Copy the Code:** Open the FAST\_indicator\_code.txt file and copy the entire Pine Script code.
    
2.  **Open Pine Editor:** In TradingView, open the chart of the asset you want to analyze. At the bottom of the screen, click on the "Pine Editor" tab.
    
3.  **Paste the Code:** Paste the copied code into the Pine Editor, replacing any existing content.
    
4.  **Add to Chart:** Click the "Add to Chart" button located at the top right of the Pine Editor.
    

The indicator will then be applied to your chart in a separate panel below the main price chart.

Interpreting the Indicator
--------------------------

*   **The White Line:** This is the final\_result, which plots the composite score of all the indicator's components.
    
*   **The Blue Line:** This is the zero line, which serves as a baseline for bullish or bearish sentiment.
    
*   **Bullish Sentiment:** When the white line is above the blue zero line, it suggests that the balance of the indicators is bullish.
    
*   **Bearish Sentiment:** When the white line is below the blue zero line, it suggests that the balance of the indicators is bearish.
    
*   **Strength of Sentiment:** The further the white line moves away from the zero line, the stronger the consensus among the various components, indicating a more robust bullish or bearish sentiment.
    

**Disclaimer:** This is a technical analysis tool and should not be used as the sole basis for making trading decisions. Always use proper risk management and consider other factors before entering a trade. Past performance is not indicative of future results.