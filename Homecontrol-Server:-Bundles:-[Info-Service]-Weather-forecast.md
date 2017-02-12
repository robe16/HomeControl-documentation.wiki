# Overview
-- coming soon --


# Data structure

Weather forecast information is used in a set data structure within the HomeControl-server and is shared to the requesting clients in the same structure. The python module(s) for retrieving forecast data from online sources convert the incoming data to suit the required specification.

Example data structure for weather forecast is shown below:

    {
        "units": {
            "3hourly": {
                "wind_speed": "mph",
                "uv_index": "",
                "wind_gust": "mph",
                "temp": "℃",
                "weather_type": "",
                "wind_direction": "compass",
                "visibility": "",
                "humidity": "%",
                "temp_feels": "℃",
                "precipitation_prob": "%"
            },
            "daily": {
                "wind_speed": "mph",
                "uv_index": "",
                "wind_gust": "mph",
                "temp": "℃",
                "weather_type": "",
                "wind_direction": "compass",
                "visibility": "",
                "humidity": "%",
                "temp_feels": "℃",
                "precipitation_prob": "%"
            }
        },
        "location": {
                "elevation": "54.0",
                "name": "Brighouse",
                "region": "yh",
                "longitude": "-1.781",
                "latitude": "53.6995",
                "unitaryAuthArea": "West Yorkshire"
        },
        "days": {
            "0": {
                "date": "2017-02-10",
                "3hourly": {
                    "0": {
                        "wind_speed": "9",
                        "uv_index": "-",
                        "wind_gust": "18",
                        "temp": "2",
                        "weather_type": "8",
                        "wind_direction": "NNE",
                        "visibility": "Good",
                        "humidity": "79",
                        "temp_feels": "-2",
                        "time": "00:00",
                        "precipitation_prob": "8"
                    },
                    "1": {...},
                    "2": {...},
                    "3": {...},
                    "4": {...},
                    "5": {...},
                    "6": {...},
                    "7": {...}
                },
                "nighttime": {
                    "wind_speed": "9",
                    "uv_index": "-",
                    "wind_gust": "20",
                    "temp": "0",
                    "weather_type": "18",
                    "wind_direction": "NNE",
                    "visibility": "Very good",
                    "humidity": "84",
                    "temp_feels": "-3",
                    "precipitation_prob": "57"
                },
                "daytime": {
                    "wind_speed": "9",
                    "uv_index": "Low",
                    "wind_gust": "16",
                    "temp": "3",
                    "weather_type": "7",
                    "wind_direction": "NE",
                    "visibility": "Good",
                    "humidity": "77",
                    "temp_feels": "0",
                    "precipitation_prob": "47"
                },
                "sunRiseSet": {
                    "sunrise": "2017-02-10 07:30:32",
                    "sunset": "2017-02-10 17:12:05"
                }
            },
            "1": {...},
            "2": {...},
            "3": {...},
            "4": {...}
        }
    }


# Data Sources

The following data sources are used to retrieve the necessary information:

* Met Office: http://www.metoffice.gov.uk/datapoint
* Sunset-Sunrise: http://sunrise-sunset.org/api