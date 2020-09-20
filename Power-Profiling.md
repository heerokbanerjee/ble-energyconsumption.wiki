## Device Configuration
First, we would have to configure the device to dump `printk()` statements as log messages, we would need to change the configuration file `power_profiling/prj.conf`. Add the following lines to allow RTT Logging: 

     CONFIG_LOG=y;    
     CONFIG_LOG_PRINTK=y