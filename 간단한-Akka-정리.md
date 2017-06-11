
### Akka Actor
1. ActorSystem 만들기
 - Actor를 사욜하기 위해서는 먼저 ActorSystem 객체를 만들어야 한다.
 - ActorSystem
	- 모든 actor는 ActorSystem 내부에서 동작.
	- Actor를 담는 컨테이너
	- Akka 라이브러리가 제공하는 스레드 스케쥴링, 구성파일, 로그 서비스 등을 공유
 - ActorSystem은 ActorSystem의 static 메소드인 create 호출하여 생성
 ```
	ActorSystem actorSystem = ActorSystem.create("TestSystem");
	-> "TestSystem"이라는 이름은 갖는 ActorSystem 객체 생성
 ```
	- ActorSystem 이름 전달하여 생성한다.
	- ActorSystem은 가벼운 객체가 아니어서 하나의 어플리케이션에 하나의 ActorSystem을 사용하는 것이 일반적.
	- 어플리케이션에 여러 ActorSystem이 존재하거나 클러스터에서 사용하는 경우 ActorSystem의 이름이 중요.


2. Actor 만들기
 - Actor는 ActorSystem으로 생성.
 - actorOf() 메소드 : actor를 만들기 위한 팩토리 메소드를 사용하여 actor 생성한다.
 - ActorSystem이 actor를 만들기 위해서는 actorOf() 메소드에 Props와 actor의 이름이 매개변수로 필요.
	- Props : 일종의 구성파일 같은 클래스. 한 번 만들어지면 값을 변경할 수 없어 필요한 곳에서 자유롭게 공유 가능.
	- 생성하는 Actor가 기본 생성자(default constructor)인 경우 actor의 타입만 전달( Props.create(PingActor.class) )
	  생성하려는 Actor의 생성자가 인수를 받아들인다면, create 메소드 두 번째 인자부터 인수를 전달하여야 한다. ( Props.create(PingActor.class, arg1, arg2) )
	- Actor의 이름 : 반드시 고유한 문자열. 동일한 이름을 가진 actor를 생성하면 에러 발생.
 ```
	ActorRef ping = actorSystem.actorOf(Props.create(PingActor.class), "pingActor");
	-> "pingActor"라는 이름을 갖는 PingActor 클래스의 actor 객체 생성
	-> PingActor 클래스의 디폴트 생성자 사용
 ```
 - ActorSystem의 actorOf() 메소드가 생성하는 actor 객체의 타입은 ActorRef 타입. (ActorRef는 Actor/Akka에서 가장 중요한 개념)
 - ActorRef
	- ActorRef는 actor를 가리키는 참조 객체.
	- 모든 actor는 오직 ActorRef 타입에 의해서만 접근 가능 / ActorRef는 actor 객체를 둘러싼 껍질 같은 의미.
	- Actor 클래스(예, PingActor 클래스)에 아무지 많은 public 메소드를 정의해도 실제 사용할 수 있는 것은 Actor 클래스(PingActor 클래스)가 아니라 ActorRef이므로 메소드에 접근할 방법이 없다.
 - PingActor p = new PingActor() -> 이런 방식으로 객체를 생성하면 에러 발생 -> UptypedActor라는 akka의 클래스를 상속하고 있어, 일반적인 객체 생성을 불가능.
 - Actor는 오직 Props를 통해서 만들 수 있고, ActorRef 통하여 접근 가능하다.


3. 장소 투명성 Location Transparency
 - 장소 투명성 : 사용하는 actor가 물리적으로 어디에 존재하는지 알 필요가 없음.
 - 오직 ActorRef만 사용하여 작업하기 때문에 실제 actor 객체가 어디에 있는지 알 필요가 없다.
 - ActorRef에 둘러싸인 actor는 동일한 JVM에 존재할 수 있고, 다른 컴퓨터의 JVM에 존재할 수도 있다. 어디어 존재하든 ActorRef를 사용하는 방식에는 영향을 주지 않는다.
 - 모든 코드가 ActorRef를 대상으로 작성되어 있어, 실제 actor의 물리적인 장소를 자유롭에 이동할 수 있다.


4. 메시지 전송
 - Actor의 메시지 전송 : actor를 만든 다음 그 actor에 메시지를 전송한다.
 - ActorRef는 tell, ask 두 개의 메시지 전달 API 제공
	- ask : Future와 관련된 개념
 - tell : 메시지(message), 발신자(sender) 두 개의 값을 인수로 갖는다.
	- 메시지 : 임의의 자바 객체(Object 타입), 어떠한 타입의 객체도 보낼 수 있다.
	- 발신자 : 반드시 ActorRef 타입. 보통 4가지 형태의 값 사용.
		- getSelf() : actor 자신의 ActorRef 리턴. 메시지를 보내는 actor 자신을 발신자로 정할 때 사용. 가장 일반적인 형태.
		- getSender() : 현재 처리 중인 메시지를 보내온 발신인의 주소를 다음 actor에게 그대로 포워드forward할 때 사용. Actor 사이의 질의-응답 관계를 형성할 때 발신자의 주소를 포워드하는 경우가 있다고 함.
		- 어떤 특정 actor를 가리키는 ActorRef 객체가 있다면 그것을 발신자로 사용 가능. 실제 발신인의 주소를 다른 actor의 주소로 변경하는 것.
		- ActorRef.noSender() : 개념적으로 null에 해당하는 actor 주소를 리턴. 발신인의 주소가 아무 의미가 없는 경우에 사용.
 ```
	ActorSystem actorSystem = ActorSystem.create("TestSystem"); 
	ActorRef ping = actorSystem.actorOf(Props.create(PingActor.class), "pingActor"); 
	ping.tell("start", ActorRef.noSender());
	-> "TestSystem"이라는 이름을 사용하는 ActorSystem과 이를 이용하는 actor를 생성하고 이 actor에 "start"라는 메시지 전달.
 ```


5. 메일박스
 - Actor에 메시지를 전달하면 actor 마다 가지고 있는 메일박스에 저장된다.
 - 전달되는 메시지가 메일박스에 차곡차곡 쌓이고, actor는 그 메시지를 한 번에 하나씩 처리.
 - Akka 라이브러리를 사용할 때 actor의 메일발스를 염두에 두는 것은 메모리 사용량이나 역류back-pressure 등을 고민할 때 뿐.
 - 메일박스에 접근할 수 없으므로 신경쓰는 경우가 거의 업고, 어플리케이션 코드에서 보이지도 않는다.
 - Akka가 제공하는 기본적인 메일 박스는 자바의 ConcurrentLinkedQueue를 이용하여 구현되었는데, 메일박스의 종류에 따라 다른 클래스를 이용하기도 한다.
 - 실전 코드에서는 어플리케이션의 쓰임새에 맞게 최적의 메일박스 타입을 골라서 다양한 속성을 정의하는 것이 필요한 경우도 있다.


6. onReceive 메소드
 - ping.tell("start", ActorRef.noSender()) -> ping actor에 "start" 메시지 전달.
	- 이 메시지는 일련의 과정을 거쳐 Ping actor의 onReceive 메소드에 전달
 - Event driven 방식으로 actor가 메시지를 수신하면 onReceive 메소드를 호출하여 전달 받은 메시지를 처리한다.
 - ActorSystem은 내부에 스레드풀을 보유. 일정한 규칙에 따라 스레드를 actor에 할당하고, 메시지를 처리 후 스레드플로 반납. ActorSystem은 반납된 스레드를 다른 actor에게 할당하는 방식으로 작업.
 - 액터의 수와 스레드의 수 사이에는 불균형이 존재한다. 일반적으로 액터의 수가 훨씬 많다고 보면 맞다고 한다.
 - 메시지를 처리하기 위한 일련의 과정 -> Actor에 스레드가 할당되면 발생하는 일
	1) 메일박스에서 메시지를 하나 꺼낸다.
	2) Actor의 onReceive 메소드를 호출하여 메시지를 인수로 전달.
	3) onReceive의 동작 완료.
	4) 스레드를 반납할 시간이 되었는지를 확인.
	5) 시간이 되었다면 스레드를 반납하고 다음 순서를 기다린다.
	6) 아직 시간이 되지 않았다면 메일박스에서 다음 메시지를 꺼내고 위 과정 반복.
 - 매우 중요한 두 가지 사항
	- 어느 특정한 시점에서 보았을 때 actor의 onReceive 메소드를 호출하는 스레드는 반드시 1개. Akka/Actor 시스템에서 전통적인 멀티스레드 환경문제를 고민하지 않아도 된다.
	- 하지만 actor의 onReceive 메소드를 호출하는 스레드가 영원히 같은 스레드인 것은 아니다. 시점이 달라지면 똑같은 actor의 onReceive 메소드를 실행하는 스레드는 얼마든지 다른 스레드로 달라진다.


7. Actor - 라이프사이클
 - context() : Actor 자신이 실행되는 actor system의 환경이나 ActorContext에 접근할 수 있는 메소드.
 - 모든 actor는 다음과 같은 라이프사이클을 갖는다.
	- 생성 created : Actor 생성.
	- 재시작 restarted :  Actor가 재시작하는 경우는 ActorSystem의 어딘가에서 에러가 발생해 actor 인스턴스가 새로 만들어지는 것을 의미. ActorRef가 내부에 저장된 actor 객체를 버리고, 동일한 객체를 클래스의 생성자를 호출함으로써 actor를 새로 만드는 경우.  Actor를 소비하는 클라이언트 코드는 해당 actor를 둘러싸고 있는 ActorRef만 상대하므로 이러한 재시작 과정이 일어난다는 사실을 알 수 없고, 알 필요도 없다.
	- 멈춤 stopped : Actor 라이프사이클의 최종적인 종료를 의미
 - 모든 actor는 라이프사이클과 관련된 메소드를 다음과 같이 가지고 있다.
	- preStart : 생성자가 완료된 직후에 실행된다.
	- preStop : Actor의 라이프사이클이 완전히 종료하기 직전에 실행된다.
	- preRestart : 재시작이 이루어지기 직전에 실행된다.
	- postRestart : 재시작이 이루어진 직후에 실행된다.

