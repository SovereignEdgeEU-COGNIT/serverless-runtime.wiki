## Cognit exporter
The Serverless runtime app code exposes certain metrics about the  function execution times and other relevant information about it, such as function hash, vm_id (which is related to Flavour where the function offloading is being done), input parameters size and so on.

### How to access these metrics from a particular SR?
In the Testbed, there is a Flavour that is named 'sr_prom_metrics_img', one needs to create a Serverless Runtime with this Flavour [it's the case on 22/02/2024], eventually it will be propagated to the use cases Flavours too.
In addition to creating the SR node, one needs to offload a function in order to see some metrics being exposed, otherwise one would see a blank page:
- Blank page: <br>
![cognit_sr_prom_metrics_blank](https://github.com/SovereignEdgeEU-COGNIT/serverless-runtime/assets/5037825/aa45aa6e-5705-4924-81fa-bf45dfa36058)

- Page with metrics being exposed: <br>
![cognit_sr_prom_metrics](https://github.com/SovereignEdgeEU-COGNIT/serverless-runtime/assets/5037825/a8da54df-652e-442a-b22a-69778df393f2)

### Useful information about Cognit exporter
The SR app code exposes the Cognit exporter's metrics in port 9100 by default. If you have access to the SR node that has been created, you should check the following:
```
$ ssh root@2001:67c:22b8:1::7
Last login: Wed Feb 21 08:37:13 2024 from 2001:67c:22b8::11
Have a lot of fun...
localhost:~ # # Be aware that you need the following if you don't have netstat installed
localhost:~ # zypper install netstat-deprecated

localhost:~/serverless-runtime # netstat -lptun
Active Internet connections (only servers)
Proto Recv-Q Send-Q Local Address           Foreign Address         State       PID/Program name    
tcp        0      0 0.0.0.0:44397           0.0.0.0:*               LISTEN      1666/python3        
tcp        0      0 0.0.0.0:8787            0.0.0.0:*               LISTEN      1666/python3        
tcp        0      0 0.0.0.0:22              0.0.0.0:*               LISTEN      1570/sshd: /usr/sbi 
tcp6       0      0 :::9100                 :::*                    LISTEN      1666/python3        
tcp6       0      0 :::44397                :::*                    LISTEN      1666/python3        
tcp6       0      0 :::8787                 :::*                    LISTEN      1666/python3        
tcp6       0      0 :::22                   :::*                    LISTEN      1570/sshd: /usr/sbi 
tcp6       0      0 :::8000                 :::*                    LISTEN      1666/python3        
udp        0      0 127.0.0.1:323           0.0.0.0:*                           1572/chronyd        
udp6       0      0 ::1:323                 :::*                                1572/chronyd
```
* Note the 9100 port listening for IPv6 addresses as shown in the 4th row of the output.
