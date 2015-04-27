1. Pre processing of Airlines data with flight cost missing because of dynamic pricing
2. Pre processing of Railways data with multiple stations as source cities and destination cities 
3. Integration of Airline option and Railway option in the same view as Bus because of the non linearity in the the former two 
4. Import of railway data because of the way data has been manipulated, it has more than 300K tuples. Importing all of it together is not possible on phpMyAdmin because of php time out hence sql split was used to split the data in very small files and import one by one in phpMyAdmin