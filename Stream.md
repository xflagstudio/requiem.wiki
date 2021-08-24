Regarding the handling of streams, basically, we just need to be aware of the `handle_stream/4` callback function and the `stream_send/3` function on the handler.

```elixir
@impl Requiem
def handle_stream(stream_id, data, conn, state) do
  stream_send(stream_id, data, false)
  {:ok, conn, state}
end
```

However, you need to be careful with the stream_id.

The above example may fail.

The lower bits of stream_id change under the following conditions.

- Whether it was created by the client or the server
- Bidirectional or unidirectional.


(See: https://tools.ietf.org/html/draft-ietf-quic-transport-33#section-2.1)

If you try to send data from the server side using send_stream through a unidirectional stream created by the client, an exception will be thrown.

Here are two utilities.

## Requiem.StreamId

It is possible to check the nature of the stream_id in the following way.

- `bidi` means `bidirectional`
- `uni` means `unidirectional`

```elixir
Requiem.StreamId.is_bidi?(stream_id)
Requiem.StreamId.is_uni?(stream_id)
Requiem.StreamId.is_server_initiated?(stream_id)
Requiem.StreamId.is_client_initiated?(stream_id)
```

If you just want to know if it can be read or written, you can also write the following.

```elixir
Requiem.StreamId.is_readable?(stream_id)
Requiem.StreamId.is_writable?(stream_id)
```

## Requiem.ConenctionState

You can use `create_new_stream_id/2` to create a new stream_id as appropriate.
The second argument is `:bidi` for bidirectional, or `:uni` for unidirectional.

```elixir
@impl Requiem
def handle_stream(stream_id, data, conn, state) do
  {new_stream_id, new_conn} = Requiem.ConnectionState.create_new_stream_id(conn, :bidi)
  send_stream(new_stream_id, "Hello", false)
  {:ok, new_conn, state}
end
```
