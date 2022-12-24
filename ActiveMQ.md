- ActiveMQ bootstrap based on existing configuration files
- persistent configured in `conf/activemq.xml`
    - [performance degrade]mysql: 
        1. data source configured in `<bean id="mysql-ds">`
        2. persistenceAdapter configured to  `#mysql-ds`
            ```
           <persistenceAdapter>
                           <jdbcPersistenceAdapter dataDirectory="${activemq.data}/mysql" dataSource="#mysql-ds"/>
           </persistenceAdapter>
            ```
    - [default] [KahaDB](https://activemq.apache.org/kahadb) 
    - [deprecated] leveldb 
- queue auto-cleanup: https://www.cnblogs.com/joylee/p/9583127.html

# Connect
- default credential: admin:admin
- protocol: [STOMP](https://activemq.apache.org/stomp.html)
# Cloud Host provider
- GCP
    - [Container](https://console.cloud.google.com/marketplace/product/google/activemq5)
    - [GKE](https://console.cloud.google.com/marketplace/product/google/activemq)
    - [ActiveMQ Certified by Bitnami](https://console.cloud.google.com/marketplace/product/google/activemq)
- AWS
    - Amazon MQ
