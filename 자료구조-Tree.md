## Tree
- 트리는 계층적 관계(Hierarchical Relationship)을 표현하는 자료구조.(비선형 구조)
#### 트리를 구성하고 있는 요소
<img src="https://t1.daumcdn.net/cfile/tistory/2116B34557D7E5A22C" width=500>

- Node(노드): 트리를 구성하고 있는 각각의 요소
- Edge(간선): 트리를 구성하기 위해 노드와 노드를 연결하는 선을 의미
- Root Node(루트 노드): 트리 구조의 최상위 노드를 의미
- Terminal Node(=Leaf Node, 단말 노드): 하위에 다른 노드가 연결되어 있지 않은 노드
- Internal Node(내부 노드, 비단말 노드): 단말 노드를 제외한 모든 노드(루트노드 포함)



## Binary Tree(이진 트리)
- 루트 노드을 중심으로 두 개의 서브트리로 나누어지며 나눠어진 두 서브트리도 모두 이진트리여야 함
- 트리에서는 각 층별로 숫자를 매겨서 이를 트리의 Level(레벨)이라고 함(루트 노드의 레벨은 0). 트리의 최고 레벨을 가리켜 해당 트리의 height(높이)라고 함.
<img src="https://i.imgur.com/3sUWVY2.png" width=500>

- Perfect Binary Tree(포화 이진 트리): 모든 레벨이 꽉 찬 이진트리를 가리켜 포화 이진 트리라고 한다. 
<img src="https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2FbasuDg%2FbtqBLjK1HJu%2FA1RVGNWfHZ5ixFLS8OcgTk%2Fimg.png" width=500>

- Complete Binary Tree(완전 이진 트리): 위에서 아래로, 왼쪽에서 오르쪽으로 차곡차곡 채워진 이진 트리를 가리켜 완전 이진 트리라고 한다. 
<img src="https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2FbasuDg%2FbtqBLjK1HJu%2FA1RVGNWfHZ5ixFLS8OcgTk%2Fimg.png" width=500>

- Full Binary Tree (정 이진 트리): 모든 노드가 0개 또는 2개의 자식 노드만 갖는 이진트리를 가리켜 정 이진 트리라고 한다.
<img src="https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2FbasuDg%2FbtqBLjK1HJu%2FA1RVGNWfHZ5ixFLS8OcgTk%2Fimg.png" width=500>
