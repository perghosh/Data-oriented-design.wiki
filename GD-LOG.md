## Log samples

Sample code on how to use logging in [GD code](https://github.com/perghosh/Data-oriented-design/blob/main/external/gd/gd_log_logger.h) code

*Get pointer to default logger*
```.cpp
#include "gd_log_logger.h"
auto* plogger = gd::log::get_s();
```
_______
*Log sample using stream and concatenate*
```.cpp
LOG_DEBUG("1" << "2" << "3" << "4" << "5" << "6" << "7" << "8" << "9" << "0");
LOG_DEBUG("1" & "2" & "3" & "4" & "5" & "6" & "7" & "8" & "9" & "0");
LOG_NONE("1" & "2" & "3" & "4" & "5" << "6" << "7" << "8" << "9" << "0");
```
_____
*CSV logger with time values on*
```.cpp
#define GD_LOG_SIMPLE
#include "gd/gd_log_logger.h"
#include "gd/gd_log_logger_define.h"
#include "gd/gd_log_logger_printer.h"
#include "gd/gd_log_logger_printer2.h"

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
| severity | description | counter | from start | from previous | time text |
|---|---|---|---|---|---|
| DEBUG | DEBUG | 0 | 78 | 78 | 00s:00ms:078us |
| INFORMATION | INFORMATION | 1 | 190 | 112 | 00s:00ms:190us |
| NONE | Number =  1000 | 2 | 226 | 35 | 00s:00ms:226us |
| NONE | Number =  2000 | 3 | 253 | 27 | 00s:00ms:253us |
| NONE | Number =  3000 | 4 | 278 | 24 | 00s:00ms:278us |
| NONE | Number =  4000 | 5 | 302 | 24 | 00s:00ms:302us |
| NONE | Number =  5000 | 6 | 327 | 24 | 00s:00ms:327us |
| NONE | Number =  6000 | 7 | 351 | 24 | 00s:00ms:351us |
| NONE | Number =  7000 | 8 | 375 | 24 | 00s:00ms:375us |
| DEBUG | LOG_DEBUG with time | 9 | 396 | 21 | 00s:00ms:396us |
| DEBUG | LOG_DEBUG one seconds later | 10 | 1015490 | 1015093 | 01s:15ms:490us |

_____
*Control what log messages are printed using tags*

```cpp
#define GD_LOG_SIMPLE
#include "gd/gd_log_logger.h"
#include "gd/gd_log_logger_define.h"
#include "gd/gd_log_logger_printer.h"
#include "gd/gd_log_logger_printer2.h"

TEST_CASE( "[logging] hashtag logging", "[logging]" ) {
   gd::log::logger<0>* plogger = gd::log::get_s();
   plogger->clear();
   plogger->append( std::make_unique<gd::log::printer_console>( std::string_view( "CONSOLE" ) ));

   std::vector<std::string> vectorTag = { "one", "two", "three", "four", "five", "six", "seven", "eight" };

   LOG_VERBOSE_RAW( gd::log::ascii().line( "=\n", 100 ) << "Print log message for added tag");
   for( auto it : vectorTag )
   {
      plogger->tag_add( it );
      LOG_DEBUG2( gd::log::tag("one"), "Print 1!");
      LOG_DEBUG2( gd::log::tag("two"), "Print 2!");
      LOG_DEBUG2( gd::log::tag("three"), "Print 3!");
      LOG_DEBUG2( gd::log::tag("four"), "Print 4!");
      LOG_DEBUG2( gd::log::tag("five"), "Print 5!");
      LOG_DEBUG2( gd::log::tag("six"), "Print 6!");
      LOG_DEBUG2( gd::log::tag("seven"), "Print 7!");
      LOG_DEBUG2( gd::log::tag("eight"), "Print 8!");
      plogger->tag_erase( it );
   }
   
   auto vectorTag3 = vectorTag | std::views::take(3);
   LOG_VERBOSE_RAW( gd::log::ascii().line( "=\n", 100 ) << "Print log messages for tags added, prints 6 messages");
   for( auto it : vectorTag3 )
   {
      plogger->tag_add( it );
      LOG_DEBUG2( gd::log::tag("one"), "Print 1!");
      LOG_DEBUG2( gd::log::tag("two"), "Print 2!");
      LOG_DEBUG2( gd::log::tag("three"), "Print 3!");
   }
}
```

