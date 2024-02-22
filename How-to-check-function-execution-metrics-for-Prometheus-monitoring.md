## Cognit exporter
The Serverless runtime app code exposes certain metrics about the  function execution times and other relevant information about it, such as function hash, vm_id (which is related to Flavour where the function offloading is being done), input parameters size and so on.

### How to access these metrics from a particular SR?
In the Testbed, there is a Flavour that is named 'sr_prom_metrics_img', one needs to create a Serverless Runtime with this Flavour [it's the case on 22/02/2024], eventually it will be propagated to the use cases Flavours too.
In addition to creating the SR node, one needs to offload a function in order to see some metrics being exposed, otherwise one would see a blank page:
- Blank page: <br>
![cognit_sr_prom_metrics_blank](https://github.com/SovereignEdgeEU-COGNIT/serverless-runtime/assets/5037825/aa45aa6e-5705-4924-81fa-bf45dfa36058)

- Page with metrics being exposed: <br>
![cognit_sr_prom_metrics](https://github.com/SovereignEdgeEU-COGNIT/serverless-runtime/assets/5037825/a8da54df-652e-442a-b22a-69778df393f2)
