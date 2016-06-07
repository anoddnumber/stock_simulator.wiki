We want to get historical stock data of all the symbols that we support (NASDAQ symbols). We should have the data every 5 minutes for the current day, every half hour for the last 5 days, daily for the last month, daily for the last 3 months, daily for the last year, and every 7 days for the last 5 years (this is what google does). 

May be able to call yahoo or nasdaq but would have to reverse engineer the call if it's not public, or automate the download of the files and save the data locally (on the server as a txt file):
* http://finance.yahoo.com/q/hp?s=AMZN+Historical+Prices
* http://www.nasdaq.com/symbol/amzn/historical

This shows how to call yahoo to download stock info: http://stackoverflow.com/questions/754593/source-of-historical-stock-data