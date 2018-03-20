# 1. Abstract
- 기존 framework의 비효율성을 해결하기 위하여 등장
- RDD의 장점   
    - **in-memory computation** 
    - **fault-tolerant**

1. in-memory computation
    - memory에서 iterative algorithm과 interactive data mining tool을 효율적으로 빠르게 처리
2. fault-tolerant
    - coarse-grained transformation기반의 restricted form(read-only) 제공
    - *coarse-grained* : 어떠한 프로세스의 각 단계의 실행여부를 세세하게 파악하지 않고, '그냥' 작업을 진행시키는 것
    - *fine-grained* : 프로세스의 각 단계마다 실행여부와 다음 단계를 지시하는 것
    - ex) fine-grained : 한 개의 작업을 시키고, 끝났는지 확인하고, 끝났다면 다음 작업을 지시 

-----

# 2. Introduction
- 기존 분산처리의 문제점
    - 많은 framework들이 cluster의 자원을 사용하게 해주지만, memory를 사용하지는 않음
    - 중간 과정에 놓여있는 data를 'reuse'할 때 비효율적 
    - 왜냐하면, 모든 실행결과를 external stable storage에 저장하므로 data replication, disk I/O, 직렬화 등 작업으로 많은 CPU시간을 소모
    - 이 문제를 해결하기 위한 다양한 framework가 있었지만, 특정 작업(loop of MapReduce)에 대해서만 memory를 사용
    - ex) iterative algorithm(machine learning), interactive data mining(같은 data의 subset을 계속 불러내는 것)

- RDD
    - 보다 많은 작업에서 data를 재사용(중간 결과들을 memory에 저장)
    - 병렬 연산
    - fault-tolerant
    - 작업을 control하여 data placement(RDD를 통한 작업)을 최적화
    - Spark에 RDD를 구현

## 2.1 fault tolerant
- 기존의 fault-tolerant 방식은 저장소에 replicate하거나, 다른 컴퓨터에 data update를 logging하는 것
    - cluster network를 통해 많은 데이터가 이동해야하므로 비용이 비쌈
- **lineage(계보)를 작성하여 해결**
    - coarse-grained transformation
    - 실제 data의 변화를 logging하는 것이 아니라, dataset에 적용되는 연산들을 logging하는 것
    - 만약 RDD에 문제가 생겨도, 이 데이터가 어떻게 연산되어 생성됐는지 알 수 있다면 금방 다시 만들 수 있음 

-----

# 3. RDD
## 3.1 RDD Abstraction
- read-only
    - 수정이 불가능
    - 다른 RDD부터 만들거나, stable storage에서 불러와야 함

- RDD는 항상 data를 materialize(구체화)할 필요 없음
    - 'lineage'를 통하여 어떻게 RDD가 생성되는지에 대한 정보만 충분히 가지고 있으면 됨
    - 문제가 생기면, lineage에 정보를 가져와 다시 RDD를 만들면 되기 때문 

- **transformation**
    - 다른 RDD를 변형하여, 새로운 RDD를 만드는 것
    - **실제로 data를 만드는 것이 아니라 lineage에만 logging함**
    - lineage에 logging하는 것은 pipeline을 만드는 과정
    - map, filter, join 연산 등

- user는 RDD를 통하여 persistence와 partitioning
    - persistence : 재사용할 RDD를 지정하여 memory에 보관가능
    - partitioning : 각 recode(data)의 key를 기준으로 partition하여 cluster로 분배할 수 있음
    
## 3.2 Spark Programming Interface
- Spark에서 RDD는 하나의 객체의 형태로 dataset을 표현
    - transformation 연산은 이 객체의 method

- 처음에는 stable storage에 있는 data에 transformation연산을 통해 RDD를 정의
    - 이후부터는 RDD로부터 새로운 RDD를 만들어낼 수 있음

- **action**
    - lineage에 logging된 transformation연산들을 통하여 만들어진 RDD의 값을 반환하는 연산
    - **즉, lineage에 쓰여있는 transformation 연산들을 실제로 실행하여 실제 data를 만들어내는 연산**
    - **action연산이 발생하기 전까지의 RDD는 그저 lineage에 logging만 되어 있으므로 실제 데이터라고 할 수 없음**
    - 따라서 action연산을 통하여 RDD를 실제로 사용할 수 있음
    - count, collect, save 연산 등

- **lazy execution**
    - Spark는 transformation연산들을 통해 만들어진 RDD를 마지막 action을 통하여서 실제 값을 계산
    - 즉, RDD를 연산하는 것을 미루다가 마지막에 한번에 연산하는 것이므로 lazy하다고 할 수 있음
    - 하지만, 어떻게 만들어지는지 lineage를 통하여 계보가 그려졌으므로 'Execution plan'을 만들 수 있음
    - 따라서 연산의 순서나 자원의 상황을 고려하여 효율적으로 작업을 재구성하거나 배치할 수 있음

- 어떤 RDD를 재사용할지 설정해둬 효율적으로 데이터를 사용할 수 있음
- 기본적으로 RDD는 RAM에 저장되지만, 용량이 부족하면 Disk로 보내짐
    - user가 자율적으로 RAM에 저장하는 우선순위 등 strategy를 짤 수 있음

### 3.2.1 Example: Console Log Mining

## 3.3 Advantages of the RDD Model
## 3.4 Applications Not Suitable for RDDs

-----

# 4. Spark Programming Interface
## 4.1 RDD Operations in Spark
## 4.2 Example Applications
### 4.2.1 Logistic Regression
### 4.2.2 PageRank

-----

# 5. Representing RDDs

-----

# 6. Implementation
## 6.1 Job Scheduling
## 6.2 Interpreter Integration
## 6.3 Memory Management
## 6.4 Support for Checkpointing

-----

# 7. Evaluation
## 7.1 Iterative Machine Learning Applications
## 7.2 PageRank
## 7.3 Fault Recovery
## 7.4 Behavior with Insufficient Memory
## 7.5 User Applications Built with Spark
## 7.6 Interactive Data Mining

-----

# 8. Discussion
## 8.1 Expressing Existing Programming Models
## 8.2 Leveraging RDDs for Debugging

-----

# 9. Related Work

-----

# 10. Conclusion

-----

# 11. Reference
- [https://www.usenix.org/system/files/conference/nsdi12/nsdi12-final138.pdf](https://www.usenix.org/system/files/conference/nsdi12/nsdi12-final138.pdf)
- [http://egloos.zum.com/kwon37xi/v/1419790](http://egloos.zum.com/kwon37xi/v/1419790)
- [https://www.slideshare.net/yongho/rdd-paper-review?qid=4a433eb3-47fc-41bc-b750-a4b3f33c8100&v=&b=&from_search=1](https://www.slideshare.net/yongho/rdd-paper-review?qid=4a433eb3-47fc-41bc-b750-a4b3f33c8100&v=&b=&from_search=1)
- Ybigta Data-Engineering Team