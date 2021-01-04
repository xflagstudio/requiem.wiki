Regarding the handling of streams, basically, we just need to be aware of the `handle_stream/4` callback function and the `stream_send/2` function on the handler.

```elixir
@impl Requiem
def handle_stream(stream_id, data, conn, state) do
  stream_send(stream_id, data)
  {:ok, conn, state}
end
```

ただし、stream_idには気をつける必要があります。

上の例は失敗する可能性があります。

stream_idは

- clientとserverのどちらが作ったか
- 双方向か単方向か

で下位ビットが変わります。

(参照: https://tools.ietf.org/html/draft-ietf-quic-transport-33#section-2.1)

clientが作った単方向ストリームに対して、send_streamでサーバー側からデータを送信しようとすると例外が発生します。

2つのユーティリティを紹介します。

## Requiem.StreamId

以下のようにして、stream_idの性質をチェックすることが可能です。

```elixir
# 双方向かどうかを確認
Requiem.StreamId.is_bidi?(stream_id)
# 単方向かどうかを確認
Requiem.StreamId.is_uni?(stream_id)
# サーバーが作ったものかどうかを確認
Requiem.StreamId.is_server_initiated?(stream_id)
# クライアントが作ったものかどうかを確認
Requiem.StreamId.is_client_initiated?(stream_id)
```

読み込みが出来るか、書き込みが出来るかを知りたいだけなら、以下のようにも書くことができます。

```elixir
Requiem.StreamId.is_readable?(stream_id)
Requiem.StreamId.is_writable?(stream_id)
```

## Requiem.ConenctionState

`create_new_stream_id/2`を利用することで、
適切なstream_idを新規に生成することが可能です。

第二引数には、双方向なら`:bidi`, 単方向なら`:uni`を指定します。

```elixir
@impl Requiem
def handle_stream(stream_id, data, conn, state) do
  {new_stream_id, new_conn} = Requiem.ConnectionState.create_new_stream_id(conn, :bidi)
  send_stream(new_stream_id, "Hello")
  {:ok, new_conn, state}
end
```
