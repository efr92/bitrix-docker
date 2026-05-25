ARG DB_VERSION
ARG DB_TYPE=mariadb
FROM ${DB_TYPE}:${DB_VERSION}

ARG INNODB_FLUSH_METHOD=O_DIRECT
ARG DB_TYPE=mariadb

RUN if [ "$DB_TYPE" = "mariadb" ]; then \
        apt-get update && apt-get install -y wget && apt-get clean; \
    elif [ "$DB_TYPE" = "mysql" ]; then \
        microdnf install -y wget && microdnf clean all; \
    else \
        echo "Unsupported DB_TYPE: $DB_TYPE"; exit 1; \
    fi && \
    wget http://mysqltuner.pl/ -O mysqltuner.pl && \
    wget https://raw.githubusercontent.com/major/MySQLTuner-perl/master/basic_passwords.txt -O basic_passwords.txt && \
    wget https://raw.githubusercontent.com/major/MySQLTuner-perl/master/vulnerabilities.csv -O vulnerabilities.csv

CMD ["mysqld", "--innodb-use-native-aio=0"]

EXPOSE 3306
