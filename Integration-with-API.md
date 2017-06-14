#Sketch of API integration with PDP

For reference API used was described here: 

http://petstore.swagger.io/?url=http://agile-iot.github.io/agile-api-spec/docs/swagger/api.swagger.yml




DEVICE


curl -H "Authorization: bearer $TOKEN" -H "Content-Type: application/json"  -XPOST 'http://agilegw.local:3000/api/v1/pdp/data/device/dummy001122334455/' -d '{"action":"status", "operation":"get"}'  # GET /device/{deviceId}/status

curl -H "Authorization: bearer $TOKEN" -H "Content-Type: application/json"  -XPOST 'http://agilegw.local:3000/api/v1/pdp/data/device/dummy001122334455/' -d '{"action":"components", "operation":"get"}'  # GET /device/{deviceId}/


curl -H "Authorization: bearer $TOKEN" -H "Content-Type: application/json"  -XPOST 'http://agilegw.local:3000/api/v1/pdp/data/device/dummy001122334455/' -d '{"action":"components", "operation":"post"}'  #POST /device/{deviceId}/{componentId}



curl -H "Authorization: bearer $TOKEN" -H "Content-Type: application/json"  -XPOST 'http://agilegw.local:3000/api/v1/pdp/data/device/dummy001122334455/' -d '{"action":"components", "operation":"get"}'  # GET /device/{deviceId}/lastUpdate

curl -H "Authorization: bearer $TOKEN" -H "Content-Type: application/json"  -XPOST 'http://agilegw.local:3000/api/v1/pdp/data/device/dummy001122334455/' -d '{"action":"connection", "operation":"post"}'  #  POST /device/{deviceId}/connection

curl -H "Authorization: bearer $TOKEN" -H "Content-Type: application/json"  -XPOST 'http://agilegw.local:3000/api/v1/pdp/data/device/dummy001122334455/' -d '{"action":"execute", "operation":"post"}'  # POST/device/{deviceId}/execute/{command}

curl -H "Authorization: bearer $TOKEN" -H "Content-Type: application/json"  -XPOST 'http://agilegw.local:3000/api/v1/pdp/data/device/dummy001122334455/componentId' -d '{"action":"subscribe", "operation":"post"}'  # POST/device/{deviceId}/{componentId}/subscribe



DEVICE MANAGER

curl -H "Authorization: bearer $TOKEN" -H "Content-Type: application/json"  -XPOST 'http://agilegw.local:3000/api/v1/pdp/data/device/dummy001122334455/' -d '{"action":"description", "operation":"get"}'  # GET/devices ........ This happens for each device description

curl -H "Authorization: bearer $TOKEN" -H "Content-Type: application/json"  -XPOST 'http://agilegw.local:3000/api/v1/pdp/management/' -d '{"action":"device", "operation":"post"}'  # POST /devices/

curl -H "Authorization: bearer $TOKEN" -H "Content-Type: application/json"  -XPOST 'http://agilegw.local:3000/api/v1/pdp/data/device/dummy001122334455/' -d '{"action":"description", "operation":"get"}'  # POST/devices/typeof ...maybe this is equivalent to finding out the information of a device?? talk to Csaba


curl -H "Authorization: bearer $TOKEN" -H "Content-Type: application/json"  -XPOST 'http://agilegw.local:3000/api/v1/pdp/data/device/dummy001122334455/' -d '{"action":"description", "operation":"get"}'  # GET/devices/{deviceId}


curl -H "Authorization: bearer $TOKEN" -H "Content-Type: application/json"  -XPOST 'http://agilegw.local:3000/api/v1/pdp/data/device/dummy001122334455/' -d '{"action":"description", "operation":"put"}'  # PUT/devices/{deviceId}


curl -H "Authorization: bearer $TOKEN" -H "Content-Type: application/json"  -XPOST 'http://agilegw.local:3000/api/v1/pdp/data/device/dummy001122334455/' -d '{"action":"description", "operation":"delete"}'  # DELETE /devices/{deviceId}


PROTOCOL MANAGER

curl -H "Authorization: bearer $TOKEN" -H "Content-Type: application/json"  -XPOST 'http://agilegw.local:3000/api/v1/pdp/management/' -d '{"action":"protocol", "operation":"get"}'  # GET/protocols


curl -H "Authorization: bearer $TOKEN" -H "Content-Type: application/json"  -XPOST 'http://agilegw.local:3000/api/v1/pdp/management/' -d '{"action":"protocol", "operation":"get"}'  # GET /protocols/{protocolId}



curl -H "Authorization: bearer $TOKEN" -H "Content-Type: application/json"  -XPOST 'http://agilegw.local:3000/api/v1/pdp/management/' -d '{"action":"protocol", "operation":"post"}'  # POST /protocols/{protocolId}


curl -H "Authorization: bearer $TOKEN" -H "Content-Type: application/json"  -XPOST 'http://agilegw.local:3000/api/v1/pdp/management/' -d '{"action":"protocol", "operation":"delete"}'  # DELETE /protocols/{protocolId}


curl -H "Authorization: bearer $TOKEN" -H "Content-Type: application/json"  -XPOST 'http://agilegw.local:3000/api/v1/pdp/data/device/123/' -d '{"action":"description", "operation":"get"}'  # GET/protocols/devices ........ This happens for each device description


curl -H "Authorization: bearer $TOKEN" -H "Content-Type: application/json"  -XPOST 'http://agilegw.local:3000/api/v1/pdp/management/' -d '{"action":"discovery", "operation":"get"}'  # GET/protocols/discovery


curl -H "Authorization: bearer $TOKEN" -H "Content-Type: application/json"  -XPOST 'http://agilegw.local:3000/api/v1/pdp/management/' -d '{"action":"discovery", "operation":"post"}'  # POST /protocols/discovery

curl -H "Authorization: bearer $TOKEN" -H "Content-Type: application/json"  -XPOST 'http://agilegw.local:3000/api/v1/pdp/management/' -d '{"action":"discovery", "operation":"delete"}'  # DELETE /protocols/discovery
