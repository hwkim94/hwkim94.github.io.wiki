# 1. Abstract
- 기존 framework의 비효율성을 해결하기 위하여 등장
- RDD의 장점   
    - **in-memory computation** 
    - **fault-tolerant**

- in-memory computation
    - memory에서 iterative algorithm과 interactive data mining tool을 효율적으로 빠르게 처리
- fault-tolerant
    - coarse-grained transformation기반의 restricted form(read-only) 제공
    - *coarse-grained* : 어떠한 프로세스의 각 단계의 실행여부를 세세하게 파악하지 않고, '그냥' 작업을 진행시키는 것
    - *fine-grained* : 프로세스의 각 단계마다 실행여부와 다음 단계를 지시하는 것
    - ex) fine-grained : 한 개의 작업을 시키고, 끝났는지 확인하고, 끝났다면 다음 작업을 지시 

# 2. Introduction
- 기존 분산처리의 문제점
    - 많은 framework들이 cluster의 자원을 사용하게 해주지만, memory를 사용하지는 않음
    - 중간 과정에 놓여있는 data를 'reuse'할 때 비효율적 
    - 왜냐하면, 모든 실행결과를 external stable storage에 저장하므로 data replication, disk I/O, 직렬화 등 작업으로 많은 CPU시간을 소모
    - 이 문제를 해결하기 위한 다양한 framework가 있었지만, 특정 작업(loop of MapReduce)에 대해서만 memory를 사용
    - ex) iterative algorithm(machine learning), interactive data mining(같은 data의 subset을 계속 불러내는 것)

- RDD
    - 작업에 상관없이 data를 재사용(중간 결과들을 memory에 저장)
    - 병렬 연산
    - fault-tolerant

# Reference
- [https://www.usenix.org/system/files/conference/nsdi12/nsdi12-final138.pdf](https://www.usenix.org/system/files/conference/nsdi12/nsdi12-final138.pdf)
- [http://egloos.zum.com/kwon37xi/v/1419790](http://egloos.zum.com/kwon37xi/v/1419790)