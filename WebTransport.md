あとで英語になおす

## WebTransport

コンフィグで、WebTransportモードのon/offを切り替えることができます。

```elixir
config :my_app, MyApp.MyHandler,
  web_transport: true
```

デフォルトはtrueなので、あえてoffにしたいのでなければ設定する必要はありません

WebTransportモードと、そうでないときの挙動の違いは以下になります。

### quic_application_protos

WebTransportモードのときは、quic_application_protosのコンフィギュレーションの値が自動で`wq-vvv-01`に設定されます。

WebTransportモードでない場合は、自分で値を設定しなければなりません。

### IDが2となるStreamの扱い

WebTransportでは、クライアントはIDが2のStreamを作成し、そこでClientIndication(origin, path)を送信する仕様になっています。
requiemをWebTransportモードで動作させている場合は、自動的にこのstreamでの受信データを制御し、ハンドラのhandle_init関数にこのデータを渡します。

