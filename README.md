# README #



This is an Ansible dynamic inventory plugin that pulls all records from MYSQL 

dynamic-inventory-mysql.yml must be configured with the below MYSQL database details, by default these values will be derived from the environment variables. db_query can be used to restrict the devices that are pulled into the AWX inventory.  

```yaml

plugin: mysql-dynamic-inventory
db_host: "{{ lookup('ansible.builtin.env', 'MYSQL_HOSTNAME') }}"
db_user: "{{ lookup('ansible.builtin.env', 'MYSQL_USERNAME') }}"
db_pass: "{{ lookup('ansible.builtin.env', 'MYSQL_PASSWORD') }}"
db_name: "{{ lookup('ansible.builtin.env', 'MYSQL_DATABASE') }}"
db_query: |
  SELECT 
    *
  FROM {{ lookup('ansible.builtin.env', 'MYSQL_TABLE') }};

```
