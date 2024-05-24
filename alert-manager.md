```
alertmanager_config: |
  global:
    resolve_timeout: 60s
  route:
    receiver: default
    group_by: ['alertname']
    group_wait: 10s
    group_interval: 5m
    repeat_interval: 1h
  receivers:
    - name: 'default'
      sns_configs:
      - topic_arn: arn:aws:sns:ap-southeast-1:073584385202:prometheus-alarm
        sigv4:
          region: ap-southeast-1
```