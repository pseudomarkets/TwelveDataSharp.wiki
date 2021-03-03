Background
==========
TwelveDataSharp is currently aimed at supporting Twelve Data's time series and technical indicator endpoints, with new endpoints being added over time. In addition to fetching data from supported endpoints, TwelveDataSharp also features mapping logic to convert response data into more applicable data formats (i.e converting a stock price that was originally a string into a double).

Response Codes and Status Messages
==================================
All TwelveDataSharp methods return response codes and status messages to indicate if data was fetched successfully.

## ResponseStatus
Field: ```Enums.TwelveDataClientResponseStatus ResponseStatus```

```Enums.TwelveDataClientResponseStatus.Ok``` - Response from Twelve Data API was successful

```Enums.TwelveDataClientResponseStatus.TwelveDataApiError``` - An API error from Twelve Data, relating to an invalid symbol, bad API key, or reaching your rate limit

```Enums.TwelveDataClientResponseStatus.TwelveDataSharpError``` - An internal error within the TwelveDataSharp library, with the exact exception captured in the ```ResponseMessage``` field.

## ResponseMessage
Field: ```string ResponseMessage```

```"RESPONSE_OK"``` - Response from Twelve Data API was successful

```"Invalid symbol or API key"``` - An API error occurred, likely related to an invalid symbol or API key

```Exception stack trace``` - An exception stack trace associated with a TwelveDataSharp internal error

Real-time Price
==============
```csharp
Task<TwelveDataPrice> GetRealTimePriceAsync(string symbol) 
```
API reference: https://twelvedata.com/docs#real-time-price

## Input
```symbol``` - A valid symbol for an NYSE or NASDAQ listed equity (ex: AAPL, TSLA, FB)

## Output
```TwelveDataPrice```

Fields:

```double Price``` - Current price of the specified security

## Usage
```csharp
var response = await twelveDataClient.GetRealTimePriceAsync("AAPL");
```