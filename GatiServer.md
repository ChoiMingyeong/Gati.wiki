### 개요 ###
GatiServer는 접속한 클라이언트의 수신 패킷을 라우터(TRouter)에 위임하여 처리합니다.
***
### API ###
`public async Task StartAsync(string prefix)`
* prefix 예: http://localhost:5000/ws/
* 무한 루프에서 클라이언트 연결 수락
***
### 라우터 규약(IServerPacketRouter) ###
* 자동 등록 규칙
  * 핸들러: [PacketHandler] Attribute가 붙은 private 인스턴스 메서드만 대상
  * 시그니처: (ClientSession, TPacket) 정확히 2개 인자여야 함
  * TPacket: IPacket 상속 + [PacketProtocol] Attribute 보유
***
### 사용 예시 ###
**서버 부팅**
```
GatiServer<TestServerRouter> server = new();
await server.StartAsync("http://localhost:8080/ws/");
```
**라우터 구현 예시**
```
public class TestServerRouter : IServerPacketRouter
{
    [PacketHandler]
    private async Task OnRequestTest(ClientSession session, RequestTest packet)
    {
        Console.WriteLine($"{session.ID}:{packet.Message}");
        await session.Send(new ResponseTest());
    }
}
```
**TPacket 예시**
```
[MemoryPackable]
[PacketProtocol(Opcode.REQUEST_TEST)]
public partial class RequestTest : IPacket
{
    public string Message { get; set; } = string.Empty;
}
```