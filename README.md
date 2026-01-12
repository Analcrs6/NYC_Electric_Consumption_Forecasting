# NYC_Electric_Consumption_Forecasting

This project focuses on the development, tuning, and evaluation of forecasting models for electric consumption data using the Prophet library. The primary goal was to explore various configurations of the Prophet model, assess its performance through quantitative metrics, and visually present the predictions alongside historical data.

Key Highlights:

Data Preparation: Electric consumption data was meticulously prepared, handling missing values and ensuring proper data types for time series analysis.
Model Development: Prophet models were initialized and trained to capture trends and seasonalities in electric consumption.
Model Tuning: Various Prophet model parameters, including growth types ('flat', 'linear') and seasonality components (yearly, weekly, daily), were explored.
Cross-Validation: Cross-validation techniques were applied to robustly evaluate model performance across different time horizons, providing insights into prediction accuracy over time.
Performance Metrics: Key metrics such as Mean Absolute Error (MAE), Mean Absolute Percentage Error (MAPE), and R-squared (R²) were used to quantify model performance.
Visualization: Forecasts were visualized against actual historical data, including confidence intervals, to provide clear insights into prediction quality.
Borough-Specific Analysis: The project extended to forecasting electric consumption for individual boroughs, demonstrating the model's adaptability to disaggregated data and revealing consumption patterns across different regions (e.g., Manhattan showing higher consumption).
Future Work:

Incorporating additional predictors, such as weather data or demographic information, to enhance forecasting accuracy.
Exploring advanced time series models, including neural networks, for comparative analysis.
Scaling the solution for real-time forecasting and integration into operational settings.
This project serves as a comprehensive demonstration of leveraging Prophet for effective time series analysis in utility management and decision-making contexts. The combination of systematic tuning, robust performance evaluation, and intuitive visualization provides a solid foundation for further advancements in electric consumption forecasting.
