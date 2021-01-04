## Setup

You can configure the requiem settings in the config file (`config/config.exs`, `config/releases.exs`, etc.) by writing the following

```elixir
config :my_app, MyQuicHandler,
  port: 443,
  cert_chain: "cert/cert.pem",
  priv_key: "cert/priv.pem",
  max_idle_timeout: 300000,
  enable_dgram: true
```

## Parameters


|Key|Default|Description|
|:-|:-|:-|
|web_transport|true|run as WebTransport or plain QUIC|
|host|0.0.0.0|host|
|port|443|UDP port|
|dispatcher_pool_size|10|-|
|token_secret|random 16 bytes|-|
|connection_id_secret|random 32 bytes|-|
|stream_buffer_pool_size|10|-|
|stream_buffer_size|1024 * 1024|-|
|allow_address_routing|false|-|
|socket_event_capacity|1024|-|
|socket_polling_timeout|100|-|

Each of parameters in following table corresponds to quiche::Config.
So you can check how they works from this site.

https://docs.rs/quiche/0.6.0/quiche/struct.Config.html

|Key|Default|Description|
|:-|:-|:-|
|cert_chain|-|file path for cert file|
|priv_key|-|file path for private-key file|
|verify_locations_file|-|-|
|verify_locations_directory|-|-|
|grease|-|-|
|verify_peer|false|typically, you don't need to set on server-side|
|enable_early_data|false|-|
|application_protos|[]|list of application protocol names|
|max_idle_timeout|60_000|-|
|max_udp_payload_size|-|-|
|initial_max_data|-|-|
|initial_max_stream_data_bidi_local|-|-|
|initial_max_stream_data_bidi_remote|-|-|
|initial_max_stream_data_uni|-|-|
|initial_max_streams_bidi|-|-|
|initial_max_streams_uni|-|-|
|ack_delay_exponent|-|-|
|max_ack_delay|-|-|
|disable_active_migration|-|-|
|cc_algorithm_name|reno|-|
|enable_hystart|false|-|
|enable_dgram|false|https://docs.rs/quiche/0.6.0/quiche/struct.Config.html#method.enable_dgram|
|dgram_queue_size|1000|https://docs.rs/quiche/0.6.0/quiche/struct.Config.html#method.enable_dgram|
