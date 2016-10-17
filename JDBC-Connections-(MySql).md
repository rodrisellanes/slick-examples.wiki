6.1.1 Properties Files for the useConfigs Option (Driver/Datasource Class Names, URL Syntax and Configuration Properties for Connector/J)

The name of the class that implements java.sql.Driver in MySQL Connector/J is com.mysql.cj.jdbc.Driver.
JDBC URL Format

The general format for a JDBC URL for connecting to a MySQL server is as follows, with items in square brackets ([ ]) being optional:

jdbc:mysql://[host1][:port1][,[host2][:port2]]...[/[database]] »
[?propertyName1=propertyValue1[&propertyName2=propertyValue2]...]

Here is a simple example for a connection URL:

jdbc:mysql://localhost:3306/sakila?profileSQL=true

Supply multiple hosts for a server failover setup (see Chapter 9, Multi-Host Connections for details):

# Connection URL for a server failover setup:
jdbc:mysql//primaryhost,secondaryhost1,secondaryhost2/test

There are specialized URL schemes for configuring Connector/J's multi-host functions like load balancing and replication; here are some examples (see Chapter 9, Multi-Host Connections for details):

# Connection URL for load balancing:
jdbc:mysql:loadbalance://localhost:3306,localhost:3310/sakila

# Connection URL for server replication:
jdbc:mysql:replication://master,slave1,slave2,slave3/test

**WEB: https://dev.mysql.com/doc/connector-j/6.0/en/connector-j-reference-configuration-properties.html**