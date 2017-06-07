1. Enter maintenance mode.

    ```
    Enter Maintenance Mode
     └── Maintenance owners: ["ROLE"]
    ```

2. Failover NameNode.

    ```
    Failing over NameNode
      [namenode1] hdfs-NAMENODE-24d77351c2c1b2bf1c7434ba9c21219f (ACTIVE)
        => [namenode2] hdfs-NAMENODE-f777fe3da2dfe84c5bbc41c319741aff (STANDBY)
       Wait for failover \
       namenode1 is now a STANDBY NameNode
    ```

    > If this NameNode is a STANDBY, skip this step.

3. Restart this role.

    ```
    Restart hdfs-NAMENODE-24d77351c2c1b2bf1c7434ba9c21219f
     STARTED |
    ```

4. Wait for HA status to become ACTIVE.

    ```
    Wait for HA status to become active \
      └── OK STANDBY
    ```

5. Exit maintenance mode.

    ```
    Exit Maintenance Mode
     └── Explicit maintenance mode []
    ```