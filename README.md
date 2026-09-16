# Real-Time Weather Prediction Using Apache Kafka and Machine Learning

A real-time weather prediction system that uses Apache Kafka for streaming weather data and a machine learning regression model to predict average temperature.

## Project Overview

This project demonstrates how machine learning can be integrated with a real-time data streaming pipeline to process weather data and generate temperature predictions.

Historical weather data is read from a CSV file and published to a Kafka topic. The machine learning model consumes the incoming data, predicts the average temperature, and publishes the prediction to an output Kafka topic.

## Technologies Used

* **Python** — Data processing and machine learning
* **Apache Kafka** — Real-time data streaming
* **Scikit-learn** — Machine learning model
* **Pandas** — Data preprocessing
* **Joblib** — Model serialization
* **CSV** — Weather data source

## System Architecture

```text
Historical Weather Data (CSV)
             |
             v
      Python Producer
             |
             v
       Kafka Topic
      weather-input
             |
             v
    Machine Learning Model
       (Regression)
             |
             v
       Kafka Topic
      weather-output
             |
             v
    Predicted Temperature
```

## Features

* Real-time weather data streaming using Apache Kafka
* Machine learning-based temperature prediction
* Separate Kafka topics for input and output data
* Pre-trained model loading using Joblib
* Continuous processing of incoming weather data

## Machine Learning Model

The project uses a regression model to predict average temperature.

### Input Features

* Maximum Temperature
* Minimum Temperature
* Dew Point
* Humidity
* Wind Speed
* Pressure
* Total Precipitation

### Target Variable

`Avg Temperature`

The model is trained on historical weather data and saved as `weather_model` using Joblib. During real-time execution, the model loads the saved file and generates predictions from incoming weather records.

## Project Structure

```text
Real-Time-Weather-Prediction/
│
├── weatherdata.csv
├── weather_model
├── producer.py
├── consumer.py
├── requirements.txt
└── README.md
```

*Update the filenames above to match the actual files in your repository.*

## How to Run

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR-USERNAME/YOUR-REPOSITORY.git
cd YOUR-REPOSITORY
```

### 2. Install Dependencies

```bash
pip install -r requirements.txt
```

### 3. Start Apache Kafka

Start your local Kafka and Zookeeper services, or use a Kafka deployment that is already configured.

### 4. Create Kafka Topics

Create the input and output topics:

```bash
kafka-topics.sh --create \
  --topic weather-input \
  --bootstrap-server localhost:9092
```

```bash
kafka-topics.sh --create \
  --topic weather-output \
  --bootstrap-server localhost:9092
```

### 5. Run the Producer

The producer reads weather records from the CSV file and publishes them to the input Kafka topic.

```bash
python producer.py
```

### 6. Run the Consumer

The consumer reads incoming weather data, uses the trained regression model to predict average temperature, and publishes the prediction to the output topic.

```bash
python consumer.py
```

## Sample Input

```json
{
  "Max Temperature": 32.5,
  "Min Temperature": 24.1,
  "Dew Point": 20.3,
  "Humidity": 65,
  "Wind Speed": 12.4,
  "Pressure": 1012.5,
  "Total Precipitation": 0.0
}
```

## Sample Output

```json
{
  "Predicted Average Temperature": 28.6
}
```

*The sample values are illustrative. Replace them with actual output from your model.*

## Future Improvements

* Integrate live weather API data instead of CSV input
* Add Apache Spark Structured Streaming
* Deploy the model using Docker
* Build a dashboard for real-time weather predictions
* Experiment with advanced regression models

## Author

**Sarthak Chopra**

B.Tech Information Technology | AI & ML

