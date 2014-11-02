This guide describes how to choose best database software.

Ilves is using JPA and Liquibase for database access and schema updates. Both support multiple database types. Ilves has been currently tested with HSQL and PostgreSQL.

The recommended database to use in production is PostgreSQL. HSQL and PostgreSQL are used in the daily development and testing of Ilves.

It is possible to make Ilves work with other as well databases but you probably need to fork the project and update the liquibase install files to work with your database choice.