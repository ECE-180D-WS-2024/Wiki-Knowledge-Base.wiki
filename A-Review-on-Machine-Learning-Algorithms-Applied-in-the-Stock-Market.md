## I. Introduction
The stock market has always been highly data-driven in order to make substantial profits. Exchanges such as NASDAQ possess historical records on stock movements of various companies ever since its foundation during the 1970s. As such, this information was highly valuable for traders employing trading strategies reliant on charting and the use of technical indicators.

In this modern age, market participants are able to execute near-instantaneous trades through online brokerage accounts. The outcomes of various trades may very well be dictated by the participant’s ability to effectively analyze fluctuating data and execute trades in a matter of seconds. Therefore, the development of quick, robust, and technically advanced approaches to stock market trading are needed. As such, the application of machine learning algorithms is exactly what is needed to execute high frequency trades.

This article aims to evaluate the application of various machine learning algorithms in the stock market such as regression-based models, time series forecasting models, and deep learning models.


## II. Machine Learning Algorithms for Stock Market Prediction

# Linear Regression Model
The “Linear Regression” is one of the simplest machine learning algorithms used in the stock market. The fundamental points are that this algorithm uses a regression equation to establish a linear relationship between dependent and independent variables to visualize general trends. Depending on the type of analysis being performed, the introduction of multiple independent variables(e.g. Trading volume, market capitalization) to see a more generalized effect towards the dependent variable(e.g stock price). Despite this, the downside of this model is that it may be harder to model complex patterns that may arise from non-linear trends within the dataset.

# Autoregressive Integrated Moving Average Model (ARIMA)
The ARIMA model is a popular time series forecasting technique. This model is built on 3 key components: Autoregression which models how current values are dependent on past values, Integrated converts the time series data to a stationary format to better understand underlying trends, Moving Average which eliminates noise from outliers to better visualize a stock trend. Overall, the ARIMA model is strongly suited for short term trades based solely off of historical market data. Consequently, it is vulnerable to market sentiment that may arise from news such as trade embargoes, resource shortages, etc.

# Deep Q-Networks (DQN)
	The DQN model is a combination of both deep learning and reinforcement learning. The general idea behind the DQN model is that it uses an agent to continuously interact within a specified environment. Furthermore, it uses the concepts of states to analyze its relative situation within the environment and a Q-function to approximate the most ideal action given a certain state. Based on this action, the agent adopts a reinforcement learning approach to either reward or penalize the model based on the action adopted. To further optimize a DQN, raw data may be preprocessed such that the agent is able to adopt various technical indicators and market sentiment. As such, the DQN is highly suitable for short and long term analysis of stocks considering that it can learn various trading strategies faster. Despite its highly robust nature, the development of such models are computationally expensive and time consuming to implement.

# Long Short Term Memory (LSTM) Model
	The “Long Short Term Memory” falls under the realm of both time forecasting and deep learning. LSTMs are built off of recurrent neural network(RNN) architecture. However, what differentiates this model from RNNs is the presence of memory cells that are ideal for learning long term dependencies in market data. Consequently, LSTMs are computationally expensive arising from the fact that they require large datasets to properly learn complex trends in market data. Moreover, this model is easily overfitted depending on the architecture complexity.

## III. Conclusion
	The review of the various approaches has explored the application of machine learning algorithms in the stock market. From the simplicity of linear regression to the complex and robust nature of deep q-networks, each algorithm has offered their own unique strengths and limitations towards market analysis. 
	In order to capitalize on these strengths, it is recommended that further investigation be done on the implementation of hybrid or combination models to address the weaknesses of certain models. Aside from this, research on architecture optimization arising from this hybrid model must be done in order to effectively implement these new approaches to market analysis.

# References:
https://www.investopedia.com/terms/a/autoregressive-integrated-moving-average-arima.asp
https://www.tensorflow.org/agents/tutorials/0_intro_rl
https://www.investopedia.com/terms/m/movingaverage.asp#:~:text=The%20Bottom%20Line-,A%20moving%20average%20(MA)%20is%20a%20stock%20indicator%20commonly%20used,moving%20average%20indicates%20a%20downtrend.
https://medium.com/@anishnama20/understanding-lstm-architecture-pros-and-cons-and-implementation-3e0cca194094
