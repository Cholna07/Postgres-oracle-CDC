
FROM confluentinc/cp-kafka-connect:8.1.1

# Install Debezium PostgreSQL Source Connector
RUN confluent-hub install --no-prompt \
    debezium/debezium-connector-postgresql:3.1.2

# Install Confluent JDBC Sink Connector
RUN confluent-hub install --no-prompt \
    confluentinc/kafka-connect-jdbc:10.8.4

# Install Oracle JDBC Driver
RUN curl -fL \
    https://repo1.maven.org/maven2/com/oracle/database/jdbc/ojdbc11/23.6.0.24.10/ojdbc11-23.6.0.24.10.jar \
    -o /tmp/ojdbc11.jar \
    && cp /tmp/ojdbc11.jar \
    /usr/share/confluent-hub-components/confluentinc-kafka-connect-jdbc/lib/ \
    && rm /tmp/ojdbc11.jar
