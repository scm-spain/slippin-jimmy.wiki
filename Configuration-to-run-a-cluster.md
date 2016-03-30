When running a cluster from scratch with Valet it is needed a configuration file, in YAML format. An example of config file can be found above:
````
name: TestCluster
log_uri: s3://my-bucket-for-logs/
release_label: emr-4.4.0
visible_to_all_users: True
job_flow_role: EMR_EC2_DefaultRole
service_role: EMR_DefaultRole
instances:
  ec2_key_name: key_file
  availability_zone: eu-west-1
  keep_alive: True
  termination_protected: False
  subnet_id: subnet-1a2d3f
  master:
    instance_type: m1.medium
    security_group: sg-1a2d3f
  core:
    instance_type: m2.xlarge
    instance_count: 2
    secutiry_group: sg-1a2d3f
  task:
    instance_type: c1.medium
    instance_count: 1
steps:
- name: test
  action_on_failure: TERMINATE_JOB_FLOW
  jar: command-runner.jar
  arguments:
  - s3-dist-cp
  - --src
  - s3://libraries-to-copy/
  - --dest
  - /user/oozie/share/lib/sqoop/
applications:
- Hue
- Oozie-Sandbox
configurations:
- classification: oozie-env
  configurations:
  - classification: export
    properties:
      OOZIE_URL: http://localhost:11000/oozie
- classification: hue-ini
  configurations:
  - classification: desktop
    configurations:
    - classification: database
      properties:
        name: huedb
        user: hue
        password: secret_password
        host: huedb.my.rds
tags:
  environment: devel
  type: test
  tool: sqoop
  architecture: emr
````