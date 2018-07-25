Welcome to the DataDownload wiki!

Downloading data has 2 parts. The first requires the user to run the code in Bloomberg_futures_data_pull.R. That code loads 2 variables:

     tickers
     fut_data

These variables are arrays that are aligned in that tickers[1] is the contract name for fut_dat[1], and so on.

Part 2 will pull options data for the futures retrieved in part 1. To do that, call:

     pullOptionData(tickers, fut_data, lb=125, decimals=0, updn=15, stp=1, uppderbnd=1000, lowerbnd=10)

This function will retrieve options prices for all symbols listed in tickers and save them in files named for the futures symbol, ie CLF17.RData. The function above relies on a lower level function 'getOptionTicker' so that needs to be loaded too.

The pullOptionData function works as follows: It takes the futures symbol, finds the last date and then looks back 'lb' days (default 125 calendar days). The function takes the price on that day and uses it for the ATM. It then looks 'updn' strikes up and 'updn' strikes down from that mid price. These strike prices are calculated in increments of 'stp'. Any resulting strikes that are greater than 'upperbnd' or less than 'lowerbnd' are removed.

Of note, the files are saved in the same location as the working directory -- calling getwd() will tell the user what that current directory is. This directory can be changed through the setwd function.