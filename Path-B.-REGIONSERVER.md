1. Turn off HBase auto balancer using `hbase-manager`.
 
    ```
    Disable HBase balancer
     └── java -jar .../hbase-manager-0.98-1.4.1.jar assign zk001 balancer off  | tail -1
    Automatic balancer is turned off
    ```

2. Export assignment of all Regions on this HBase using `hbase-manager`.
 
    ```
    Export assignment of all Regions
     └── java -jar .../hbase-manager-0.98-1.4.1.jar assign zk001 export /tmp/hbase-cm1_cluster1_yyyymmdd_hhmmss.exp
    ```
 
3. Enter maintenance mode.
 
    ```
    Enter maintenance mode
     └── Maintenance owners: ["ROLE"]
    ```
 
4. Move all Regions on this RegionServer to others using `hbase-manager`.
 
    ```
    Move all Regions other RegionServers
     └── java -jar .../hbase-manager-0.98-1.4.1.jar assign zk001 empty host001,60020,1473375321980 --skip-export --move-async --force-proceed
    Moving
    Moved
    ```
 
5. Restart this role.
 
    ```
    Restart hbase1-REGIONSERVER-d334e1072927bbc0d358f23f1709fec5
    Started
    ```
 
6. Restore Regions on this RegionServer using `hbase-manager`.
 
    ```
    Import assignment of Regions
     └── java -jar .../hbase-manager-1.2-1.4.1.jar assign zk001 import /tmp/hbase-cm1_cluster1_yyyymmdd_hhmmss.exp --rs=host001,60020,1473375321980 --move-async --force-proceed
    ```
 
7. Exit maintenance mode.
 
    ```
    Exit Maintenance Mode
     └── Explicit maintenance mode []
    ```
