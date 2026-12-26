---
author: Antoine Rey
categories:
  - spring
date: "2012-06-26T18:49:09+00:00"
summary: |-
  When you use **[Spring Batch](http://static.springsource.org/spring-batch/ "Spring Batch project home page")** for batch processing,
  you can choose **a `JobRepository` implementation** that is either **in-memory** or **persistent**. The advantage of the latter is threefold:

  1. Keeping a **history of the different executions** of your job instances.
  2. Being able to **follow the progress of your batch in real time** through, for example,
     the excellent [Spring Batch Admin](http://static.springsource.org/spring-batch-admin/ "Spring Batch Admin project home page").
  3. Having the possibility to **restart a batch** from where it stopped on an error.

  The price to pay for a persistent JobRepository is that the batch has to rely on a relational **database**.
  The schema Spring Batch relies on is made up of **6 tables**. Their physical data model is available in
  [appendix B. Meta-Data Schema](http://static.springsource.org/spring-batch/reference/html/metaDataSchema.html "Appendix B. Spring Batch Meta-Data Schema")
  of the [Spring Batch reference manual](http://static.springsource.org/spring-batch/reference/html/ "Spring Batch reference manual in HTML format").
  As SpringSource does things well, the DDL scripts for various solutions on the market (e.g. MySQL, Oracle, DB2, SQL Server, Postgres, H2 ...)
  are available in the org.springframework.batch.core package of the spring-batch-core-xxx.jar JAR.<br>A database also means database **sizing**.
  The **required disk space** then **depends** on the estimated **number of executions**, the **nature of the persisted contextual information**
  and the **retention period** of the data. This exercise makes perfect sense when a database instance is dedicated to the Spring Batch schema.
  By making a few assumptions (e.g. on the failure rate) and measuring the volume used over several batch executions,
  it is possible to predict quite accurately the space taken up by the data.

  Unless you have infinite resources or just one yearly batch, it is common to set a retention period for the history.
  First option: ask the operations team to regularly run a SQL purge script. Second option: **use Spring Batch to purge its own data**!!
tags:
  - spring-batch
  - spring-framework
  - sql
title: Spring Batch cleans up after itself
# No leading slash: Hugo then adds the /en/ prefix. With a leading slash, a URL shared with the French page would overwrite it.
url: 2012/06/spring-batch-cleans-up-after-itself/

---
When you use **[Spring Batch](http://static.springsource.org/spring-batch/ "Spring Batch project home page")** for batch processing,
you can choose **a `JobRepository` implementation** that is either **in-memory** or **persistent**. The advantage of the latter is threefold:

1. Keeping a **history of the different executions** of your job instances.
1. Being able to **follow the progress of your batch in real time** through, for example,
   the excellent [Spring Batch Admin](http://static.springsource.org/spring-batch-admin/ "Spring Batch Admin project home page").
1. Having the possibility to **restart a batch** from where it stopped on an error.

The price to pay for a persistent JobRepository is that the batch has to rely on a relational **database**.
The schema Spring Batch relies on is made up of **6 tables**. Their physical data model is available in
[appendix B. Meta-Data Schema](http://static.springsource.org/spring-batch/reference/html/metaDataSchema.html "Appendix B. Spring Batch Meta-Data Schema")
of the [Spring Batch reference manual](http://static.springsource.org/spring-batch/reference/html/ "Spring Batch reference manual in HTML format").
As SpringSource does things well, the DDL scripts for various solutions on the market (e.g. MySQL, Oracle, DB2, SQL Server, Postgres, H2 ...)
are available in the org.springframework.batch.core package of the spring-batch-core-xxx.jar JAR.  
A database also means database **sizing**.
The **required disk space** then **depends** on the estimated **number of executions**, the **nature of the persisted contextual information**
and the **retention period** of the data. This exercise makes perfect sense when a database instance is dedicated to the Spring Batch schema.
By making a few assumptions (e.g. on the failure rate) and measuring the volume used over several batch executions,
it is possible to predict quite accurately the space taken up by the data.

Unless you have infinite resources or just one yearly batch, it is common to set a retention period for the history.
First option: ask the operations team to regularly run a SQL purge script. Second option: **use Spring Batch to purge its own data**!!

## A Tasklet to purge the data

Out of the box, Spring Batch does not offer this feature. And on the SpringSource Jira, I did not find any enhancement requests along these lines.
In ticket [BATCH-1747](https://github.com/spring-projects/spring-batch/issues/1844), Lucas Ward, a Spring Batch committer,
invites those interested to use SQL delete queries after disabling the integrity constraints.

Based on this observation, I set about writing a **tasklet** **that keeps only the last N months of Spring Batch history**.
It can surely be improved, but here is the result:

```java
public class RemoveSpringBatchHistoryTasklet implements Tasklet, InitializingBean {

    /**
     * SQL statements removing step and job executions compared to a given date.
     */
    private static final String  SQL_DELETE_BATCH_STEP_EXECUTION_CONTEXT = "DELETE FROM %PREFIX%STEP_EXECUTION_CONTEXT WHERE STEP_EXECUTION_ID IN (SELECT STEP_EXECUTION_ID FROM %PREFIX%STEP_EXECUTION WHERE JOB_EXECUTION_ID IN (SELECT JOB_EXECUTION_ID FROM  %PREFIX%JOB_EXECUTION where CREATE_TIME < ?))";
    private static final String  SQL_DELETE_BATCH_STEP_EXECUTION         = "DELETE FROM %PREFIX%STEP_EXECUTION WHERE JOB_EXECUTION_ID IN (SELECT JOB_EXECUTION_ID FROM %PREFIX%JOB_EXECUTION where CREATE_TIME < ?)";
    private static final String  SQL_DELETE_BATCH_JOB_EXECUTION_CONTEXT  = "DELETE FROM %PREFIX%JOB_EXECUTION_CONTEXT WHERE JOB_EXECUTION_ID IN (SELECT JOB_EXECUTION_ID FROM  %PREFIX%JOB_EXECUTION where CREATE_TIME < ?)";
    private static final String  SQL_DELETE_BATCH_JOB_EXECUTION_PARAMS   = "DELETE FROM %PREFIX%JOB_EXECUTION_PARAMS WHERE JOB_EXECUTION_ID IN (SELECT JOB_EXECUTION_ID FROM %PREFIX%JOB_EXECUTION where CREATE_TIME < ?)";
    private static final String  SQL_DELETE_BATCH_JOB_EXECUTION          = "DELETE FROM %PREFIX%JOB_EXECUTION where CREATE_TIME < ?";
    private static final String  SQL_DELETE_BATCH_JOB_INSTANCE           = "DELETE FROM %PREFIX%JOB_INSTANCE WHERE JOB_INSTANCE_ID NOT IN (SELECT JOB_INSTANCE_ID FROM %PREFIX%JOB_EXECUTION)";

    /**
     * Default value for the table prefix property.
     */
    private static final String  DEFAULT_TABLE_PREFIX                    = AbstractJdbcBatchMetadataDao.DEFAULT_TABLE_PREFIX;

    /**
     * Default value for the data retention (in month)
     */
    private static final Integer DEFAULT_RETENTION_MONTH                 = 6;

    private String               tablePrefix                             = DEFAULT_TABLE_PREFIX;

    private Integer              historicRetentionMonth                  = DEFAULT_RETENTION_MONTH;

    private JdbcTemplate         jdbcTemplate;

    private static final Logger  LOG                                     = LoggerFactory.getLogger(RemoveSpringBatchHistoryTasklet.class);

    @Override
    public RepeatStatus execute(StepContribution contribution, ChunkContext chunkContext) {
        int totalCount = 0;
        Date date = DateUtils.addMonths(new Date(), -historicRetentionMonth);
        DateFormat df = new SimpleDateFormat();
        LOG.info("Remove the Spring Batch history before the {}", df.format(date));

        int rowCount = jdbcTemplate.update(getQuery(SQL_DELETE_BATCH_STEP_EXECUTION_CONTEXT), date);
        LOG.info("Deleted rows number from the BATCH_STEP_EXECUTION_CONTEXT table: {}", rowCount);
        totalCount += rowCount;

        rowCount = jdbcTemplate.update(getQuery(SQL_DELETE_BATCH_STEP_EXECUTION), date);
        LOG.info("Deleted rows number from the BATCH_STEP_EXECUTION table: {}", rowCount);
        totalCount += rowCount;

        rowCount = jdbcTemplate.update(getQuery(SQL_DELETE_BATCH_JOB_EXECUTION_CONTEXT), date);
        LOG.info("Deleted rows number from the BATCH_JOB_EXECUTION_CONTEXT table: {}", rowCount);
        totalCount += rowCount;

        rowCount = jdbcTemplate.update(getQuery(SQL_DELETE_BATCH_JOB_EXECUTION_PARAMS), date);
        LOG.info("Deleted rows number from the BATCH_JOB_EXECUTION_PARAMS table: {}", rowCount);
        totalCount += rowCount;

        rowCount = jdbcTemplate.update(getQuery(SQL_DELETE_BATCH_JOB_EXECUTION), date);
        LOG.info("Deleted rows number from the BATCH_JOB_EXECUTION table: {}", rowCount);
        totalCount += rowCount;

        rowCount = jdbcTemplate.update(getQuery(SQL_DELETE_BATCH_JOB_INSTANCE));
        LOG.info("Deleted rows number from the BATCH_JOB_INSTANCE table: {}", rowCount);
        totalCount += rowCount;

        contribution.incrementWriteCount(totalCount);

        return RepeatStatus.FINISHED;
    }

    protected String getQuery(String base) {
        return StringUtils.replace(base, "%PREFIX%", tablePrefix);
    }

    public void setTablePrefix(String tablePrefix) {
        this.tablePrefix = tablePrefix;
    }

    public void setHistoricRetentionMonth(Integer historicRetentionMonth) {
        this.historicRetentionMonth = historicRetentionMonth;
    }

    public void setJdbcTemplate(JdbcTemplate jdbcTemplate) {
        this.jdbcTemplate = jdbcTemplate;
    }

    @Override
    public void afterPropertiesSet() throws Exception {
        Assert.notNull(jdbcTemplate, "The jdbcTemplate must not be null");
    }

}
```

The source code of the
[`RemoveSpringBatchHistoryTasklet`](https://github.com/arey/spring-batch-toolkit/blob/master/src/main/java/com/javaetmoi/core/batch/tasklet/RemoveSpringBatchHistoryTasklet.java)
class and its unit test class are available in the **[spring-batch-toolkit](https://github.com/arey/spring-batch-toolkit/) Github project**.

This tasklet can be used in 2 ways:

1. In a batch dedicated to purging the Spring Batch history, which could for example be run monthly or yearly depending on the chosen retention period.
1. In a step added to an existing batch, for example as the final step.

On my project, we went for option no. 2 so as not to multiply the number of batches,
and because putting a batch into production and scheduling it always prove laborious.

Besides validating the SQL queries and their ordering, the **unit test** helps you guard against a possible **schema migration**
following a Spring Batch version upgrade.

## Conclusion

Who better than Spring Batch to run a purge that may have to handle records in bulk? Now you know the answer.

To perfect the code, it would have been interesting to move the execution of the SQL queries into a DAO inheriting from the
`AbstractJdbcBatchMetadataDao` class. Besides a better design, this would have made it possible to call the purge DAO from somewhere other than a batch.
Such a feature could very well have its place in the
[Spring Batch Admin](http://static.springsource.org/spring-batch-admin/ "Spring Batch Admin project home page") console.
