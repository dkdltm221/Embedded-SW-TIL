# TASK와 스택 메모리

2026-12-21

## TASK 스택 메모리

태스크마다 독립적인 스택 메모리를 가지며, 동적 할당과 정적 할당 둘 다 가능하다. 태스크를 생성할 때 필요한 RAM은 TCB와 스택 메모리로 구성된다.

- TCB(Task Control Block) — 태스크의 상태, 우선순위, 스택 포인터 등의 관리 정보를 저장한다.
- 스택 메모리 — 태스크 실행 중 지역 변수, 함수 호출, 문맥 전환 시 저장되는 레지스터 등에 사용된다.

### TCB와 스택의 관계

> TCB 안에 SP가 있는데 왜 스택 메모리를 별도로 할당하는 걸까? 아, TCB에 해당 메모리의 주소만 남겨두는 건가?

TCB에는 실제 스택 메모리를 가리키는 포인터가 들어 있다.

| TCB 멤버 | 역할 |
| --- | --- |
| `pxTopOfStack` | 문맥 전환 시 마지막으로 저장된 SP |
| `pxStack` | 할당된 스택 메모리의 시작 주소(최저 주소) |
| `pxEndOfStack` | 스택의 최고 주소(포트 및 설정에 따라 존재) |

Cortex-M에서는 스택이 높은 주소에서 낮은 주소 방향으로 자란다.

```text
TCB                         태스크 스택 메모리
┌──────────────┐            ┌────────────────┐ 높은 주소
│ pxTopOfStack ├───┐        │ 사용 중인 스택  │
│              │   └───────►├────────────────┤
│              │            │       ↓        │
│ Priority     │            │ 남은 스택 공간  │
│ pxStack      ├───────────►└────────────────┘ 낮은 주소
└──────────────┘
```

문맥 전환 시 해당 태스크의 실행 문맥을 스택에 저장하고, 저장이 끝난 SP 값을 TCB의 `pxTopOfStack`에 기록한다. 해당 태스크가 다시 실행되면 이를 이용해 실행 문맥을 복원한다.

### .bss와 FreeRTOS Heap

`heap_4.c`를 사용하는 일반적인 설정에서는 FreeRTOS Heap이 다음과 같은 정적 배열로 구성된다.

```c
static uint8_t ucHeap[configTOTAL_HEAP_SIZE];
```

이 배열이 `.bss`에 배치되면 동적으로 생성하는 태스크의 TCB와 스택 메모리도 해당 배열 내부에서 할당된다. 정적 할당에 사용하는 초기값 없는 전역 또는 static 스택 배열과 TCB 변수도 일반적으로 `.bss`에 배치된다. 실제 위치는 Heap 구현과 링커 설정에 따라 달라진다.

### 메모리 단편화

빈 메모리 공간이 여러 개의 작은 조각으로 나뉘는 현상이다. 가용 메모리의 총합이 요청 크기보다 크더라도 연속된 빈 공간이 부족하면 메모리 할당에 실패할 수 있다.

동적 할당 시 메모리 단편화를 줄이기 위해 처음부터 끝까지 사용할 태스크는 초기화 단계에서 생성하고, 실행 중 반복적인 생성과 삭제를 줄이는 방법이 있다.

## 정적 메모리 할당과 동적 메모리 할당

### Stack Depth

> 태스크를 생성할 때 이미 depth를 선언해 주는데, 여기서 정적 할당과 동적 할당은 뭐가 다른 걸까?

`depth`는 해당 태스크가 사용할 스택 메모리의 용량을 결정하는 값이다. 단위는 `StackType_t`의 개수(Word)이다.

```text
Stack Size = Stack Depth × sizeof(StackType_t)

Cortex-M 기준
128 Word × 4 Byte/Word = 512 Byte
```

**중요!** 태스크의 실제 스택 사용량은 depth로 할당한 스택 용량을 초과하면 안 된다. 문맥 전환에 필요한 스택 공간까지 고려해야 한다.

### 동적 메모리 할당

`FreeRTOSConfig.h`에서 해당 기능을 활성화한다.

```c
#define configSUPPORT_DYNAMIC_ALLOCATION 1
```

```c
BaseType_t xTaskCreate(TaskFunction_t pxTaskCode,
                       const char * const pcName,
                       const configSTACK_DEPTH_TYPE uxStackDepth,
                       void * const pvParameters,
                       UBaseType_t uxPriority,
                       TaskHandle_t * const pxCreatedTask);
```

```c
TaskHandle_t taskHandle;
xTaskCreate(TaskA, "TaskA", 128, NULL, 1, &taskHandle);
```

함수가 호출되는 시점에 FreeRTOS가 Heap에서 TCB와 depth에 해당하는 스택 메모리를 확보한다. 태스크 생성 성공 시 `pdPASS`를 반환한다.

### 정적 메모리 할당

```c
#define configSUPPORT_STATIC_ALLOCATION 1
```

```c
TaskHandle_t xTaskCreateStatic(TaskFunction_t pxTaskCode,
                               const char * const pcName,
                               const configSTACK_DEPTH_TYPE uxStackDepth,
                               void * const pvParameters,
                               UBaseType_t uxPriority,
                               StackType_t * const puxStackBuffer,
                               StaticTask_t * const pxTaskBuffer);
```

```c
#define STACK_SIZE 128

static StackType_t xStack[STACK_SIZE];
static StaticTask_t xTCB;

// 태스크 생성 코드
TaskHandle_t taskHandle = xTaskCreateStatic(TaskA, "TaskA", STACK_SIZE,
                                             NULL, 1, xStack, &xTCB);
```

개발자가 미리 선언해 둔 `xStack`과 `xTCB`의 주소를 전달한다. `depth`는 스택 배열에서 사용할 용량을 커널에 알려주는 값이므로 실제 배열의 원소 수를 초과하면 안 된다. 스택과 TCB는 태스크가 살아 있는 동안 유효해야 한다.

| 구분 | 동적 할당 | 정적 할당 |
| --- | --- | --- |
| Stack Depth | 128 Word (512 Byte) | 128 Word (512 Byte) |
| 메모리 확보 시점 | 태스크 생성 시 | 전역·static 배열 선언으로 미리 확보 |
| 할당 주체 | FreeRTOS | 개발자 |
| 생성 함수 반환값 | 성공 여부 | 태스크 핸들 |

두 방식 모두 태스크 생성 이후에는 스택 용량이 고정된다. 실행 중 실제 사용량은 함수 호출이나 지역 변수 등에 따라 변한다.

> 아 이해 완료. 그럼 결국 실제 스택 사용량은 depth로 할당한 용량을 넘어가면 안 되겠네.

## 스택 오버플로우(Stack Overflow)

일반적인 메모리 배치에서 Heap이 낮은 주소에서 높은 주소로 자라고 Stack이 높은 주소에서 낮은 주소로 자라면 영역이 충돌할 수 있다.

FreeRTOS에서 태스크 Stack Overflow는 각 태스크에 할당된 스택 메모리의 경계를 벗어나는 현상이다. 전체 RAM이나 FreeRTOS Heap에 빈 공간이 남아 있어도 개별 태스크의 스택 용량을 초과하면 발생한다.

```text
예시: FreeRTOS Heap 내부
높은 주소 ┌─────────────────────┐
           │ Task A Stack 512 B  │
           │       ↓ SP          │
           ├─────────────────────┤ ← Task A 스택 경계(pxStack)
           │ Task B TCB          │ ← 경계를 넘으면 침범할 수 있음
           ├─────────────────────┤
           │ Task B Stack        │
낮은 주소 └─────────────────────┘
```

Cortex-M에서는 SP가 낮은 주소로 이동하므로 TCB에 저장된 `pxStack`을 기준으로 오버플로우를 검사할 수 있다.

### 스택 오버플로우 감지

`FreeRTOSConfig.h`에서 검사 방식을 설정한다.

```c
#define configCHECK_FOR_STACK_OVERFLOW 1
```

| 설정값 | 검사 방법 |
| --- | --- |
| 0 | 검사 비활성화 |
| 1 (Method 1) | 저장된 SP가 유효한 스택 영역의 경계를 넘어갔는지 검사 |
| 2 (Method 2) | Method 1의 SP 검사 및 스택 경계의 패턴 손상 검사(일반적인 Cortex-M 포트 기준) |

검사를 활성화하면 애플리케이션에서 다음 Hook 함수를 구현해야 한다.

```c
void vApplicationStackOverflowHook(TaskHandle_t xTask,
                                   char *pcTaskName);
```

- Method 1 — 문맥 전환 과정에서 태스크의 컨텍스트가 스택에 저장될 때 SP를 검사한다. 이 시점에 스택 사용량이 최대치에 가까워질 수 있다. 비교 연산 위주라 검사 비용이 적다.
- Method 2 — 태스크 생성 시 스택을 특정 패턴(Known Pattern, 일반적으로 `0xA5`)으로 채워 둔다. 스택 경계의 일정 바이트를 검사하여 원래 패턴이 훼손되었는지 확인한다.
- 오버플로우가 감지되면 사용자가 미리 구현한 Hook 함수를 호출한다.

물론 모든 스택 오버플로우를 감지할 수는 없다. 일반적인 소프트웨어 검사는 문맥 전환 시 수행되므로 그 사이 발생한 메모리 침범을 즉시 막을 수 없다.

예를 들어 함수 안에 큰 지역 변수 배열을 생성하고 스택 경계까지 데이터를 기록하면 해당 경계의 패턴이 덮어 쓰여 Method 2에서 감지될 수 있다. 배열 선언만 하고 해당 영역에 실제로 쓰지 않으면 패턴 검사를 통과할 수도 있다.

`uxTaskGetStackHighWaterMark()`로 태스크 생성 이후 관측된 최소 스택 여유량을 확인하여 스택 크기가 충분한지 판단하는 데 활용할 수 있다. 반환값의 단위도 `StackType_t`의 개수이다.

## TASK 일시 중단 및 재개

```c
vTaskSuspend(taskHandle);
vTaskResume(taskHandle);
```

- `vTaskSuspend()` — 태스크를 Suspended 상태로 전환한다. 이 상태에서는 스케줄링 대상에서 제외된다. `NULL`을 전달하면 자기 자신을 중단한다.
- `vTaskResume()` — 일시 중단된 태스크를 Ready 상태로 되돌려 스케줄링 대상에 포함한다. ISR에서는 해당 용도의 `xTaskResumeFromISR()`를 사용한다.

일시 중단된 상태에서 다른 태스크 또는 ISR이 재개해 주지 않으면 계속 Suspended 상태에 머무른다. 다른 태스크와 자원을 기다리며 서로 진행할 수 없는 교착 상태(Deadlock)는 별도의 개념이다.

## 시간 관리

FreeRTOS의 시간 관리 서비스에는 다음 함수들이 있다.

| 함수 | 역할 |
| --- | --- |
| `vTaskDelay()` | 호출한 시점을 기준으로 일정 Tick 동안 태스크 차단 |
| `vTaskDelayUntil()` | 이전 기준 시각을 이용하여 일정 주기로 태스크 실행 |
| `xTaskGetTickCount()` | 스케줄러 시작 이후 현재 Tick Count 반환 |

### Tick과 pdMS_TO_TICKS()

1 Tick의 주기는 `FreeRTOSConfig.h`의 `configTICK_RATE_HZ` 설정에 따라 달라진다.

```text
Tick 주기(ms) = 1000 / configTICK_RATE_HZ

1000 Hz → 1 Tick = 1 ms
 100 Hz → 1 Tick = 10 ms
```

`vTaskDelay()`는 Tick 단위로 값을 받으므로 밀리초를 Tick으로 변환하는 `pdMS_TO_TICKS()` 매크로를 사용한다.

```c
vTaskDelay(pdMS_TO_TICKS(100));
```

> 이 친구가 좋음. 이 친구 많이 사용하셈. 이유는 Tick 주파수에 따라 필요한 Tick 수는 달라지지만 100 ms라는 시간의 의도는 그대로 유지할 수 있기 때문임.

Tick 단위의 시간 해상도와 정수 변환에 따른 오차는 발생할 수 있다.

### vTaskDelay()와 vTaskDelayUntil()의 차이

| 구분 | `vTaskDelay()` | `vTaskDelayUntil()` |
| --- | --- | --- |
| 기준 시각 | 함수 호출 시점 | 이전에 설정된 기상(Wake) 시각 |
| 특징 | 현재 시점부터 상대 지연 | 기준 시각에서 계산한 다음 목표 Tick까지 지연 |
| 용도 | 일정 시간 대기 | 일정 주기로 실행하는 태스크 |

`vTaskDelay()`는 지정한 시간 동안 Blocked 상태가 된다. 그 사이 다른 실행 가능한 태스크가 CPU를 사용할 수 있다. 반복 작업에서 작업에 소요된 시간까지 포함되면 전체 실행 주기가 길어질 수 있다.

`vTaskDelayUntil()`은 일정한 주기로 태스크가 실행될 수 있도록 이전 기준 Tick에 주기를 더해 다음 목표 Tick을 계산한다.

호출 시점 기준의 상대 지연을 사용하면 작업 시간의 영향을 받기 때문에 태스크의 활성화 주기가 항상 일정하게 유지되기 어렵다. `vTaskDelayUntil()`은 절대 Tick 시각을 기준으로 다음 활성화 시점을 계산하기 때문에 작업 시간의 영향을 최소화할 수 있다.

```c
TickType_t xLastWakeTime = xTaskGetTickCount();
const TickType_t xPeriod = pdMS_TO_TICKS(100);

while (1)
{
    // 주기적으로 수행할 작업
    vTaskDelayUntil(&xLastWakeTime, xPeriod);
}
```

예를 들어 작업 시간이 매번 20 ms이고 지연 시간을 100 ms로 설정했다고 가정한다. Tick 주기가 1 ms이고, 다른 태스크로 인한 실행 지연은 없다고 가정한다.

```text
vTaskDelay()      : 0 ms → 120 ms → 240 ms → ...
vTaskDelayUntil() : 0 ms → 100 ms → 200 ms → ...
```

목표 Tick에 도달하면 Ready 상태가 되며, 실제 실행 시점은 우선순위와 다른 태스크의 실행 상태에 따라 늦어질 수 있다. 이미 목표 Tick을 지나쳤다면 해당 호출에서는 차단되지 않는다. 최신 FreeRTOS에서는 지연 여부를 반환하는 `xTaskDelayUntil()`도 사용할 수 있다.

### 문맥 전환이 발생하는 경우

> 태스크 내부(Within Task)에서 왜 문맥 전환이 발생할까? 인터럽트로 인한 문맥 전환도 있지 않나?

- 태스크 내부 — 실행 중인 태스크가 `vTaskDelay()` 등 차단 API를 호출하거나 `taskYIELD()`로 양보를 요청하면 스케줄러가 실행 가능한 태스크를 선택한다.
- 인터럽트 — Tick 인터럽트로 차단된 태스크가 Ready 상태가 되거나, ISR에서 높은 우선순위의 태스크를 깨워 문맥 전환을 요청할 수 있다.

Cortex-M FreeRTOS 포트에서는 일반적으로 실제 문맥 전환을 PendSV 예외에서 수행한다. 문맥 전환 요청이 있더라도 스케줄링 결과에 따라 같은 태스크가 계속 실행될 수 있다.

### 미사용 API 설정

사용하지 않는 선택적 API는 `FreeRTOSConfig.h`의 해당 `INCLUDE_...` 설정을 0으로 두어 커널 코드 크기(주로 Flash)를 줄일 수 있다.

```c
#define INCLUDE_vTaskDelay      1
#define INCLUDE_xTaskDelayUntil 1
```

`vTaskDelayUntil()`에 대응하는 설정명은 FreeRTOS 버전에 따라 `INCLUDE_vTaskDelayUntil` 또는 `INCLUDE_xTaskDelayUntil`이다. 현재 사용하는 커널 버전의 설정을 확인한다.

## 문맥 전환 시 고려할 점

멀티태스킹 환경에서 문맥 전환이 발생할 수 있으므로 다음 개념을 고려해야 한다.

1. 동시성 문제(Concurrency) — 여러 태스크 또는 인터럽트가 같은 자원에 접근할 때 실행 순서에 따라 결과가 달라지는 문제이다.
2. 임계 영역(Critical Section) — 공유 자원에 접근하는 코드 중 다른 실행 흐름의 동시 접근을 막아야 하는 영역이다.
3. 재진입(Reentrancy) — 함수 실행이 끝나기 전에 다른 실행 흐름에서 같은 함수를 호출해도 각 호출이 올바르게 동작하는 성질이다.

### 재진입이 불가능한 함수의 예

```c
int Temp;

void swap(int *x, int *y)
{
    Temp = *x;
    *x = *y;
    *y = Temp;
}
```

전역 변수 `Temp`를 모든 태스크가 공유하기 때문에 함수 실행 중 문맥 전환이 발생하고 다른 태스크가 `swap()`을 호출하면 문제가 생길 수 있다.

```text
Task A: Temp = *x; 실행
        → 문맥 전환
Task B: swap()을 실행하면서 Temp를 덮어 씀
        → Task A로 복귀
Task A: 변경된 Temp를 사용하여 잘못된 값으로 교환
```

### 재진입 문제 해결 방법

```c
void swap(int *x, int *y)
{
    int Temp;

    Temp = *x;
    *x = *y;
    *y = Temp;
}
```

함수 내부의 지역 변수 `Temp`를 사용하면 호출마다 독립적인 임시 저장 공간을 사용한다. 태스크마다 스택이 별도로 할당되어 있으므로 문맥 전환이 발생해도 각 태스크의 지역 변수 값은 유지된다.

공유 자원에 접근해야 한다면 다음 방법으로 동시 접근을 제어할 수 있다.

- Mutex 또는 이진 Semaphore 같은 커널 자원을 사용하여 상호 배제(Mutual Exclusion)를 구현한다.
- 짧은 임계 영역에서는 필요한 인터럽트를 일시적으로 마스킹하여 접근 중 문맥 전환을 방지한다.

지역 변수를 사용하더라도 `x`, `y`가 가리키는 데이터 자체를 여러 실행 흐름에서 동시에 수정한다면 별도의 보호가 필요하다. 공유 변수에 락을 적용하는 방식은 접근을 직렬화하여 동시성 문제를 해결한다.

## 크리티컬 섹션(Critical Section)

```c
taskENTER_CRITICAL();

// 짧은 임계 영역: 공유 자원 접근

taskEXIT_CRITICAL();
```

`taskENTER_CRITICAL()`로 임계 영역에 진입하고 `taskEXIT_CRITICAL()`로 빠져나온다. 두 함수는 서로 짝을 이루어야 하며, 인터럽트 응답 지연을 줄이려면 임계 영역을 최대한 짧게 유지한다.

### STM32 HAL Tick과 FreeRTOS Tick

HAL을 사용하다 보면 `HAL_Delay()`를 사용한 적이 있을 거다. STM32 HAL의 시간 관리용 타이머와 FreeRTOS의 Tick 타이머는 서로 다를 수 있다.

STM32 HAL의 기본 Time Base는 SysTick이지만 FreeRTOS와 함께 사용할 경우 TIM6 등의 다른 타이머로 변경할 수 있다.

| 구분 | 타이머 구성 예 | 용도 |
| --- | --- | --- |
| HAL Tick | TIM6 | `HAL_Delay()`, `HAL_GetTick()` 등 |
| FreeRTOS Tick | SysTick | Tick Count 갱신, 태스크 차단 해제 및 스케줄링 |

`HAL_Delay()`는 HAL Tick 값이 증가할 때까지 대기하고, `vTaskDelay()`는 태스크를 Blocked 상태로 전환하여 다른 태스크가 실행될 수 있게 한다.

### BASEPRI와 인터럽트 우선순위

`taskENTER_CRITICAL()`을 사용한다고 모든 인터럽트가 금지되는 것은 아니다. Cortex-M3/M4 등 BASEPRI 레지스터를 지원하는 일반적인 FreeRTOS 포트에서는 `configMAX_SYSCALL_INTERRUPT_PRIORITY` 값을 BASEPRI에 기록하여 일정 우선순위보다 긴급한 인터럽트는 계속 실행될 수 있도록 한다.

예를 들어 우선순위가 4비트인 STM32에서 모든 우선순위 비트를 선점 우선순위로 사용하고, `configLIBRARY_MAX_SYSCALL_INTERRUPT_PRIORITY`가 5인 경우를 가정한다.

```c
#define configLIBRARY_MAX_SYSCALL_INTERRUPT_PRIORITY 5
#define configMAX_SYSCALL_INTERRUPT_PRIORITY \
    (configLIBRARY_MAX_SYSCALL_INTERRUPT_PRIORITY << (8 - configPRIO_BITS))
```

```text
configPRIO_BITS = 4
BASEPRI에 기록되는 값 = 5 << (8 - 4) = 0x50
```

| NVIC 우선순위 | 긴급도 | 임계 영역 진입 시 | ISR에서 FreeRTOS API 호출 |
| --- | --- | --- | --- |
| 0~4 | 높음 | 허용 | 불가 |
| 5~15 | 상대적으로 낮음 | 마스킹 | `...FromISR()` 사용 가능 |

Cortex-M의 인터럽트 우선순위는 숫자가 작을수록 높고, FreeRTOS의 태스크 우선순위는 숫자가 클수록 높다.

SysTick과 PendSV 같은 시스템 예외의 우선순위는 System Handler Priority Register(SHPR)에서 관리한다. 일반적으로 FreeRTOS는 SysTick과 PendSV에 가장 낮은 인터럽트 우선순위를 설정한다. 임계 영역에서는 두 예외도 마스킹되므로 태스크 문맥 전환이 지연된다.

**중요!** 0~4처럼 마스킹되지 않는 인터럽트는 계속 실행될 수 있으며 FreeRTOS API 호출이 허용되는 우선순위 범위를 벗어나기 때문에 `...FromISR()` 함수도 호출하면 안 된다. 이런 ISR과 공유하는 자원은 BASEPRI를 사용하는 임계 영역만으로 충분히 보호할 수 없다.

### 임계 영역 내부에서 Delay 사용 시 주의점

```c
taskENTER_CRITICAL();

// vTaskDelay(pdMS_TO_TICKS(100));  // 잘못된 사용
// HAL_Delay(100);                 // HAL Tick이 마스킹되면 멈출 수 있음

taskEXIT_CRITICAL();
```

- `vTaskDelay()`는 현재 태스크를 Blocked 상태로 전환하고 다른 태스크가 실행되도록 한다. 임계 영역에서는 문맥 전환을 정상적으로 수행할 수 없으므로 잘못된 동작이나 assert 실패가 발생할 수 있다.
- `HAL_Delay()`는 HAL Tick 인터럽트에 의존하므로 해당 인터럽트까지 마스킹되면 Tick이 증가하지 않아 대기 루프를 탈출하지 못할 수 있다. HAL Tick 인터럽트가 마스킹되지 않는 높은 우선순위라면 계속 증가할 수 있다.

임계 영역 내부에서는 FreeRTOS API 호출을 피하고 필요한 공유 자원 접근을 마친 다음 지연이나 차단 서비스를 사용한다. ISR에서는 `taskENTER_CRITICAL_FROM_ISR()`와 `taskEXIT_CRITICAL_FROM_ISR()`를 사용한다.

### TCB의 조건부 컴파일

`TCB_t` 구조체의 일부 필드는 조건부 컴파일로 구성되어 있다. 사용하지 않는 기능을 비활성화하면 해당 필드가 제거되어 태스크마다 사용하는 TCB의 크기를 줄일 수 있다.

예를 들어 `configUSE_MUTEXES`와 `configGENERATE_RUN_TIME_STATS` 설정에 따라 우선순위 상속 관련 필드와 실행 시간 통계 관련 필드를 포함하는지 달라진다.

태스크 문맥 전환 시 현재 태스크의 실행 문맥을 스택에 저장하고 TCB의 `pxTopOfStack`에 SP 값을 기록한 뒤, 다음 태스크의 TCB를 통해 복원한다.

## Idle 태스크의 특징

1. 실행할 다른 태스크가 없을 때 실행된다.
2. 태스크 우선순위가 가장 낮다(`tskIDLE_PRIORITY = 0`).
3. 불사신 — 스케줄러가 자동 생성하며 애플리케이션에서 삭제하거나 일시 중단하면 안 된다.
4. 휴면하지 않는다(바쁘다) — 기본적으로 반복 실행하며 Blocked 상태에 들어가면 안 된다. 설정에 따라 Tickless Idle에서 CPU를 저전력 상태로 진입시킬 수 있다.

> 이렇게 봤을 때 참 쓸모없어 보인다. 왜 사용하는 걸까?

- 항상 실행 가능한 태스크를 하나 이상 유지한다.
- 삭제된 태스크 중 Idle 태스크의 정리 대상으로 남은 TCB와 스택 등 커널 자원을 정리한다.
- Idle Hook을 사용하여 CPU 여유 시간 측정이나 저전력 모드 진입에 활용할 수 있다.

### Idle 태스크를 이용한 CPU 사용률 측정

> CPU가 노는지 안 노는지 어떻게 알 수 있을까? `mips`와 `MAX_IDLE_CNT`는 어떤 값이고 어떻게 구하는 걸까?

필기의 계산식은 일정 시간 동안 Idle 태스크가 얼마나 반복 실행되었는지 측정하여 CPU의 여유율과 사용률을 추정하는 방식으로 이해할 수 있다.

| 항목 | 의미 |
| --- | --- |
| `MAX_IDLE_CNT` | 같은 측정 시간 동안 CPU가 거의 전부 Idle 상태일 때 얻은 최대 Idle 반복 횟수(기준값) |
| `mips` | 실제 작업 실행 중 동일한 측정 시간 동안 얻은 Idle 반복 횟수로 해석할 수 있는 변수 |

일반적으로 MIPS(Million Instructions Per Second)는 초당 백만 명령어 실행 수를 나타내는 성능 단위이다. 여기서 `mips`가 Idle 반복 횟수인지, Idle 반복 횟수를 환산한 값인지는 강의 실습 코드의 변수 정의를 확인해야 한다. 위 계산식에서 두 값의 단위와 측정 구간은 같아야 한다.

```text
CPU 여유율(%) = (mips / MAX_IDLE_CNT) × 100
CPU 사용률(%) = ((MAX_IDLE_CNT - mips) / MAX_IDLE_CNT) × 100
```

Idle 반복 횟수로 측정하는 예는 다음과 같다.

```c
// FreeRTOSConfig.h
#define configUSE_IDLE_HOOK 1
```

```c
#include <stdint.h>

static volatile uint32_t idleCnt = 0;

void vApplicationIdleHook(void)
{
    idleCnt++;
}
```

1. 다른 태스크가 거의 실행되지 않는 상태에서 1초 동안의 `idleCnt` 증가량을 측정하여 `MAX_IDLE_CNT` 기준값을 구한다.
2. 실제 태스크들을 실행하면서 동일하게 1초 동안의 `idleCnt` 증가량을 측정하여 `mips`에 해당하는 값을 구한다.
3. 두 값을 비교하여 CPU 여유율과 사용률을 계산한다.

예를 들어 1초 동안 Idle 태스크만 거의 실행했을 때 1,000,000회, 실제 작업을 수행할 때 400,000회 증가했다고 가정한다.

```text
MAX_IDLE_CNT = 1,000,000회/1초
mips         =   400,000회/1초

CPU 여유율 = (400,000 / 1,000,000) × 100 = 40%
CPU 사용률 = ((1,000,000 - 400,000) / 1,000,000) × 100 = 60%
```

Idle 반복 횟수는 한 번의 반복을 실행하는 데 걸리는 CPU 시간에 영향을 받으므로 동일한 클록, 코드, 최적화 설정 및 측정 구간에서 비교해야 한다. Tickless Idle이나 저전력 진입을 사용하면 단순 반복 횟수로 여유 시간을 추정하기 어렵다.

FreeRTOS에서는 실행 시간 통계 기능(`configGENERATE_RUN_TIME_STATS`)을 설정하고 별도 시간 카운터를 제공하여 Idle 태스크의 실행 시간 비율을 얻는 `ulTaskGetIdleRunTimePercent()`도 사용할 수 있다. 이를 CPU 여유율의 근사치로 해석하려면 같은 Idle 우선순위의 다른 태스크가 실행되지 않는 등의 조건을 고려해야 한다.


## 인터럽트 처리

### 인터럽트 처리 과정

FreeRTOS를 사용하는 Cortex-M에서 인터럽트가 발생하면 다음과 같은 과정을 거친다.

```text
인터럽트 요청(Pending)
        ↓
NVIC Enable, 인터럽트 마스크 및 우선순위에 따른 예외 진입 조건 확인
        ├─ 진입 불가 → Pending 상태로 대기
        ↓ 진입 가능
Vectoring(벡터 테이블 참조) + Context Saving(레지스터 저장)
        ↓
ISR Body(인터럽트 서비스 루틴 실행)
        ↓
태스크 문맥 전환이 필요한가?
        ├─ No  → Context Restore → 기존 태스크로 복귀
        └─ Yes → PendSV → 다음 태스크의 문맥 복원 → 다음 태스크 실행
```

- 인터럽트가 Enable 상태이더라도 `taskENTER_CRITICAL()` 등에 의해 마스킹되어 있다면 바로 실행될 수 없다. 마스킹이 해제되고 예외 진입 조건이 충족되면 ISR이 실행된다.
- Cortex-M에서는 예외 진입 시 하드웨어가 기본 레지스터를 스택에 저장하면서 벡터 테이블에서 ISR의 시작 주소를 가져온다. 두 동작은 병렬로 진행될 수 있다.
- ISR 종료 시 다른 태스크를 실행해야 하는 경우 일반적인 Cortex-M FreeRTOS 포트에서는 PendSV를 통해 실제 태스크 문맥 전환을 수행한다. 다른 예외 요청이 없다면 기존 태스크 또는 선택된 태스크의 문맥을 복원한다.

> 인터럽트 우선순위는 Vectoring에서 이미 판별될 것 같은데, ISR 종료 시 선점 여부를 판별하는 이유는 뭘까?

NVIC가 ISR 진입 전에 판단하는 것은 **인터럽트의 우선순위**이다. ISR에서 대기 중이던 태스크를 Ready 상태로 만들면 스케줄러는 새로 준비된 태스크의 **태스크 우선순위**를 확인하여 문맥 전환이 필요한지 판단한다.

### 선점 구현(1) — Tick 인터럽트에서 선점

`configUSE_PREEMPTION = 1`이고, `airTask`의 우선순위가 현재 실행 중인 태스크보다 높다고 가정한다.

1. 센서 인터럽트에서 대기 중이던 `airTask`를 Ready 상태로 깨워 주는 일만 한다.
2. 센서 ISR이 종료되면 기존 태스크로 복귀한다.
3. 다음 Tick 인터럽트에서 스케줄러가 `airTask`로 문맥 전환한다.

```text
기존 Task ──► 센서 ISR ──► 기존 Task ──► Tick ISR → PendSV → airTask
                   │                     ↑
                   └── airTask Ready ─────┘
```

다른 스케줄링 이벤트가 발생하면 Tick 인터럽트 이전에도 문맥 전환될 수 있다. 그렇지 않으면 다음 Tick까지 기다려야 하므로 태스크 실행의 응답 지연이 발생한다.

### 선점 구현(2) — 센서 인터럽트에서 선점 요청

1. 센서 인터럽트에서 `airTask`를 Ready 상태로 깨운다.
2. `airTask`가 현재 태스크보다 우선순위가 높으면 ISR에서 문맥 전환을 요청한다.
3. 센서 ISR 종료 후 PendSV에서 문맥 전환하여 `airTask`를 실행한다.

```text
기존 Task ──► 센서 ISR ──► PendSV ──► airTask
                   │
                   └── airTask Ready + 문맥 전환 요청
```

예를 들어 `airTask`가 태스크 알림(Task Notification)을 기다리고 있다면 다음과 같이 구현할 수 있다. 센서 ISR의 우선순위는 FreeRTOS의 `...FromISR()` API 호출이 허용되는 범위에 있어야 한다.

```c
// 센서 ISR 내부
BaseType_t xHigherPriorityTaskWoken = pdFALSE;

vTaskNotifyGiveFromISR(airTaskHandle, &xHigherPriorityTaskWoken);
portYIELD_FROM_ISR(xHigherPriorityTaskWoken);
```

`vTaskNotifyGiveFromISR()`는 더 높은 우선순위의 태스크가 깨어난 경우 `xHigherPriorityTaskWoken`을 `pdTRUE`로 설정한다. `portYIELD_FROM_ISR()`는 이 값을 이용하여 필요한 문맥 전환을 요청한다. Cortex-M에서는 ISR이 끝나고 PendSV가 실행될 수 있는 시점에 실제 문맥 전환이 이루어진다.

### Tick 주기에 따른 선점 기회

| Tick 주기 | Tick 주파수 | 10 ms 동안의 Tick 인터럽트 횟수 |
| --- | --- | --- |
| 1 ms | 1000 Hz | 10회 |
| 10 ms | 100 Hz | 1회 |

1 ms의 Tick 주기를 사용하면 10 ms 주기에 비해 Tick 기반 스케줄링 기회가 10배 많다. 선점 구현(1)에서 다른 스케줄링 이벤트가 없다면 다음 Tick까지의 대기 시간도 최대 약 1 ms 또는 10 ms로 달라진다. 실제 응답 시간에는 ISR, 문맥 전환, 인터럽트 마스킹 등의 지연이 추가될 수 있다.

Tick 주기를 줄이면 시간 해상도가 높아지지만 Tick 인터럽트 처리에 소비하는 CPU 시간도 증가한다. 매 Tick마다 반드시 다른 태스크로 문맥 전환이 발생하는 것은 아니다.

### 어느 선점 구현이 더 나은가?

센서 이벤트에 빠르게 대응해야 하는 경우 **선점 구현(2)**가 유리하다. 높은 우선순위의 `airTask`를 깨우고 문맥 전환까지 요청하면 다음 Tick을 기다리는 시간을 줄일 수 있기 때문이다.

센서 ISR에서는 필요한 이벤트 처리와 태스크 깨우기만 짧게 수행하고 실제 센서 처리 작업은 `airTask`에서 수행한다. 이렇게 하면 Tick 주기를 무조건 줄이지 않아도 높은 우선순위의 태스크를 빠르게 활성화할 수 있다.
