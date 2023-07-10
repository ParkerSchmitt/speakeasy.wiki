Files

otel-collector-config.yaml
`
receivers:
  filelog:
    include: [ logs/backend.log ]
    start_at: beginning
    operators:
      - type: json_parser
      - type: add
        field: resource.service
        value: speakeasy
      - type: move
        from: attributes.message
        to: body
processors:
  batch:
    send_batch_size: 1
    send_batch_max_size: 11000
    timeout: 0s
exporters:
  otlp/log:
    endpoint: http://apm.speakeasy.cards:4317
    tls:
      insecure: true
service:
  pipelines:
    logs:
      receivers: [filelog]
      processors: [batch]
      exporters: [ otlp/log ]
`