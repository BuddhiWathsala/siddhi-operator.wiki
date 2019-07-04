```yaml
--- 
apiVersion: siddhi.io/v1alpha1
kind: SiddhiProcess
metadata: 
  name: monitor-app
  version: "1.0.0"
spec: 
  apps: 
    - app1
    - app2
  env: 
    - 
      name: RECEIVER_URL
      value: "http://0.0.0.0:8280/example"
    - 
      name: BASIC_AUTH_ENABLED
      value: "false"
  pod: 
    image: siddhiio/siddhi-runner-alpine
    imageTag: "0.1.0"
    imagePullSecret: siddhiio
  query: |
      @App:name("MonitorApp")
      @App:description("Description of the plan") 
      
      @sink(type='log', prefix='LOGGER')
      @source(
          type='http',
          receiver.url='http://0.0.0.0:8080/example',
          basic.auth.enabled='false',
          @map(type='json')
      )
      define stream DevicePowerStream (type string, deviceID string, power int);
      
      @sink(type='log', prefix='LOGGER')
      define stream MonitorDevicesPowerStream(sumPower long);
      @info(name='monitored-filter')
      from DevicePowerStream#window.time(100 min)
      select sum(power) as sumPower
      insert all events into MonitorDevicesPowerStream;
  siddhi.runner.configs: |
      state.persistence:
        enabled: true
        intervalInMin: 5
        revisionsToKeep: 2
        persistenceStore: io.siddhi.distribution.core.persistence.FileSystemPersistenceStore
        config:
          location: siddhi-app-persistence
  tls: 
    ingressSecret: siddhi-tls

```
