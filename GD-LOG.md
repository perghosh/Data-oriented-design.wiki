## Log samples

*Get pointer to default logger*
```
#include "gd_log_logger.h"
auto* plogger = gd::log::get_s();
```

*Log sample using stream and concatenate*
```
   LOG_DEBUG("1" << "2" << "3" << "4" << "5" << "6" << "7" << "8" << "9" << "0"); //
   LOG_DEBUG("1" & "2" & "3" & "4" & "5" & "6" & "7" & "8" & "9" & "0");
```
