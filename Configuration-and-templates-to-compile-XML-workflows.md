In order to generate the XML of the workflows it is needed a template and a configuration file in YAML format, the templates are based on [Jinja2](http://jinja.pocoo.org/) you can find an example of them above:
````
{% import 'common/oozie_macros.j2' as oozie_actions %}
<workflow-app name="import-{{ hive_db_name }}-tables"
    xmlns="uri:oozie:workflow:0.5"
    xmlns:sla="uri:oozie:sla:0.2">

    <start to="get-latest-date"/>

    <action name="get-latest-date">
        <java>
            <job-tracker>${jobTracker}</job-tracker>
            <name-node>${nameNode}</name-node>
            <configuration>
                <property>
                    <name>mapred.queue.name</name>
                    <value>default</value>
                </property>
            </configuration>
            <main-class>com.scmspain.bigdata.oozie.GetLastHourToImport</main-class>
            <arg>--import-seconds</arg>
            <arg>${secondsToImport}</arg>
            <arg>--date-format</arg>
            <arg>${dateFormat}</arg>
            <capture-output/>
        </java>
        <ok to="sqoop-incremental-action-sw"/>
        <error to="send-error-email"/>
    </action>

    <action name="sqoop-incremental-action-sw">
        <sub-workflow>
            <app-path>${inputDir}sqoop-action-sw</app-path>
            <propagate-configuration/>
            <configuration>
                <property>
                    <name>initDate</name>
                    <value>${wf:actionData('get-latest-date')['init_date']}</value>
                </property>
            </configuration>
        </sub-workflow>
        <ok to="{% if bulk_tables %}import-bulk-tables{% else %}hive-load-sw{% endif %}"/>
        <error to="send-error-email"/>
    </action>

    <action name="import-bulk-tables">
        <sub-workflow>
            <app-path>${inputDir}import-bulk-tables-sw</app-path>
            <propagate-configuration/>
            <configuration>
                <property>
                    <name>partitionDay</name>
                    <value>${wf:actionData('get-latest-date')['partition_key_value']}</value>
                </property>
            </configuration>
        </sub-workflow>
        <ok to="end"/>
        <error to="send-error-email"/>
    </action>

    <action name="hive-load-sw">
        <sub-workflow>
            <app-path>${inputDir}hive-action-sw</app-path>
            <propagate-configuration/>
            <configuration>
                <property>
                    <name>partitionDay</name>
                    <value>${wf:actionData('get-latest-date')['partition_key_value']}</value>
                </property>
            </configuration>
        </sub-workflow>
        <ok to="end"/>
        <error to="send-error-email"/>
    </action>

    {{ oozie_actions.email_action("send-error-email", hive_db_name) }}
    {{ oozie_actions.kill_action() }}
    {{ oozie_actions.end_action() }}
</workflow-app>
````
````
table_base_location: s3://${hiveMetastoreBucket}/test.db/
db_connection_string: jdbc:sqlserver://xxx.xxx.xxx.xxx;DatabaseName=test
db_username: test
db_password: /user/oozie/passwords/test.pwd
db_password_passphrase: testing
db_password_salt: salt
hive_db_name: test
hive_tmp_db_name: tmp_test
template: incremental
hive_template: hive_incremental
hdfs_deploy_folder: /user/oozie/workflows/testing

incremental_tables:
    my_table:
        sqoop_options:
            split-by: Id
            where: "CONVERT(date, insertDate) = CONVERT(date, '${initDate}')"
            map-column-hive: dateHit=timestamp,ListId=bigint,WASAdId=bigint
        column_definition:
            partition_column: insertDate_partition
            column_split: Id
            columns:
                - { name: "id", type: "bigint" }
                - { name: "sessionid", type: "string" }
                - { name: "insertDate", type: "timestamp" }
````
