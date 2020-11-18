# Interaction UI
- 사용자가 약 4번의 터치로 원하는 위치를 찾을 수 있어야한다.
    - 최대한 적은 사용자 입력(터치 수)을 목표
- 데이터베이스의 상태와 관련없이 안정적으로 지도가 표시된다.

# Core Data
- Entity를 어떻게 정의할지 고민하기
- background에서 reload가 되게 하자.
- 복수의 read/write에도 안정적으로 작동 (Thread Safe?)
    - lock을 걸자.

# Animation
- 사용자 입장에서 클러스터링 애니메이션이 자연스럽도록 한다.

# Performance
- 동작 시, 사용자가 불편해하지 않는 성능을 최소 목표로 한다.