あとで英語になおす

## Setup

`config/config.exs`や、`config/releases.exs`といったconfigファイルに対し、
以下のように記述していくことで、requiemの設定を行うことが出来ます。

```elixir
config :my_app, MyQuicHandler,
  port: 443,
  quic_cert_chain: "cert/cert.pem",
  quic_priv_key: "cert/priv.pem",
  quic_max_idle_timeout: 300000,
  quic_enable_dgram: true
```

## Parameters

以下のようなパラメータが存在します

|Key|Default|Description|
|:-|:-|:-|
|web_transport|true|run as WebTransport or plain QUIC|
|port|443|UDP port|
|loggable|false|log events on this library code|
|sender_buffering_interval|0|-|
|sender_pool_size|10|-|
|sender_pool_max_overflow|0|-|
|dispatcher_pool_size|10|-|
|dispatcher_pool_max_overflow|10|-|
|quic_token_secret|random 16 bytes|-|
|quic_connection_id_secret|random 32 bytes|-|


Each of parameters in following table corresponds to quiche::Config.
So you can check how they works from this site.

https://docs.rs/quiche/0.6.0/quiche/struct.Config.html

|Key|Default|Description|
|:-|:-|:-|
|quic_dgram_queue_size|100|-|
|quic_cert_chain|nil|file path for cert file|
|quic_priv_key|-|file path for private-key file|
|quic_verify_locations_file|-|-|
|quic_verify_locations_directory|-|-|
|quic_grease|-|-|
|quic_verify_peer|false|typically, you don't need to set on server-side|
|quic_enable_early_data|false|-|
|quic_application_protos|[]|list of application protocol names|
|quic_max_idle_timeout|-|-|
|quic_max_udp_payload_size|-|-|
|quic_initial_max_data|-|-|
|quic_initial_max_stream_data_bidi_local|-|-|
|quic_initial_max_stream_data_bidi_remote|-|-|
|quic_initial_max_stream_data_uni|-|-|
|quic_initial_max_streams_bidi|-|-|
|quic_initial_max_streams_uni|-|-|
|quic_ack_delay_exponent|-|-|
|quic_max_ack_delay|-|-|
|quic_disable_active_migration|-|-|
|quic_cc_algorithm_name|reno|-|
|quic_enable_hystart|false|-|
|quic_enable_dgram|false|-|
