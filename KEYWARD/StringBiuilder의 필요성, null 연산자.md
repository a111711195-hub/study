# **StringBiuilder의 필요성**
- ### **수정 가능한 버퍼를 미리 두고 내용을 덧붙일 수 있게 해 주는 클래스**
- ### **가변 버퍼 활용: Append, Appendline, Insert 등으로 내부 버퍼에 문자를 채워 넣다가, 최종 결과가 필요할 때 ToString() 으로 한 번만 string 을 만듬**
- ### **할당 및 GC 감소: 반복문이나 로그&텍스트 조립처럼 수정 횟수가 많을 때 중간 문자열 객체가 쌓이는 것을 줄여 가비지 컬렉션(GC) 부담을 낮춤**
- ### **상황에 따른 선택: 문자열을 한두 번만 합치거나 $"점수: (score)" 처럼 간단한 보간에는 오히려 StringBuilder 생성 비용이 더 들 수 있으므로, 수정 횟수가 많을 때 씀**

# **null 연산자(?.)**
- ### **널 조건부 연산자(Null-Conditional Operator)로, 왼쪽 객체가 null 이면 뒷부분(멤버 접근, 메서드 호출, 인덱서 등)을 실행 하지 않고 바로 null 을 반환. Nullable(T?) 이나 참조 형식에서 NullReferenceException 을 피할 때 자주 씀**
- ### **안전한 멤버 접근: player?.Name 처럼 쓰면 player 가 null 일 때 예외 없이 null 을 돌려줌**
- ### **널 병합 연산자(??)와 조합: int hp = player?.Hp ?? 0; 처럼 쓰면 player 가 null 일 때 기본값 0을 안전하게 받을 수 있음**