- [ksqlDB](https://ksqldb.io/) is well worth checking out for developers looking to build streaming applications while taking advantage of their familiarity with relational databases.
- Oracle Database 19c introduces Kafka application compatibility with Oracle database, powered by TEQ 


## [Configuring Transactional Event Queues (TEQ) in Oracle Database](https://docs.oracle.com/en/database/oracle/oracle-database/21/adque/Kafka_cient_interface_TEQ.html#GUID-450E3352-08B7-4471-AA87-168B47782078)
- Create a database user.
- Grant the following user privileges.
    - `grant connect, resource to user.`
    - `grant execute on dbms_aq to user.`
    - `grant execute on dbms_aqadm to user.`
    - `grant execute on dbms_aqin to user.`
    - `grant execute on dbms_aqjms to user.`
    - `grant select_catalog_role to user.`
- Set the correct database configuration parameter to use TEQ.
    - `set streams_pool_size=400M`
- Set LOCAL_LISTENER database parameter
    - set LOCAL_LISTENER= (ADDRESS=(PROTOCOL=TCP)(HOST=<HOST NAME/ IP> )(PORT=<PORT NUMBER>))


