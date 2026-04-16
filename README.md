# Market-analysis-project
Project for my KPI classes

Source of Data

Primary Provider: Yahoo Finance (via the open-source yfinance Python library).

•	Description: The dataset comprises historical market data for Amazon (Ticker: AMZN,TSLA,GOOGL,MSFT,AAPL). The script explicitly targets the daily closing prices (Close) over a specified time horizon 

•	Mechanism: Data is fetched directly from Yahoo Finance's public APIs. It reflects the official end-of-day trading price on the NASDAQ exchange, adjusted for stock splits.

•	Format: The raw data is returned as a multidimensional Pandas DataFrame, which our pipeline immediately reduces and standardizes into a two-column time-series format (Date and Close).
Key Performance Indicators (KPIs)
The data pipeline and visualization module have been strictly optimized to meet the following criteria:

(a) Completeness

•	Data Integrity: The pipeline utilizes robust error handling (try/except blocks) to ensure that network timeouts or empty API responses are gracefully caught and reported without crashing the application.
•	Visual Completeness: The resulting data visualization is production-ready, featuring full axis labeling, standardized titles, a legend, and a grid overlay to ensure the data is fully comprehensible to the end-user.

(b) Latency

•	In-Memory Processing: All disk I/O operations (e.g., writing to and reading from temporary .csv files) have been eliminated.

•	Execution Speed: By keeping the Pandas DataFrame strictly in-memory, the latency between the data fetch and the final rendering of the matplotlib visualization is reduced to milliseconds, eliminating massive system bottlenecks.

(c) Accuracy

•	Timezone Standardization: Financial data APIs frequently return raw timestamps with localized or shifting timezone data, which can misalign time-series merges later on. The pipeline enforces utc=True during datetime conversion to guarantee 100% accurate, standardized timestamps regardless of the host machine's environment.

•	Fidelity: The data directly mirrors Yahoo Finance's historical records without intermediate rounding or lossy transformations.
(d) Consistency

•	Architectural Consistency: The execution logic is encapsulated within a defined function (analyze_amazon_stock()), preventing variable leakage into the global namespace and ensuring the script behaves consistently whether run independently or imported as a module.

•	Output Consistency: The visualization parameters (figure size, line weights, font sizes, and layout constraints via tight_layout) are hardcoded to ensure the generated plot maintains a uniform appearance across different monitors and operating systems.

Conclusion

•	This data pipeline provides a highly efficient, production-ready approach to extracting and visualizing financial time-series data. By stripping out redundant disk operations and enforcing strict datetime standardization, the module achieves exceptional latency and accuracy. Furthermore, the robust error handling and standardized visual outputs guarantee completeness and consistency, making this code reliable for both automated analytical workflows and interactive financial dashboards.
