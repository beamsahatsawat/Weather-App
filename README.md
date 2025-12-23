# Weather App

A simple PHP web application that fetches and displays current weather information for New York City.

## Features

- Fetches real-time weather data from a remote API
- Displays temperature in both Celsius and Fahrenheit
- Shows weather type with corresponding icons and background images
- Supports different weather conditions: sunny, cloudy, snowy, stormy
- Clean, responsive UI with CSS styling

## Requirements

- PHP 8.0 or higher
- Web server (Apache, Nginx) or PHP's built-in development server

## Installation

1. Clone or download this repository
2. Ensure PHP is installed on your system
3. Navigate to the project directory

## Usage

### Using PHP Built-in Server

Run the following command in the project root:

```bash
php -S localhost:8000
```

Then open `http://localhost:8000` in your web browser.

### Using Apache/Nginx

Place the project files in your web server's document root and access via your server's URL.

## Project Structure

- `index.php` - Main entry point
- `src/Weather/` - Weather fetching classes
  - `WeatherFetcherInterface.php` - Interface for weather fetchers
  - `RemoteWeatherFetcher.php` - Fetches data from remote API
  - `FakeWeatherFetcher.php` - Returns fake weather data
  - `RandomWeatherFetcher.php` - Returns random weather data
  - `WeatherInfo.php` - Data object for weather information
- `views/` - HTML templates
- `styles/` - CSS stylesheets
- `images/` - Weather icons and backgrounds
- `inc/` - Include files (autoload, functions)

## Weather Fetchers

The application includes multiple weather fetcher implementations:

- **RemoteWeatherFetcher**: Fetches real weather data from an external API
- **FakeWeatherFetcher**: Returns static fake data for testing
- **RandomWeatherFetcher**: Generates random weather data

You can switch between fetchers in `index.php` by changing the `$fetcher` instantiation.

## Contributing

Feel free to submit issues and pull requests.

## License

This project is open source. See individual files for licensing information.