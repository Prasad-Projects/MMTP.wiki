### Plan of Work ###

####22.01.2015####
1. Create a table of travel information for **nearby stations**. The table can be in the following format.   
  station1,station2,distance(km),travel time by bus/car/walk in 3 columns  
  The list of train stations is available in sql format at: https://github.com/prasadtalasila/MMTP/blob/master/Main/Database/train_dump_data/trainInfo.sql. The information is in the table named **StationInfo**  
   The names of airports are available in: https://github.com/prasadtalasila/MMTP/blob/master/Database/airline.sql. The information is in columns _src_ and _dst_.   
   The names of bus stops are available in:   
   https://github.com/prasadtalasila/MMTP/blob/master/Database/buses[1-5].sql. The information is in columns _src\_name_ and _dest\_name_. 
  the existing code base can be branched into 'development'. The data file in csv format and JS code can be committed to extras/
2. Complete the frontend of web application   
3. Convert t-CSA algorithm to multi-criterion version (not to be done by Sushrut)   
4. Convert the London MTA GTFS data into CSA compatible input format   
5. Scraping for relevant data of trains delay information and railway track information   
6. Setup running instance on a machine in A-200 lab.(not to be done by Sushrut)   
