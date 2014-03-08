This guide describes how to extend the Site Kit database and retain compatibility with future versions of Site Kit.

Define your custom master change log master file to your `site-ext.properties`.

```
liquibase-change-log = database/sitekit/db.changelog-master.xml
```

Include the sitekit master change log to your master change log:

```
<?xml version="1.0" encoding="UTF-8" standalone="no"?>
<databaseChangeLog xmlns="http://www.liquibase.org/xml/ns/dbchangelog" 
                   xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" 
                   xsi:schemaLocation="http://www.liquibase.org/xml/ns/dbchangelog 
                   http://www.liquibase.org/xml/ns/dbchangelog/dbchangelog-3.0.xsd">
    <include file="database/sitekit/db.changelog-master.xml"/>
    <include file="database/custom/db.changelog-1.0.xml"/>
    <include file="database/custom/db.changelog-1.1.xml"/>
</databaseChangeLog>
```

Write your custom database change logs to add your schema changes.

Avoid modifying directly tables created by Site Kit. Aim to write extension tables and separate JPA objects if you need to add custom data to the  domain objects already present in Site Kit database model. 