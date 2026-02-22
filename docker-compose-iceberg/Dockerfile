FROM apache/iceberg-rest-fixture:1.10.1
USER root
RUN curl -L -o /usr/lib/iceberg-rest/postgresql.jar \
    https://jdbc.postgresql.org/download/postgresql-42.7.8.jar \
 && chown iceberg:iceberg /usr/lib/iceberg-rest/postgresql.jar
USER iceberg:iceberg
CMD ["java", "-cp", "iceberg-rest-adapter.jar:postgresql.jar", "org.apache.iceberg.rest.RESTCatalogServer"]