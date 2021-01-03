## Hash Table
- `hash`는 내부적으로 배열을 사용하여 저장하기 때문에 빠른 검색속도를 가짐. (Search할 때 고유 인덱스로 접근하므로 O(1)이지만 collision이 일어나므로 항상 O(1)은 아니다.)
- 인덱스로 저장되는 key값이 불규칙 -> 데이터과 연관된 고유한 숫자를 만들어 인덱스로 사용

### Hash Function
- '고유한 인덱스 값을 설정하는 알고리즘'을 `hash method` 또는 `해시 함수(hash function)`라고 하고 이 메소드에 의해 반환된 데이터의 고유 숫자 값을 `hashcode`라고 한다. 저장되는 값들의 key 값을 hash function을 통해서 작은 범위의 값들로 바꿔준다.
- Collision : 서로 다른 두 개의 키가 같은 인덱스로 hashing(hash 함수를 통해 계산됨을 의미)되면 같은 곳에 저장할 수 없게 된다.

#### 좋은 Hash Function이란?
- 일반적으로 좋은 hash function은 키의 일부분을 참조하여 해쉬 값을 만들지 않고 **키 전체를 참조**하여 해쉬 값을 만들어 냄
- Hash function을 무조건 1:1로 만드는 것보다 Collision을 최소화 하는 방향으로 설계 및 **collision을 어떻게 대응할 것인가**가 더 중요
- Collision이 많아질수록 Search에 필요한 Time Complexity가 O(1)에서 O(n)에 가까워짐. -> hashing된 인덱스에 이미 다른 값들이 들어있다면 세 데이터를 저장할 다른 위치를 찾은 후에 저장.

### Resolve Conflict
#### 1. Open Address 방식(개방 주소법)
- 해시 충돌이 발생하면 **다른 해시버킷에 해당 자료를 삽입하는 방식**
> 1. Linear Probing : 순차적으로 탐색하며 비어있는 버킷을 찾을 때까지 계속 진행
> 2. Quadratic Probing: 2차 함수를 이용해 탐색할 위치를 찾는다.
> 3. Double Hashing Probing: 하나의 해쉬함수에서 충돌이 발생하면 2차 해쉬함수를 이용해 새로운 주소를 할당한다. (위 두가지 방법에 비해 연산량이 많음)


