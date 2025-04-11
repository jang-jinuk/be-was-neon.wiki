### Java Thread Pool 동작 순서

<img width="1000" alt="Screenshot 2025-04-11 at 11 45 47 AM" src="https://github.com/user-attachments/assets/e8212db3-65d8-4335-9ae3-a8fa6fc94912" />



### **1. Task Submitter가 작업 제출**
- 애플리케이션에서 `submit()` 또는 `execute()` 메서드를 호출하여 작업을 전달합니다.
  ```java
  ExecutorService executor = Executors.newFixedThreadPool(2);
  executor.submit(() -> System.out.println("작업 실행"));
  ```

### **2. Task Queue에 작업 추가**
- 작업은 먼저 Task Queue에 추가됩니다.
- 만약 idle 상태의 스레드가 있다면, Task Queue에서 즉시 작업을 꺼내 처리합니다.
- 모든 스레드가 바쁜 상태라면, 작업은 큐에 대기하게 됩니다.


### **3. Thread Pool에서 작업 처리**
- Thread Pool 내의 워커 스레드(Worker Threads)가 Task Queue에서 작업을 꺼내 실행합니다.
- 각 워커 스레드는 다음과 같은 순서로 동작합니다:
  - idle 상태에서 대기.
  - Task Queue에서 작업을 가져옴.
  - 작업 실행(`Runnable.run()` 또는 `Callable.call()` 호출).
  - 작업 완료 후 다시 idle 상태로 돌아감.


### **4. 새로운 스레드 생성 (필요 시)**
- 만약 Task Queue가 가득 차고 모든 스레드가 바쁘다면, Thread Pool은 새로운 스레드를 생성하여 작업을 처리합니다.
- 이때 생성되는 스레드는 최대 풀 크기(`maximumPoolSize`)까지 증가할 수 있습니다.

### **5. 작업 완료 후 결과 반환**
- `submit()` 메서드를 통해 제출된 작업은 `Future` 객체를 반환하며, 결과를 비동기로 확인할 수 있습니다:
  ```java
  Future<Integer> future = executor.submit(() -> {
      Thread.sleep(1000);
      return 42;
  });
  System.out.println("결과: " + future.get()); // 결과 대기 및 출력
  ```

### **6. Idle 상태로 복귀**
- 워커 스레드는 작업이 완료되면 다시 idle 상태로 돌아갑니다.
- Task Queue에 대기 중인 다른 작업이 있다면 이를 처리합니다.


### **7. Thread Pool 종료 (Shutdown)**
- 애플리케이션이 종료되거나 더 이상 작업이 없으면 `shutdown()` 또는 `shutdownNow()`를 호출하여 Thread Pool을 종료합니다.
  ```java
  executor.shutdown();
  ```


