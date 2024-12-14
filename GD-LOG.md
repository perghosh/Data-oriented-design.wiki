## Log samples

Sample code on how to use logging in `gd` code

*Get pointer to default logger*
```.cpp
#include "gd_log_logger.h"
auto* plogger = gd::log::get_s();
```

*Log sample using stream and concatenate*
```.cpp
LOG_DEBUG("1" << "2" << "3" << "4" << "5" << "6" << "7" << "8" << "9" << "0");
LOG_DEBUG("1" & "2" & "3" & "4" & "5" & "6" & "7" & "8" & "9" & "0");
LOG_NONE("1" & "2" & "3" & "4" & "5" << "6" << "7" << "8" << "9" << "0");
```

*CSV logger with time values on*
```.cpp
TEST_CASE( "[logging] cvs logger", "[logging]" ) {
   gd::log::logger<0>* plogger = gd::log::get_s();

   // Generate file name for csv output
   std::string stringFilePath = "some file name to write to.csv";

   // add csv logger
   plogger->append( std::make_unique<gd::log::printer_csvfile>( std::string_view( "CSV" ), stringFilePath ));
   gd::log::printer_csvfile* pprinter = (gd::log::printer_csvfile*)plogger->get( "CSV" );
   pprinter->set_flags( printer_csvfile::flags_s("+benchmark +benchmark-text") ); // turn on benchmark

   // Print som log messages
   LOG_DEBUG("DEBUG");
   LOG_INFORMATION("INFORMATION");

   std::vector<int> vectorInteger = {1000, 2000, 3000, 4000, 5000, 6000, 7000};
   for( auto it : vectorInteger ) { LOG_NONE( "Number =" << it ); }

   LOG_DEBUG("LOG_DEBUG with time");
   std::this_thread::sleep_for(std::chrono::seconds(1));
   LOG_DEBUG("LOG_DEBUG one seconds later");
}
```
*output*
|severity   |description                                                                                             |counter|from start|from previous|time text           |
|-----------|--------------------------------------------------------------------------------------------------------|-------|----------|-------------|--------------------|
|DEBUG      |C:\dev\home\DOD\target\DOD\playground\PLAY_logger.cpp CATCH2_INTERNAL_TEST_4 DEBUG                      |0      |121       |121          |00s:00ms:121us      |
|INFORMATION|C:\dev\home\DOD\target\DOD\playground\PLAY_logger.cpp CATCH2_INTERNAL_TEST_4 INFORMATION                |1      |268       |146          |00s:00ms:268us      |
|NONE       |C:\dev\home\DOD\target\DOD\playground\PLAY_logger.cpp CATCH2_INTERNAL_TEST_4 Number =  1000             |2      |318       |50           |00s:00ms:318us      |
|NONE       |C:\dev\home\DOD\target\DOD\playground\PLAY_logger.cpp CATCH2_INTERNAL_TEST_4 Number =  2000             |3      |354       |36           |00s:00ms:354us      |
|NONE       |C:\dev\home\DOD\target\DOD\playground\PLAY_logger.cpp CATCH2_INTERNAL_TEST_4 Number =  3000             |4      |384       |30           |00s:00ms:384us      |
|NONE       |C:\dev\home\DOD\target\DOD\playground\PLAY_logger.cpp CATCH2_INTERNAL_TEST_4 Number =  4000             |5      |6671      |6286         |00s:06ms:6671us     |
|NONE       |C:\dev\home\DOD\target\DOD\playground\PLAY_logger.cpp CATCH2_INTERNAL_TEST_4 Number =  5000             |6      |6738      |67           |00s:06ms:6738us     |
|NONE       |C:\dev\home\DOD\target\DOD\playground\PLAY_logger.cpp CATCH2_INTERNAL_TEST_4 Number =  6000             |7      |6765      |27           |00s:06ms:6765us     |
|NONE       |C:\dev\home\DOD\target\DOD\playground\PLAY_logger.cpp CATCH2_INTERNAL_TEST_4 Number =  7000             |8      |6790      |24           |00s:06ms:6790us     |
|DEBUG      |C:\dev\home\DOD\target\DOD\playground\PLAY_logger.cpp CATCH2_INTERNAL_TEST_4 LOG_DEBUG with time        |9      |6811      |21           |00s:06ms:6811us     |
|DEBUG      |C:\dev\home\DOD\target\DOD\playground\PLAY_logger.cpp CATCH2_INTERNAL_TEST_4 LOG_DEBUG one seconds later|10     |1009349   |1002538      |01s:1009ms:1009349us|

