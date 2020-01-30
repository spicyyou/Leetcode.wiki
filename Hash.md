# Hash function
: 데이터를 고정된 길이의 데이터로 매핑하는 함수(many-to-one 대응)

## 장점
* 적은 리소스로 많은 데이터를 효율적으로 관리할 수 있다.
* index에 해시값을 사용하며 모든 데이터를 사용하지 않아도 검색과 삽입/삭제를 빠르게 수행할 수 있다. O(1)

## collision
: 해쉬값의 개수보다 많은 키값을 해쉬값으로 변환하기 때문에 서로다른 두 개의 키에 대해 동일한 해시값을낼 수 있다.

## Direct-address table
* 키 개수와 해시테이블 크기가 동일 -> collision 없음
* 메모리 효율성이 떨어짐
* load factor(alpha) < 1

## chaining
* collision을 해결하기 위한 기법
* 한 버킷당 들어갈 수 있는 에트리의 수에 제한을 두지 않음

### Complexity
* 해시테이블 크기 m, 실제 사용하는 키 개수 n, n/m = alpha(load factor)
* insert : O(1)
* search : O(l+alpha) //alpha : 버킷의 요소들 평균

## Open addressing
* 한 버킷당 들어갈 수 있는 엔트리가 하나인 해시테이블
* 메모리문제x, collision O
* 이미 버킷에 값이 있으면 다음 버킷으로 이동

### Probing
* open addressing의 collision을 해결하는 방법으로 삽입, 삭제, 탐색을 수행하기 위해 해시테이블 내 새로운 해시값을 찾는 과정

1. Linear probing
* 최초 해시값에 해당하는 버킷에 다른 데이터가 저장돼 있으면 해당 해시값에서 고정 폭을 옮겨 다음 해시값에 해당하는 버킷에 액세스
* primary clustering 문제에 취약 (특정 해시값 주변 버킷이 모두 채워져 있는 것을 말함)

2. Quadratic probing
* 폭이 제곱수로 늘어난다.
* secondary clustering 문제에 취약 (여러 개의 서로 다른 키들이 동일한 초기 해시값을 갖는 것)

3. double hashing
* 해시값의 규칙성을 없애 clustering을 방지하는 기법

### Complexity
* 해시 테이블에 데이터가 꽉 차지 않는다는 걸 전제로 한다.
* 해시 테이블에 데이터가 어느정도 차게 되면 해시테이블 크기 m을 적절하게 늘려주고 처음부터 다시 해싱하는 것이 좋다.
