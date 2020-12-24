あとで英語になおす

## Callbacks

### init/2

### handle_info/3

### handle_cast/3

### handle_call/4

### terminate/3

### handle_stream/4

### handle_dgram/3


## Methods

### close/0

### close/2

### stream_send/2

### dgram_send/2


## ConnectionState

各コールバックで渡される**conn**の実態は**Requiem.ConnectionState**モジュールで定義されている構造体です。

以下のようなフィールドを持っています

- conn.scid
- conn.dcid
- conn.odcid

これらはQUICのフレームで利用される接続IDで、クライアントが接続開始の際に指定したものです。
(サーバー側がクライアントに対して指定したものではありません)
**odcid**は、retryフレームを利用したトークンによるバリデーションを行う前に指定されたものです。

また、相手のAddressを持っています

- conn.address

これはRequiem.Addressモジュールの構造体です。

- conn.address.host
- conn.address.port

のように相手の接続に関する情報にアクセスできます。

## ClientIndication

**ConnectionState**以外にも知っておかなければならないものが一つあります。
`init/2`の第二引数として渡される**ClientIndication**です。


```elixir
@impl Requiem
def init(conn, client) do
  my_state = %{}
  {:ok, conn, my_state}
end
```

これは、**WebTransportモード**のときだけ利用されます。
**WebTransportモード**ではない場合はここには`nil`が渡されます。
(WebTransportモードについて詳しくは、[Configuration](https://github.com/xflagstudio/requiem/wiki/Configuration)や[WebTransport](https://github.com/xflagstudio/requiem/wiki/WebTransport)を参照してください。)

**WebTransportモード**の場合は、クライアントからstream_idが2のstreamを通して受け取ったデータを自動的にパースし、`init/2`に渡します。

ここで、`origin`や`path`の値をチェックして、問題があれば切断することが出来ます。

```elixir
@impl Requiem
def init(conn, client) do
  if client.origin == "example.org" && client.path == "/service" do
    my_state = %{}
    {:ok, conn, my_state}
  else
    {:stop, 400, :shutdown}
  end
end
```