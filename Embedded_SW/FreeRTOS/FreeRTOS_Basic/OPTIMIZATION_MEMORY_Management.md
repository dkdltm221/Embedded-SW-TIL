# OPTIMIZATION

2026-12-22

## 인터럽트 성능 최적화

인터럽트가 너무 많이 발생하면 ISR 처리에 CPU 시간을 많이 사용하게 된다.

- 병목 현상 발생
- 네트워크 처리 속도 저하
- 태스크 실행 지연 및 인터럽트 이벤트 누락 가능성 증가

> 인터럽트를 놓치지는 않을 것 같은데? 아, 대기 큐가 꽉 차면 가능하겠다.

주변장치의 FIFO나 이벤트 큐가 가득 차면 데이터가 누락될 수 있다. 또한 인터럽트의 Pending 상태는 요청 횟수를 모두 저장하는 큐가 아니므로, 같은 인터럽트가 처리되기 전에 여러 번 발생하면 일부 이벤트가 누락될 수 있다.

## Deferred Interrupt Processing(지연된 인터럽트 처리)

- 실행 시간이 많이 소요되는 인터럽트 후속 작업을 태스크로 넘겨 실행하는 기법이다.
- ISR의 실행 시간을 가급적 짧게 유지하는 것이 중요하다.
- 태스크의 우선순위가 아무리 높아도 실행 중인 ISR보다 먼저 실행될 수 없다.

### ISR에서 직접 처리하는 경우

```c
char *mdeBuff = (char *)0x75600000;

__interrupt void cdma_isr(void)
{
    memcpy(mdeBuff, sysmem, 64000);  // 강의 예시: 23 ms
}
```

이렇게 하면 복사가 끝날 때까지 ISR이 실행된다. Tick 인터럽트의 우선순위가 낮아 ISR을 선점하지 못한다면 Tick 처리가 지연된다. 예를 들어 Tick 주기가 1 ms인데 ISR이 23 ms 동안 실행되면, 여러 Tick 요청이 하나의 Pending 상태로 합쳐져 실제 경과 시간보다 Tick Count가 적게 증가할 수 있다.

위 코드는 `mdeBuff`가 일반 메모리 버퍼를 가리킨다고 가정한다. 이 경우 `memcpy()`의 대상 주소에는 `volatile` 한정자가 필요하지 않다. `__interrupt`는 컴파일러에 따라 달라질 수 있는 ISR 선언 방식이다.

### 태스크에서 처리하는 경우

```c
__interrupt void cdma_isr(void)
{
    // 주변장치의 인터럽트 플래그 처리
    BaseType_t xYieldRequired = xTaskResumeFromISR(task0Handle);
    portYIELD_FROM_ISR(xYieldRequired);
}

void task0(void *pdata)
{
    while (1)
    {
        vTaskSuspend(NULL);
        memcpy(mdeBuff, sysmem, 4096 * 16);
    }
}
```

`task0`는 태스크 중 우선순위가 가장 높고, `task0Handle`은 생성 시 확보한 핸들이라고 가정한다. CDMA ISR은 `...FromISR()` API를 호출할 수 있는 인터럽트 우선순위여야 한다. ISR에서는 태스크를 재개하고 필요한 문맥 전환을 요청하는 일만 한다. 시간이 오래 걸리는 메모리 복사(4096 × 16 = 65,536 Byte, 64 KiB)는 태스크에서 처리한다.

```text
일반 태스크 실행
 → CDMA 인터럽트 발생
 → CDMA ISR에서 task0 재개 및 문맥 전환 요청
 → task0에서 memcpy() 실행
 → Tick 인터럽트 발생 시 Tick ISR 실행 후 task0 복귀
 → 복사 완료 후 vTaskSuspend(NULL)
 → 일반 태스크 실행
```

> 아, 그래서 Tick 인터럽트에 선점당할 수 있도록 오래 걸리는 작업을 태스크에서 처리하는 거구나.

Tick 인터럽트는 설정된 주기에 따라 독립적으로 발생한다. `memcpy()` 실행 도중에도 인터럽트 처리가 가능하며, `task0`가 가장 높은 우선순위의 실행 가능한 태스크라면 Tick ISR 종료 후 복사 작업을 이어서 실행한다.

> while문이 있으면 계속 복사하는 거 아닌가?

`vTaskSuspend(NULL)`에서 자기 자신을 중단하기 때문에 재개될 때마다 메모리 복사를 한 번 수행하고 다시 대기한다. `while(1)`은 다음 CDMA 인터럽트에도 반복해서 대응하기 위해 필요하다.

**주의!** ISR에서는 `vTaskResume()` 대신 `xTaskResumeFromISR()`를 사용한다. 다만 태스크가 아직 Suspend 상태에 들어가기 전에 인터럽트가 발생하면 재개 요청이 저장되지 않아 이벤트를 놓칠 수 있다. 실제 인터럽트와 태스크 간 동기화에는 Semaphore 또는 Task Notification을 활용하는 방식이 적합하다.

### 성능 최적화 기법

- 전역 변수 선언량, 이를 사용하는 태스크 수와 참조 횟수를 줄인다. 공유 자원에 대한 임계 영역 보호 코드가 늘어나면 오버헤드가 증가할 수 있다.
- 시간이 많이 소요되는 인터럽트 루틴은 가급적 IPC(`xSemaphoreGiveFromISR()` 등)를 활용하여 태스크에서 처리하도록 한다. (Deferred Interrupt Processing)
- 짧은 임계 영역을 보호할 때는 `taskENTER_CRITICAL()`과 `taskEXIT_CRITICAL()`을 활용할 수 있다. 인터럽트 응답 지연에 주의하며, 오래 걸리는 공유 자원 접근은 Mutex 등을 이용한다.
- 빈번하게 호출되는 함수는 필요에 따라 인라인 함수나 인라인 어셈블리로 최적화한다. 인라인 어셈블리는 C 코드 내에 어셈블리 명령어를 직접 작성하는 방식이다.
- 기능 구현 이후 프로세서의 클록 속도를 조절하여 필요한 성능을 만족하는 속도를 결정한다. Idle 태스크의 CPU 점유율을 통해 CPU 여유율을 판단할 수 있다.
- Tick 시간이 일정하게 유지되는지 감시한다. (오실로스코프 또는 로직 애널라이저로 Tick 관련 GPIO 신호 주기 확인)

**중요!** 인터럽트 누락 등 예상한 것과 다른 결과가 나왔다면 반드시 그 원인을 분석해야 한다.

### 우선순위 배정

각 태스크가 담당하는 기능만 보고 우선순위의 경중을 따져서는 곤란하다.

예를 들어 I2C 클록 생성 기능을 구현한 태스크라면, 기능의 이름보다 정확한 타이밍을 얼마나 잘 지켜야 하는지를 고려해야 한다.

본질적으로 단위 작업의 마감 시간(Deadline)이나 요구 응답 시간을 준수할 수 있도록 우선순위를 배정하는 것이 바람직하다.

**중요!** 해당 기능의 구현 단계부터 작업의 마감 시간을 항상 염두에 두고 진행해야 한다. 작업의 실행 시간, 실행 주기, 마감 시간 및 다른 태스크에 의한 지연을 함께 고려한다.

#### 음악 재생과 사용자 입력 예시

음악 재생은 소리가 끊기지 않도록 다음 음원 데이터를 제때 준비해야 한다. 음악 재생의 마감 시간이 0.02초(20 ms), 사용자 입력의 허용 응답 시간이 0.7초(700 ms)라면 음악 재생 태스크에 높은 우선순위를 배정하는 방법을 고려할 수 있다.

> 음악은 계속 들려야 하는데 사용자 입력이 들어갈 틈이 있을까?

CPU가 음악 데이터를 준비하는 시간과 실제 소리가 재생되는 시간은 서로 다르다. DMA 등을 활용하면 음악 데이터가 재생되는 동안 CPU에서 사용자 입력을 처리할 수 있다. 높은 우선순위의 음악 태스크는 필요한 작업을 완료한 후 다음 데이터가 필요할 때까지 Blocked 상태로 대기한다.

실행 시간만으로 우선순위를 결정할 수는 없다. 원래 필기에 적은 사용자 입력 시간 `0.7 ms`가 실제 요구 응답 시간이라면 음악과 사용자 입력의 마감 시간을 다시 비교해야 한다.

## 동적 메모리 관리

동적 메모리의 한계는 반복적인 할당과 해제 과정에서 메모리 단편화가 발생할 수 있다는 점에 있다. 또한 `malloc()`, `free()` 등의 수행 시간을 예측하기 어려울 수 있다.

### FreeRTOS의 Heap 관리 방식

FreeRTOS는 동적 메모리 할당과 해제에 사용할 수 있는 여러 Heap 구현을 제공하며 `pvPortMalloc()`과 `vPortFree()` API를 사용한다. 강의에서 다룬 `heap_1.c`부터 `heap_4.c`까지의 방식에 더해 여러 RAM 영역을 사용하는 `heap_5.c`도 제공한다.

| 구분 | 특징 |
| --- | --- |
| `heap_1.c` | 메모리 할당만 가능하며 해제할 수 없다. 단순한 할당 방식으로 수행 시간을 예측하기 쉽고, 해제로 인한 외부 단편화가 발생하지 않는다. |
| `heap_2.c` | 메모리 할당 및 해제가 가능하지만 인접한 자유 블록을 하나의 큰 블록으로 결합하지 않는다. 일정한 크기의 블록을 반복 할당할 때 활용할 수 있다. |
| `heap_3.c` | 표준 C 라이브러리의 `malloc()`과 `free()`를 사용한다. 스케줄러를 일시 중단하여 다른 태스크가 동시에 할당 함수에 진입하지 않도록 한다. |
| `heap_4.c` | 인접한 자유 블록을 하나의 큰 블록으로 결합하여 메모리 단편화 위험을 줄인다. |
| `heap_5.c` | `heap_4.c`와 유사하지만 물리적으로 떨어진 여러 RAM 영역을 하나의 Heap으로 관리할 수 있다. |

강의에서는 2번이나 4번을 추천함. 일반적으로 다양한 크기의 메모리를 할당하고 해제하는 경우에는 인접 자유 블록을 결합하는 `heap_4.c`가 더 적합하다.

모든 Heap 방식에서 메모리 단편화가 없거나 수행 시간이 일정하게 보장되는 것은 아니다. `heap_4.c`도 사용 중인 메모리로 인해 서로 떨어진 빈 블록까지 결합할 수는 없다. 동일한 크기의 고정 블록을 사용하는 메모리 풀(Memory Pool)은 외부 단편화와 할당 시간의 변동을 줄이는 별도의 관리 방식이다.

## 태스크 간 통신(IPC)

태스크 또는 ISR에서 다른 태스크에게 정보나 이벤트를 전달하고 실행을 동기화할 때 필요하다.

- 공유 전역 변수 — 값을 주고받을 수 있으며, 같은 자원에 대한 동시 접근은 Mutex나 임계 영역 등으로 보호해야 한다.
- 메시지 전송 — 메시지 메일박스, 메시지 큐 등을 사용한다.
- 세마포어 — 상호 배제, 반복 작업의 동기화 및 이벤트 전달에 사용한다.

### 세마포어(Semaphore)

> 이벤트 전달도 동기화에 해당하는 건가?

이벤트가 발생했다는 신호를 세마포어로 전달하고, 해당 이벤트를 기다리는 태스크가 그 신호를 받으면 실행되도록 할 수 있다. 이것이 이벤트 전달을 이용한 동기화의 한 예이다. 공유 자원에 대한 태스크 간 상호 배제에는 소유권과 우선순위 상속을 지원하는 Mutex가 적합하다.

| 구분 | 태스크 | ISR |
| --- | --- | --- |
| 세마포어 얻기(Take) | `xSemaphoreTake()` | `xSemaphoreTakeFromISR()` |
| 세마포어 주기(Give) | `xSemaphoreGive()` | `xSemaphoreGiveFromISR()` |

기존 RTOS에서 사용하는 이름과 비교하면 다음과 같다.

```text
P (proberen) : SemPend == SemTake == SemObtain
V (verhogen) : SemPost == SemGive == SemRelease
```

#### 이진 세마포어(Binary Semaphore)

`xSemaphoreCreateBinary()`로 생성하면 초기 개수는 0이며, `Give`하면 1, `Take`하면 0이 된다.

```c
SemaphoreHandle_t sem_id;
BaseType_t err;

sem_id = xSemaphoreCreateBinary();
if (sem_id == NULL)
{
    printf("xSemaphoreCreateBinary error found\n");
}
else
{
    err = xSemaphoreGive(sem_id);
    if (err != pdPASS)
    {
        printf("xSemaphoreGive error(%d) found\n", (int)err);
    }
}
```

> 위와 같이 항상 예외 처리도 함께 코딩해 주자. 안 해 주면 나중에 오류를 찾기 힘들어짐.

```c
HAL_GPIO_TogglePin(LD3_Port, LD3_pin);
```

특정 코드의 실행 시점을 확인하는 용도로 GPIO 토글을 사용할 수 있다. LED나 오실로스코프, 로직 애널라이저를 통해 실행 여부와 타이밍을 측정할 수 있다.

#### ISR에서 세마포어 사용

```c
BaseType_t xSemaphoreGiveFromISR(SemaphoreHandle_t xSemaphore,
                                 BaseType_t *pxHigherPriorityTaskWoken);
```

> ISR에서는 휴면하면 안 된다고 하는데 왜 이런 함수가 있는 걸까?

`xSemaphoreGiveFromISR()`는 이벤트를 기다리던 태스크의 차단을 해제한다. ISR 자체는 휴면하지 않는다. 태스크에서 `xSemaphoreTake()`에 대기 시간을 지정하면 세마포어를 얻을 수 있을 때까지 Blocked 상태로 대기할 수 있다. ISR용 세마포어 API는 대기 시간을 지정하는 인자가 없으며, 세마포어를 즉시 얻거나 줄 수 없는 경우 실패를 반환한다. Mutex는 ISR에서 사용할 수 없다.

```c
BaseType_t xHigherPriorityTaskWoken = pdFALSE;

BaseType_t err = xSemaphoreGiveFromISR(sem_id, &xHigherPriorityTaskWoken);
portYIELD_FROM_ISR(xHigherPriorityTaskWoken);
```

`err`는 세마포어를 주는 데 성공했는지를 나타내고, `xHigherPriorityTaskWoken`은 더 높은 우선순위의 태스크가 깨어나 문맥 전환이 필요한지를 나타낸다. Cortex-M에서는 필요한 경우 ISR 종료 후 PendSV에서 문맥 전환이 이루어진다.

#### 카운팅 세마포어(Counting Semaphore)

인터럽트가 여러 번 들어왔는데 이벤트 처리 태스크가 아직 실행되지 못하면, 카운팅 세마포어를 통해 대기 중인 이벤트의 개수를 저장할 수 있다.

```c
SemaphoreHandle_t sem_id = xSemaphoreCreateCounting(10, 0);
```

최대 개수 10, 초기 개수 0인 세마포어를 생성하는 예이다. ISR에서 이벤트가 발생할 때마다 Give하여 개수를 증가시키고 태스크에서 Take할 때마다 감소시킨다. 최대 개수를 초과하면 Give에 실패하므로 이벤트 개수를 모두 보존할 수 있도록 최대 개수를 고려해야 한다.

#### 세마포어 삭제

```c
void vSemaphoreDelete(SemaphoreHandle_t xSemaphore);
```

세마포어를 삭제하기 전에 해당 세마포어를 기다리는 태스크의 차단을 해제하고, 태스크나 ISR에서 더 이상 해당 세마포어에 접근하지 않도록 해야 한다. 사용하던 태스크 자체를 모두 삭제할 필요는 없다.

> 가급적 삭제하지 않는 게 좋다. 꼭 세마포어를 삭제해야 하는가? 메모리 용량, 코드 규칙 등을 고려해서 합리적으로 판단하자.

### 참고 개념 — 코루틴(Co-routine)

실행 도중 자발적으로 CPU를 양보하고, 나중에 멈췄던 위치부터 실행을 이어가는 방식이다. FreeRTOS의 코루틴은 하나의 스택을 공유하여 RAM 사용량을 줄일 수 있다.

| 구분 | 일반 태스크 | 코루틴 |
| --- | --- | --- |
| 스택 | 각자 독립적인 스택 사용 | 하나의 스택 공유 |
| 스케줄링 | 선점형 또는 협력형 | 코루틴 간 협력형 |
| RAM 사용량 | 상대적으로 많음 | 적음 |

```text
코루틴 A 실행 → 양보 → 코루틴 B 실행 → 양보 → 코루틴 A 이어서 실행
```

스택을 공유하므로 대기 전후에 값을 유지해야 하는 지역 변수는 별도로 관리해야 하며, 차단 API의 사용에도 제약이 있다. 코루틴은 메모리가 매우 부족한 MCU를 위해 도입되었으며 현대의 FreeRTOS에서는 일반 태스크를 주로 사용한다.
