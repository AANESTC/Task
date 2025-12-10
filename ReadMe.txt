                            Technical Report on Passenger Journey Forecasting  
                            
1. Dataset 

        The dataset used is “Daily Public Transport Passenger Journeys by Service Type”, containing daily passenger counts for multiple transportation services.
        
Key characteristics:

        Date Field – Represents daily records from transport operations.

        Service Types – Includes Local Route, Light Rail, Peak Service, Rapid Route, School, Other.

        Numerical Demand Values – Each service type has daily passenger journey counts.

        Time-Series Structure – Data is chronological, making it suitable for trend analysis and forecasting.

        Seasonal & Trend Behaviour – Passenger counts vary by weekday, peak periods, school schedules, etc.

2. Insights 

Based on the visualizations and analysis:

        Local Route Has the Highest Daily Usage – Consistently dominant compared to all other service types.

        School Service Shows Strong Weekly Seasonality – Higher usage during weekdays and drops during weekends/holidays.

        Light Rail Shows Stable, Moderate Demand – Less fluctuation, indicating predictable commuter patterns.

        Peak Service & Rapid Route Spike During Office Hours – Clear workday-related demand pattern.

        Other Category Shows Irregular Patterns – Likely influenced by external events or special services.

3. Visualization 

        For each insight, appropriate plots were used:

        Line Graphs – Showed overall trends over time for each service type.

        Bar Charts – Highlighted total passengers per service, useful for comparing categories.

        Trend Plots – Focused on individual services to detect rise/fall patterns.

        Seasonal Visuals – Displayed variation across days/weeks.


4. Forecasting 

        The algorithm used for forecasting is:

        ARIMA (Auto-Regressive Integrated Moving Average)

        A powerful statistical forecasting model used for time-series prediction.

        Captures trend, autocorrelation, and seasonal patterns.


5. Parameters of ARIMA

ARIMA has three key parameters:

        p – Auto-Regressive order

        Determines how many past values influence the prediction.

        Helps capture long-term dependency.

        d – Differencing order

        Controls how much the series is differenced to remove trend.

        q – Moving Average order

        Determines how past error terms contribute to the prediction.

 Model

        Since ARIMA automatically optimizes parameters using auto_arima, the best model (p, d, q) is chosen for each service type individually.

6. Forecast Output

        The model produces 7-day ahead forecasts for:

        Local Route

        Light Rail

        Peak Service

        Rapid Route

        School



This project demonstrates:

Understanding of a realistic public transport dataset

Extraction of meaningful insights

Use of appropriate graphs to visualize passenger behaviour