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

   // Print some log messages
   LOG_DEBUG_RAW("DEBUG");
   LOG_INFORMATION_RAW("INFORMATION");

   std::vector<int> vectorInteger = {1000, 2000, 3000, 4000, 5000, 6000, 7000};
   for( auto it : vectorInteger ) { LOG_NONE_RAW( "Number =" << it ); }

   LOG_DEBUG_RAW("LOG_DEBUG with time");
   std::this_thread::sleep_for(std::chrono::seconds(1));
   LOG_DEBUG_RAW("LOG_DEBUG one seconds later");
}
```
*output*
|severity   |description                                                                                             |counter|from start|from previous|time text           |
|-----------|--------------------------------------------------------------------------------------------------------|-------|----------|-------------|--------------------|
|DEBUG      |DEBUG                                                                                                   |0      |80        |80           |00s:00ms:080us      |
|INFORMATION|INFORMATION                                                                                             |1      |200       |120          |00s:00ms:200us      |
|NONE       |Number =  1000                                                                                          |2      |236       |35           |00s:00ms:236us      |
|NONE       |Number =  2000                                                                                          |3      |264       |28           |00s:00ms:264us      |
|NONE       |Number =  3000                                                                                          |4      |289       |24           |00s:00ms:289us      |
|NONE       |Number =  4000                                                                                          |5      |313       |24           |00s:00ms:313us      |
|NONE       |Number =  5000                                                                                          |6      |338       |24           |00s:00ms:338us      |
|NONE       |Number =  6000                                                                                          |7      |362       |24           |00s:00ms:362us      |
|NONE       |Number =  7000                                                                                          |8      |385       |23           |00s:00ms:385us      |
|DEBUG      |LOG_DEBUG with time                                                                                     |9      |407       |21           |00s:00ms:407us      |
|DEBUG      |LOG_DEBUG one seconds later                                                                             |10     |1011163   |1010756      |01s:1011ms:1011163us|


