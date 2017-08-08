# Thread
## Definition
Thread는 Application의 가장 작은 실행단위이며,<br>
각 Application은 최소 하나 이상의 Thread로 구성된다.<br>
각 Thread마다 별도의 Stack이 존재하고,<br>
각 Thread는 같은 Application에 있는 다른 Thread와 독립적으로 동작한다.<br>
Thread끼리는 File Handle이나 Memory 같은 자원을 공유한다.<br>
대부분의 Thread는 System에서 생성하고 관리하며,<br>
이런 Thread를 **Native Thread** 또는 **Kernel-level Thread** 라고 부르며,<br>
Software에서 구현하는 Thread를 **Green Thread**라고 부른다.<br>
Green Thread(이하 Thread)는 보통 멀티코어를 활용할 수 없으며,<br>
동기 입출력 등을 구현하기 어렵다.<br>
동시에 실행시킬 수 있는 **Thread는 Hardware의 Core 개수로 제한**되기 때문에,<br>
OS에서는 스케줄링을 통해 여러 스레드를 잘게 쪼갠 시간 단위로 실행시킨다.<br>
OS에서 아무 때나 Thread의 실행을 멈추고 다른 Thread를 실행시킬 수 있기 때문에 **선점형 Threading**이라고 한다.<br>
**비선점형 Threading(혹은 협력형 모델)**은 어떤 Thread가 멈추고 다른 Thread가 실행되려면,<br>
원래 실행되고 있던 Thread에서 명시적으로 어떤 행동을 해야한다.<br>
다른 Thread가 시작될 수 있도록 한 Thread를 멈추는 것을 **Context Switching**이라고 한다.

## Problem
 1. Data race
    - 여러 Thread가 데이터를 서로 선점하려고 경쟁을 벌이는 현상
 1. Dead Lock
    - 두 Thread가 서로 상대방이 쥐고 있는 자물쇠가 풀리기만을 기다리면서 가로막는 상황
    - 일종의 무한대기 상태
    - 조건
      1. 상호배제(mutual exclusion) : 한 번에 한 프로세스만 공유 자원 사용가능
      1. 점유대기(hold and wait) : 공유 자원에 대한 접근 권한을 가진 프로세스가 양보하지 않고 다른 자원에 대한 권한 요구
      1. 비선점(no preemption) : 프로세스가 다른 프로세스의 자원 접근 권한을 강제로 취소할 수 없음
      1. 순환대기(circular wait) : 두 개 이상의 프로세스가 다른 프로세스가 자원 접근 권한을 기다리는데 그 사이에 cycle이 존재(다음 프로세스가 요구하는 자원을 가지고 있음)
    - 해결
      1. 상호배제 조건 제거
      1. 점유대기 조건의 제거
      1. 비선점 조건의 제거
      1. 순환대기 조건 제거
 1. Busy Wait
    - 대기 중인 Thread가 활성 상태이지만 실제로는 아무것도 하지 않고 있는 상태
    - 자물쇠를 받기 위해 대기 중이지만 대기 중인 Thread를 실행시키고 있음
    - monitor 와 semaphore를 통해 피할 수 있음

# Process
## Definition
Process는 ~~CPU를 사용하기 위한 단위~~ Thread가 Processor를 사용하기 위한 최소의 단위<br>
Process에는 여러개의 Thread가 만들어질 수 있고 최소 1개 이상의 Thread를 가지고 있다.

# Term
 1. monitor
   - 상호 배제 자물쇠(mutual exclusion lock)로 보호되는 루틴의 집합
   - 자물쇠의 획득/해제를 처리해 줌.
   - 비선점형 Thread : 실행 중일 때 자원을 획득하고 자발적으로 끝날 때까지 중지시킬 수 없음.
   - 일종의 자물쇠를 주고 자물쇠를 획득하기 전까지 monitor에 속하는 루틴을 실행할 수 없다.
 1. semaphore
   - 공유자원을 보호하기 위한 자물쇠만 있음.
   - Thread 에서 공유 자원을 사용하려면 자물쇠를 획득해야 함.
   - 자물쇠를 획득/해제를 수동으로 해야 함.
   - 자물쇠를 쥐고 있던 Thread에서 자물쇠를 놓아주는 순간 대기하고 있던 Thread가 자물쇠를 획득함
     - 가장 기본적인 방식이며 이것을 상호배제(mutual exclusion) 줄여서 mutex semaphore라고 함
   - 가장 기본적인 방식 외에도 다양한 방식의 semaphore가 있음.
     1. Counting Semaphore : 정해진 숫자 N이 있어서 최대 N개의 Thread에서 동시에 자원에 접근할 수 있음.
     1. Event Semaphore : 어떤 이벤트가 발생했음을 대기중인 Thread 중 하나 또는 대기중인 모든 Thread에 알림

# Why use the Thread?
 1. CPU 사용률을 향상
 1. 자원의 효율적인 사용
 1. 사용자에 대한 응답성 향상(퍼포먼스 상승)

# What's difference between thread and process?
Process | Thread
----|----
실행되고 있는 프로그램 개체 | process 안에 존재
시스템 자원이 할당되는 독립적인 개체 | heap memory 공유 (별도의 Register와 Stack을 가짐)
각 process는 별도의 주소 공간에서 실행 | process의 특정한 수행 경로
다른 process의 변수나 자료에 접근할 수 없음 | 같은 process의 다른 thread의 변경결과를 즉시 볼 수 있음
다른 process의 자원에 접근하려면 process간 통신(IPC) 사용 |

# Summary
Process | Thread
----|----
독립적으로 존재 | Process에 종속적
OS로부터 작업을 받는 작업의 단위 | Process가 할당받은 자원을 이용하는 실행의 단위
Context Switching의 오버헤드가 큼 | Context Switching의 오버헤드가 Process에 비해 작음
독립적인 자원공간 소유 | Stack memory를 제외한 memory를 공유