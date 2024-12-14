## Log samples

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
