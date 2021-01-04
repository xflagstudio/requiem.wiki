あとで英語になおす

## WebTransport

WebTransport mode can be toggled on and off in the configuration.

```elixir
config :my_app, MyApp.MyHandler,
  web_transport: true
```

The default setting is true, so you don't need to set it unless you want to turn it off.

The difference in behavior between WebTransport mode and other modes is shown below.

---

### application_protos

If you are in WebTransport mode, the configuration value of `application_protos` is automatically set to `wq-vvv-01`.

If you are not in WebTransport mode, you have to set any value by yourself.

---

### How to handle a Stream with an ID of 2

In WebTransport, the client is supposed to create a stream with ID 2 and send `ClientIndication(origin, path)` to it.
When requiem is running in WebTransport mode, it automatically controls the incoming data in this stream and passes the parsed data as `ClientIndication` to the `handle_init` function of the handler.

---

### initial_max_streams_uni

As mentioned above, the WebTransport specification requires that the client use at least one stream, and that stream is unidirectional.
Therefore, the config value of initial_max_streams_uni must be a number greater than 1.

When in WebTransport mode, if this number is zero, it will throw an exception.

