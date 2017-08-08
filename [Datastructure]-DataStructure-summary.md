# List of contents
1. [LinkedList](#linkedlist)
2. [Stack](#stack)
3. [Queue](#queue)
4. [Tree](#tree)
5. [Heap](#heap)
6. [Graph](#graph)
7. [Summary](#summary)

# LinkedList
- [Sigle LinkedList in Gist](https://gist.github.com/loustler/4862d401e4e9ac82eba372edacee261d)
- [Double LinkedList in Gist](https://gist.github.com/loustler/3c096d3484d4ccf9ce014e9ef9b96146)

# Stack
- [Gist](https://gist.github.com/loustler/a707a07ce80933627f6276d586291d48)

# Queue
- [Gist](https://gist.github.com/loustler/2b780b6b810edff4144303a5b8c6dd33)

# Tree
- [Gist](https://gist.github.com/loustler/2102bf1eb5a8a03af7e26326b52ee5e8)

# Heap

# Graph

# Summary

종류 | 요약 | 사용 예
----|----|----
LinkedList| 단방향과 양방향이 있음.<br>가장 기본적인 자료구조.<br>단방향은 tail에 다음에 이어질 next element를 넣음.<br>양방향은 head에 before element를 넣음 | 1. 다른 자료구조를 구현하는데 자주 사용됨<br>2. 배열을 대체하는 데 사용되기도 함
Stack | LIFO(List In First Out)의 대표적인 예.<br>push와 pop을 이용해서만 자료의 삽입과 삭제가 이루어짐.<br>빨래통을 생각하면 됨(한 쪽으로만 쭉 쌓고 제일 마지막에 넣은 빨래가 제일 먼저 꺼내짐) | 1. 역순문자열 만들기<br>2. 브라우저의 뒤로가기
Queue | FIFO(First In First Out)의 대표적인 예로<br>한 쪽에서는 Out만 실행하고 한 쪽에서는 In만 한다. | 1. 프린터의 출력<br>2. OS의 작업큐<br>
Tree | node로 이루어진 자료구조로 생긴 모양이 마치 나무를 뒤집은 모양과 같이 생김.<br>root 노드가 존재하며 root 노드로부터 자식 노드들이 존재한다.<br>**이진트리(Binary Tree)를 보통 Tree라고 말하기도 함**<br>이진트리일 경우 root보다 작으면 왼쪽, 크면 오른쪽에 삽입하며<br>값에 따라 좌(값이 더 작음), 우(값이 더 큼)로 나뉜다.<br>PreOrder : `RootNode -> LeftNode -> RightNode`<br>InOrder : `LeftNode -> RootNode -> RightNode`<br>PostOrder : `LeftNode -> RightNode -> RootNode` | 1. 파일시스템(directory structure)<br>2. DBMS<br>3. 검색엔진<br>4. 계층 구조를 다루는 곳
Heap | Tree의 종류 중 하나로 많이 사용되는 트리 중 하나<br>보통 이진트리로 노드의 각 자식 값은 자신의 값 이하다<br>(root 노드가 값이 제일 크다는 말)<br>그래서 최대값을 상수시간 `O(1)`에 구할 수 있음(root를 꺼내면 되기 때문)<br> | 1. 우선순위로 정렬을 해야 하는 곳
Graph | 위의 Tree보다 복잡하며 Tree는 Graph의 종류<br>리스트와 행렬 구조 중 하나로 구별됨<br>그러나 한 Node에 여러 부모노드가 있을 수 있어 루프(Cycle)이 생길 수 있음<br>edge는 별도의 정보를 담고 있음<br>단방향 edge가 있는 그래프 => 방향성 그래프<br>양방향 edge가 있는 그래프 => 무방향성 그래프<br> | 1. 객체 사이의 관계 정의나 연결 등에 사용<br>2. 위상정렬<br>