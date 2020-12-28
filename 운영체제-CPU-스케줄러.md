_스케줄링 대상은 Ready Queue에 있는 프로세스들이다._

## FCFS(First Come First Served)
#### 특징
- 먼저 온 순서대로 처리
- 비선점형(Non-Preemptive)스케줄링
- 일단 CPU를 잡으면 CPU burst가 완료될 때까지 반환하지 않음. 할단되었던 CPU가 반환 되었을 때에만 스케줄링이 이루어짐
#### 문제점
- Convoy effect: 소요시간이 긴 프로세스가 먼저 도달하여 효율성을 낮추는 현상이 발생한다.

## SJF(Shortest Job First)
#### 특징
- 다른 프로세스가 먼저 도착했어도 CPU burst time이 짧은 프로세스에게 선 할당
- 비선점형(Non-Preemptive)스케줄링
#### 문제점
- Starvation: CPU 사용시간이 긴 프로세스는 거의 영원히 CPU를 할당 받지 못할 수 있다.