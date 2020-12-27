あとで英語になおす

## Setup

`config/config.exs`や、`config/releases.exs`といったconfigファイルに対し、
以下のように記述していくことで、requiemの設定を行うことが出来ます。

```elixir
config :my_app, MyQuicHandler,
  port: 443,
  cert_chain: "cert/cert.pem",
  priv_key: "cert/priv.pem",
  max_idle_timeout: 300000,
  enable_dgram: true
```

## Parameters

以下のようなパラメータが存在します

|Key|Default|Description|
|:-|:-|:-|
|web_transport|true|run as WebTransport or plain QUIC|
|port|443|UDP port|
|trace|false|log events on this library code|
|sender_buffering_interval|0|-|
|sender_pool_size|10|-|
|sender_pool_max_overflow|0|-|
|dispatcher_pool_size|10|-|
|dispatcher_pool_max_overflow|10|-|
|token_secret|random 16 bytes|-|
|connection_id_secret|random 32 bytes|-|


Each of parameters in following table corresponds to quiche::Config.
So you can check how they works from this site.

https://docs.rs/quiche/0.6.0/quiche/struct.Config.html

|Key|Default|Description|
|:-|:-|:-|
|dgram_queue_size|100|-|
|cert_chain|nil|file path for cert file|
|priv_key|-|file path for private-key file|
|verify_locations_file|-|-|
|verify_locations_directory|-|-|
|grease|-|-|
|verify_peer|false|typically, you don't need to set on server-side|
|enable_early_data|false|-|
|application_protos|[]|list of application protocol names|
|max_idle_timeout|-|-|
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
|enable_dgram|false|-|
