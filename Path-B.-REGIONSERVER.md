1. Turn off HBase auto balancer using `hbase-manager`.
 
    ```
    Disabling auto balancer
     └── java -jar .../hbase-manager-0.98-1.4.1.jar assign zk001 balancer off  | tail -1
     └── Automatic balancer is turned off.
    ```

2. Export assignment of all Regions on this HBase using `hbase-manager`.
 
    ```
    Export assignment of all Regions to /tmp/hbase-cm1_cluster1_yyyymmdd_hhmmss.exp
     └── java -jar .../hbase-manager-0.98-1.4.1.jar assign zk001 export /tmp/hbase-cm1_cluster1_yyyymmdd_hhmmss.exp  > /dev/null
    ```
 
3. Enter maintenance mode.
 
    ```
    Enter Maintenance Mode
     └── Maintenance owners: ["ROLE"]
    ```
 
4. Move all Regions on this RegionServer to others using `hbase-manager`.
 
    ```
    Move all Regions on host001 to other RS.
     └── java -jar .../hbase-manager-0.98-1.4.1.jar assign zk001 empty host001,60020,1473375321980 --skip-export --move-async
    Connecting to host001
    1/1 - empty - RS - host001,60020,1473375321980
    1 RSs will be emptied.
    ...
    ```
 
5. Restart this role.
 
    ```
    Restart hbase1-REGIONSERVER-d334e1072927bbc0d358f23f1709fec5
      STARTED |
    ```
 
6. Restore Regions on this RegionServer using `hbase-manager`.
 
    ```
    Restore Regions to host001
     └── java -jar .../hbase-manager-1.2-1.4.1.jar assign zk001 import /tmp/hbase-cm1_cluster1_yyyymmdd_hhmmss.exp --rs=host001,60020,1473375321980 --move-async
    ```
 
7. Exit maintenance mode.
 
    ```
    Exit Maintenance Mode
     └── Explicit maintenance mode []
    ```
