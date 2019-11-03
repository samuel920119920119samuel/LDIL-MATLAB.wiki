# Experiment Result (single AP & single MP)
## Hardware configuration
* ubuntu 14.04 with kernel version 3.13
* Two desktops with Intel 5300 NIC.
* One desktop act as AP with the “hostapd” tool. The remaining one act as client.

## Experiment(Single AP, single MP, and 1 target)
### distance between AP&MP: 1.45m
* Environmental setup
    * Coordinates of AP：[0, 0] (m)
    * Coordinates of MP：[1.45, 0] (m)
    * Height of AP and MP：1.1 m
    * Base CSI (Without Target): packet 1200-1250 in base_csi_5.dat
    * Environment CSI (With **Target [0.75, 0]**): packet 120-170 in env_csi_5.dat
    * Other parameters：
        * noise = 2
        * At = 3
        * ht = 1
        * J = 1
        * opts.InitialPopulationRange = [0 -1; 1.5 1]
        * opts.PopulationSize = 10
* Result：
    * threshold = 2.1320
    * deltaCSIeff = -8.6010
    * avg_absError = 0.0027
    * **estimated target location：[0.7058, -0.7463]**
    * ![](https://i.imgur.com/iF89lRg.png)
 
### distance between AP&MP:3m：
* Environmental setup
    * Coordinates of AP：[0, 0] (m)
    * Coordinates of MP：[3, 0] (m)
    * Height of AP and MP：1.1 m
* Result：
    * **The decrease of CSI is insufficient(F-O<threshold), so there isn't any subcarrier be picked into set I**
    * threshold = 2.6301
    * ![](https://i.imgur.com/jdO8wyk.png)


### Discussion(According to the experiments above and other experiments we had done) 
* The change of CSI amplitude is related to the height of AP&MP. (If they are too high, the blocking area of human won't be big enough to absorb energy) 
* Absorption of Human >> absorption effect of cardboard（Compare to the decrease）
* Single AP&MP is hard to collect stable CSI(especially in multi-path environment) and to compute multi-variable when using GA. 