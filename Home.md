# Installation
[![Installation](https://img.youtube.com/vi/uKDywEUMUV8/0.jpg)](http://youtu.be/uKDywEUMUV8)

# Jobs
## Refresh
Overview
Refreshing data in Greenplum is very simple with Outsourcer.

Outsourcer sources the DDL from the source database, converts it to Greenplum syntax, and then creates the target schema and table for you.  Next, the data is loaded and the table is analyzed.  Everything is automated for you!

You don’t have to convert DDL, extract files, clean-up bad data, transfer the files, create YML files, etc to get your data into Greenplum!  Outsourcer does it all!

## Append
Overview
Appending new data in Greenplum is very simple with Outsourcer.

Outsourcer takes the Refresh concept once step further by keeping tables up to date by identifying only the new data found in the source system to be inserted into Greenplum.  This was designed with tables in mind that never have DELETE or UPDATE statements executed against it.  A good example of this is a log table.

You don’t have to convert DDL, extract files, clean-up bad data, transfer the files, create YML files, etc to get your data into Greenplum!  Outsourcer does it all!

## Replication
Overview
Replicating data to Greenplum is very simple with Outsourcer.

A challenge in many organizations is keeping a data warehouse or analytics platform up to date with Production data.  Refreshing terabytes worth of data on a daily basis is time consuming and puts a huge burden on source systems.

[![Installation](https://img.youtube.com/vi/zhd3xGdnTCE/0.jpg)](http://youtu.be/zhd3xGdnTCE)

## Transformation
Overview
Transforming data in Greenplum is very simple with Outsourcer.

Outsourcer allows you to specify any valid SQL statement to be executed in Greenplum in a job.  You can schedule these jobs just like loading data and you will be able to manage everything from Outsourcer.

## DDL
Overview
Do you need to convert the Oracle and/or SQL Server DDL to Greenplum syntax and then use gpfdist instead of Outsourcer to load the data? Outsourcer has the solution to just create the tables for you.

Outsourcer sources the DDL from the source database, converts it to Greenplum syntax, and then creates the target schema and table for you.  That is it and it is fast!

# Scheduling
Scheduling is including starting with Outsourcer 4.0!

Just define the schedule when to execute and let Outsourcer keep your data up to date in Greenplum.

# Queue
## Overview
Outsourcer has built-in job queueing and dynamic job throttling.  By default, there are four concurrent jobs that can be executed at once.  Jobs are left in a “queued” state until an available slot in the queue is available.

## How to use the Queue
Job details (the source and target mapping or transformation SQL) are stored in your os.job table.  When you want to execute one of these jobs, you simply insert the job details into the os.queue table.

## Error Handling
If there is an error found while processing, the Queue will capture the error raised from your source SQL Server or Oracle system as well as from Greenplum.

## Max Jobs
The maximum number of jobs is dynamic and configurable by updating a table inside Greenplum.  This means it is easy to optimize the workload for your environment by configuring the maximum number of jobs that can execute at once.  Look at the os.variables table for the ‘max_jobs’ name.  Update the value to dynamically change the maximum number of concurrent jobs.