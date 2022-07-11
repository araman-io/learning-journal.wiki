**Day 1: 26 May 2022**
Started on apache sparks. Signed up on databricks community edition and played around with samples for reading csv/json data and using DataFrame

**Day 2: 27 May 2022**
Explored DataFrame and DataSets further. DataSets are typesafe versions of DataFrames and provide support for operators like avg(), min(), max() etc. Will look out for some more examples to play with before moving to streaming datasets

**Day 3 : 28 May 22**
Bought a udemy course to work on some more realistic examples of [[Apache Spark]]
Installed spark ecosystem on the local environmentt. 
having python3 and java on the wsl made it as easy as unzipping the distro

**Day 4 : 30 May 22**
More hands on examples with RDD. Also learning / playing with python the side
Managed to get Visual Studio Code + wsl + spark eco system work together so has made writing code a little more simpler

**Day 5: 31 May 22**
Finally got around to using DataFrame on pyspark. Made a lot of sense. Enjoying. There is something to be said about the simplicity of SQL. Everyone likes to emulate a kind of SQL for their data stores and data compute platforms. 

**Day 6: 5 June 22**
Took a short break for the queens jubilee weekend. More hands on practice with pyspark dataframe apis

**Day 7: 9 June 22**
Need to be consistent and avoid null days in between. Today scanned through the apache storm literature and code samples. Will play with it in  the coming days.. 


# Reset 1
** Day 1: Dived into the fundamentals of apache kafka via https://developer.confluent.io. Tomorrow to some hands on coding as well. 

** 22/Jun/22: Dived a little deeper into ksqldb. Fascinating to see stream processing has been simplified to streams and tables. A stream represents the inflight events on a topic and the table represents a snapshot of a computation. 
Stream as Table
A stream can be considered a changelog of a table, as the aggregation of a stream of updates over time yields a table.

Table as Stream
A table can be considered a snapshot, at a point in time, of the latest value for each key in a stream (a stream’s data records are key-value pairs). The observation of changes to a table over time yields a stream.

** 23 June: played with code and wrote a trivial producer. Getting to learn some of the new features which java has introduced since the last time I heavily used it

** 24 June: wrote some more producer code with call backs using string serializer and avro serializer. Read about the schemaregistry and how it can be used to maintain backward compatability for the events flowing through various topics. The concept of 'subjects' in a schema registry is still confusing and not entirely sure if it is needed. 

** 27 June: started looking at the kafka streams examples. Built and deployed a topology to count words. However the application is refusing to run since it cant satisfy some dependencies on rocksdb

** 28 June: 2nd day in a row and stuck with the issue of unsatisifiedlinkdependency with rocksdb.

** 4 July: read about SLO / SLI / Error budget / burn rate https://medium.com/expedia-group-tech/error-budget-policy-adoption-at-expedia-group-7d80d41c4a8b

** 5 July: the kafka streaming code finally worked. Well it was working all along. With some help from Vithun, we suspect that the console and web ui didnt have appropriate serdes hints to display the count figures. They were consistently appearing in the .peek() though. Also refreshed SRE concepts like SLO, SLA, error budgets. Found this underrated video https://www.youtube.com/watch?v=n4Wf14e2jxQ

** 6 July: Investigated openid tracing

** 10 July: revisted cassandra columnar datastores. 

** 11 july: more investigation into the cassandara datastores. This is one data store which has prioritized a query lead desgin approach. Fascinating. Spoke to the SSIB team about their design choices and got a better understanding. No real reason apart from the fact that this was the only provisioned data store. Will play a bit more with the cql queries before going back to other topics


More topics
* materialized views in cassanra
* cassandra data types
* cassandra schema evolution tools
* complete investigation on opentelemetry
* flux cd
