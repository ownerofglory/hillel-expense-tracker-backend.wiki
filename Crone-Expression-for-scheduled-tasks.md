# CRON Expressions for Scheduled Tasks  
This page provides details about the CRON expressions used in the project for scheduling tasks.

* Weekly Task   
CRON Expression: 0 0 * * Mon  
Description: Executes at 12:00 AM every Monday.  
* Monthly Task  
CRON Expression: 0 0 1 * *  
Description: Executes at 12:00 AM on the first day of every month.
* Yearly Task  
CRON Expression: 0 0 0 1 1 *  
Description: Executes at 12:00 AM on January 1st every year.

For more details about CRON syntax, refer to [CRON documentation](https://www.baeldung.com/cron-expressions).