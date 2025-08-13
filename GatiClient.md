### 개요 ###
GatiClient는 서버에 WebSocket으로 접속하여, 수신한 패킷을 라우터(TRouter)에 위임해 처리하는 클라이언트 클래스입니다.

GatiServer와 동일하게 제네릭 라우터를 사용하며, 라우터는 IClientPacketRouter를 구현해야 합니다.
***
### API ###
`public async Task ConnectAsync(string uri)`
* 예: "ws://localhost:5000/ws/"
* 지정된 URI에 WebSocket 연결을 생성하고 수신 루프(RouteLoopAsync) 시작

`public async Task SendAsync<TPacket>(TPacket packet) where TPacket : IPacket`
* 지정된 패킷을 서버로 전송
* TPacket은 IPacket 구현체여야 함
***
### 라우터 규약(IClientPacketRouter) ###
* 자동 등록 규칙
  * 핸들러: [PacketHandler] Attribute가 붙은 private 인스턴스 메서드만 대상
  * 시그니처: (TPacket) 정확히 1개 인자여야 함
  * TPacket: IPacket 상속 + [PacketProtocol] Attribute 보유
***
### 사용 예시 ###
**클라이언트 부팅**
```
GatiClient<TestClientRouter> client = new();
await client.ConnectAsync("ws://localhost:8080/ws/");
```
**라우터 구현 예시**
```
public class TestClientRouter(GatiSocket socket) : IClientPacketRouter(socket)
{
    [PacketHandler]
    private Task HandleResponseTest(ResponseTest packet)
    {
        Console.WriteLine(packet.ResponseCode);
        return Task.CompletedTask;
    }
}
```
**TPacket 예시**
```
[MemoryPackable]
[PacketProtocol(Opcode.RESPONSE_TEST)]
public partial class ResponseTest : IPacket
{
    public ResponseCode ResponseCode { get; set; }
}
```