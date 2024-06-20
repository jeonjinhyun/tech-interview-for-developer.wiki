# 트리(Tree) 자료구조

트리(Tree)는 계층적 구조를 나타내는 비선형 자료 구조입니다. 트리는 루트(Root) 노드에서 시작하여 하위 노드로 분기되며, 각 노드는 자식(Child) 노드를 가질 수 있습니다. 트리 구조는 파일 시스템, 데이터베이스 인덱스, 네트워크 라우팅 등 다양한 분야에서 활용됩니다.

## 트리의 기본 용어

- **노드(Node)**: 트리의 각 요소를 말합니다. 노드는 데이터와 자식 노드에 대한 참조를 가집니다.
- **루트(Root) 노드**: 트리의 시작 노드로, 부모 노드가 없는 유일한 노드입니다.
- **부모(Parent) 노드**: 하나 이상의 자식 노드를 가지는 노드입니다.
- **자식(Child) 노드**: 다른 노드의 하위에 위치한 노드입니다.
- **형제(Sibling) 노드**: 같은 부모 노드를 공유하는 노드들입니다.
- **리프(Leaf) 노드**: 자식 노드가 없는 노드입니다.
- **서브트리(Subtree)**: 특정 노드를 루트로 하는 트리입니다.
- **높이(Height)**: 루트 노드에서 가장 깊은 리프 노드까지의 경로 길이입니다.
- **깊이(Depth)**: 루트 노드에서 특정 노드까지의 경로 길이입니다.

## 트리의 종류

- **이진 트리(Binary Tree)**: 각 노드가 최대 두 개의 자식 노드를 가지는 트리입니다.
- **이진 탐색 트리(Binary Search Tree, BST)**: 이진 트리의 일종으로, 왼쪽 자식 노드는 부모 노드보다 작고, 오른쪽 자식 노드는 부모 노드보다 큰 값을 가집니다.
- **균형 이진 트리(Balanced Binary Tree)**: 모든 리프 노드의 깊이가 거의 같은 이진 트리입니다. 예: AVL 트리, 레드-블랙 트리.
- **이진 힙(Binary Heap)**: 완전 이진 트리의 일종으로, 부모 노드가 자식 노드보다 크거나(최대 힙) 작습니다(최소 힙).
- **트라이(Trie)**: 문자열을 저장하고 효율적으로 검색하기 위한 트리 구조입니다.
- **N-진 트리(N-ary Tree)**: 각 노드가 최대 N개의 자식 노드를 가질 수 있는 트리입니다.

## 트리의 주요 연산

- **삽입(Insertion)**: 트리에 새로운 노드를 추가합니다.
- **삭제(Deletion)**: 트리에서 특정 노드를 제거합니다.
- **탐색(Search)**: 트리에서 특정 값을 찾습니다.
- **순회(Traversal)**: 트리의 모든 노드를 방문합니다. 순회의 종류로는 전위 순회(Pre-order), 중위 순회(In-order), 후위 순회(Post-order), 레벨 순회(Level-order)가 있습니다.

## 이진 트리의 구현 예제 (Python)

아래는 이진 트리의 기본적인 구현 예제입니다.

```python
class TreeNode:
    def __init__(self, key):
        self.left = None
        self.right = None
        self.val = key

# 전위 순회 (Pre-order Traversal)
def preorder_traversal(root):
    if root:
        print(root.val, end=' ')
        preorder_traversal(root.left)
        preorder_traversal(root.right)

# 중위 순회 (In-order Traversal)
def inorder_traversal(root):
    if root:
        inorder_traversal(root.left)
        print(root.val, end=' ')
        inorder_traversal(root.right)

# 후위 순회 (Post-order Traversal)
def postorder_traversal(root):
    if root:
        postorder_traversal(root.left)
        postorder_traversal(root.right)
        print(root.val, end=' ')

# 트리 생성
root = TreeNode(1)
root.left = TreeNode(2)
root.right = TreeNode(3)
root.left.left = TreeNode(4)
root.left.right = TreeNode(5)

print("전위 순회:")
preorder_traversal(root)

print("\n중위 순회:")
inorder_traversal(root)

print("\n후위 순회:")
postorder_traversal(root)
