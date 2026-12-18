# TASK

## 태스크 기본 형태

1. 무한 루프 형태
2. 실행 후 스스로를 삭제하는 함수

```c
void YourTask(void *pvParameters);
```

- 태스크 함수는 반환형과 매개변수의 타입을 위와 같이 맞춰서 작성한다.
- 태스크는 실행 후 return하면 안 된다.
- 실습 코드에서는 `main.c`가 스케줄러의 시작을 담당하고, 태스크의 로직은 `TASK.C`에 들어가 있음.
- `static void TaskMain(void const *pvParameters)` — 실습에서 우선순위가 가장 높게 설정된 태스크.

## 태스크 구현 및 파라미터

```c
xTaskCreate(Task1,
            "Task1",
            256,
            NULL,
            TASK_1_PRIO,
            &xHandle1);
```

`xTaskCreate()`는 새로운 태스크 인스턴스를 생성한다. 각 태스크는 다음 두 가지 용도로 RAM을 필요로 한다.

- **TCB(Task Control Block)** — 태스크의 상태 정보를 저장하는 태스크 제어 블록.
- **Stack(스택)** — 태스크가 실행되는 동안 사용하는 독립적인 스택 공간.

### 1. pvTaskCode

- 태스크를 구현한 함수를 가리키는 **함수 포인터(Function Pointer)**이다.

```c
static void Task1(void *pvParameters)
{
    const char *pcTaskName = "Task1";

    (void)pvParameters;

    while (1)
    {
        // Task1 작업
    }
}
```

### 2. pcName

- 태스크를 설명하기 위한 이름이다.
- `xTaskGetHandle()` 함수를 호출하여 태스크의 핸들을 얻을 때도 사용할 수 있다.

### 3. usStackDepth

- 각 태스크는 자신만의 독립적인 스택을 가지며, 태스크가 생성될 때 커널(Kernel)에 의해 할당된다.
- 커널에 해당 태스크의 스택을 얼마나 크게 생성할 것인지 알려주는 값이다.
- **주의:** 이 값의 단위는 Byte가 아닌 Word이다.
- 스택의 바이트 크기는 `size_t` 자료형으로 표현할 수 있는 최댓값을 초과하면 안 된다.

**Stack Size = Stack Depth × Stack Width**

> 왜 Word 단위로 했을까?

FreeRTOS는 스택을 `StackType_t` 단위로 관리하기 때문이다. Cortex-M에서는 1 Word가 4 Byte이므로 스택 깊이를 256으로 설정하면 1024 Byte가 할당된다.

### 4. pvParameters

- 태스크 함수는 `void *`(void 포인터) 자료형의 매개변수를 전달받는다.
- 형변환(Casting)을 통해 다양한 자료형의 데이터 주소를 전달받을 수 있다.

### 5. uxPriority

- 태스크가 실행될 우선순위(Priority)를 정의한다.
- 가장 낮은 우선순위인 0부터 가장 높은 우선순위인 `configMAX_PRIORITIES - 1`까지 할당할 수 있다.

### 6. pxCreatedTask

- 생성되는 태스크의 핸들(Handle)을 외부로 전달받기 위해 사용한다.
- 해당 핸들은 이후 다른 API 함수에서 특정 태스크를 참조하기 위해 사용할 수 있다.
    - 태스크 우선순위 변경
    - 태스크 삭제
    - 태스크 일시 정지
    - 태스크 일시 정지 해제
- 핸들을 사용할 필요가 없으면 `NULL`로 설정할 수 있음.

## 핸들로 태스크 관리

태스크 생성 시 얻은 핸들로 TASK를 관리할 수 있음.

```c
// 선언
TaskHandle_t LEDTaskHandle;

vTaskSuspend(LEDTaskHandle);        // 일시 정지
vTaskResume(LEDTaskHandle);         // 일시 정지 해제
vTaskPrioritySet(LEDTaskHandle, 3);  // 우선순위 변경
vTaskDelete(LEDTaskHandle);         // 태스크 삭제
```

## 우선순위와 vTaskDelay()

코드를 작성하다 A, B 태스크의 우선순위를 A > B로 설정하고, 둘 다 반복문에서 출력한 후 `vTaskDelay(1000)`을 사용함.

- 우선순위가 높은 A가 먼저 실행되고, `vTaskDelay()`를 호출하면서 Blocked 상태로 들어감.
- 그다음 B가 실행되고, B도 `vTaskDelay()`를 호출하면서 Blocked 상태로 들어감.
- 지연 시간이 지나면 다시 Ready 상태가 되며, 둘 다 Ready 상태라면 우선순위가 높은 A가 먼저 실행됨.

그래서 실습에서는 A, B가 번갈아 출력되는 모습을 볼 수 있었음. 만약 `vTaskDelay()`가 없고 A가 계속 실행된다면 우선순위가 높은 A만 출력되고 B는 실행되지 않음. 물론 단일 코어에서 선점형 우선순위 스케줄링을 사용하는 경우임.

`vTaskDelay(1000)`의 단위는 Tick이다. 틱 주파수가 1 kHz일 때 1000 Tick은 1초에 해당한다.

## RTOS Stack

Cortex-M 기반 FreeRTOS에서는 메인 스택(시스템 스택)과 태스크별 스택을 사용한다.

### 메인 스택과 태스크 스택

1. **메인 스택(System Stack, MSP)**
    - 스케줄러가 시작되기 전 초기화 코드와 인터럽트 처리에 사용한다.
    - FreeRTOS가 실행되면 일반 태스크는 각각의 스택을 사용하게 됨.
    - 따라서 메인 스택의 크기를 줄일 수 있지만, ISR에서 사용할 스택 공간은 충분히 확보해야 한다.
2. **태스크 스택(Task Stack, PSP)**
    - 태스크마다 독립적인 스택이 존재한다.
    - 태스크의 지역 변수, 함수 호출 정보, 문맥 전환에 필요한 레지스터 정보 등을 저장한다.
    - 태스크 스택 메모리는 정적 할당(`xTaskCreateStatic()`)과 동적 할당(`xTaskCreate()`)을 사용할 수 있다.

### FreeRTOS Heap과 .bss

> 태스크 스택이 .bss(ZI) 영역에 만들어진다면 일반 Heap 영역은 여전히 사용자의 동적 할당 영역으로 사용하는 건가?

`heap_4.c`의 기본 구성에서는 `ucHeap[]`이라는 정적 배열을 .bss에 확보하고, FreeRTOS가 이 배열 내부를 자체 Heap으로 관리한다. `xTaskCreate()`로 태스크를 생성하면 여기서 TCB와 스택을 동적으로 할당한다.

```text
RAM (heap_4.c 기준)
├─ .data
├─ .bss
│   ├─ 전역 변수, 정적 변수
│   └─ ucHeap[] (FreeRTOS Heap)
│       ├─ Task A의 TCB, Stack
│       ├─ Task B의 TCB, Stack
│       └─ 남은 Heap 공간
├─ 일반 C Heap
└─ 메인 스택 (MSP)
```

즉 일반 C Heap과 FreeRTOS Heap이 따로 존재할 수 있음. 정적 할당을 사용하는 태스크의 스택과 TCB도 자신이 선언한 정적 배열 등에 저장할 수 있다.

### malloc()과 free()

> FreeRTOS에서는 malloc이나 free를 사용하면 동시성 문제가 생길 수 있다고 한다. 그럼 동적 할당을 못 사용하는 건가?

- C 라이브러리의 `malloc()`, `free()`는 스레드 안전성이 보장되지 않는 구현에서 여러 태스크가 동시에 호출하면 Heap 관리 정보가 손상될 수 있다.
- FreeRTOS에서는 `heap_4.c`를 사용할 때 `pvPortMalloc()`과 `vPortFree()`로 자체 Heap을 안전하게 관리할 수 있다.
- 일반 C Heap을 사용하는 `heap_3.c` 방식도 존재한다. 따라서 동적 메모리 할당 자체는 가능하다.

## 부트 코드와 링커 스크립트

### 소프트웨어의 논리적인 메모리 구조

`startup_stm32f429zitx.s`에 있는 `.section .isr_vector`는 벡터 테이블이 들어갈 섹션을 지정한다.

`STM32F429ZITX_FLASH.ld` 같은 링커 스크립트의 `SECTIONS`에서는 각 섹션을 어느 메모리 영역에 배치할지 설정한다. `>FLASH`가 붙어 있으면 Flash에, `>RAM`이 붙어 있으면 RAM에 배치한다.

| 섹션 | 실행 중 위치 | 저장되는 내용 |
| --- | --- | --- |
| `.isr_vector` | Flash | 초기 SP, Reset Handler 및 인터럽트 벡터 테이블 |
| `.text` | Flash | 실행할 기계어 코드 |
| `.rodata` | Flash | 읽기 전용 데이터(Read-only Data) |
| `.data` | RAM | 주로 0이 아닌 초기값을 가진 전역 변수, 정적 변수 |
| `.bss` (ZI) | RAM | 초기값을 지정하지 않았거나 0으로 초기화되는 전역 변수, 정적 변수 |

### .data 초기화와 .bss

> 전역변수의 초기값은 RAM에 기록될 텐데 보드 전원을 제거하면 그 값이 사라지잖아. 그래서 Flash에 초기값을 저장해뒀다가 전원을 넣으면 다시 RAM으로 옮기고 사용하는 거구나.

링커 스크립트에서 `.data`에 `>RAM AT>FLASH`를 지정하면 실행 중 사용할 주소는 RAM에, 초기값이 저장될 주소는 Flash에 배치된다.

```text
Flash                         RAM
┌──────────────────┐          ┌──────────────────┐
│ .isr_vector      │          │ .data            │
│ .text            │     ┌───→│                  │
│ .rodata          │     │    ├──────────────────┤
│ .data init       ├─────┘    │ .bss (zero-fill) │
└──────────────────┘          ├──────────────────┤
                              │ C Heap           │
                              │ ...              │
                              │ Main Stack       │
                              └──────────────────┘
```

이 과정은 `startup.s`의 Reset Handler에서 진행된다.

1. Flash에 저장된 .data의 초기값을 RAM으로 복사한다.
2. RAM의 .bss 영역을 0으로 초기화한다.
3. C 실행 환경의 초기화를 마친 후 `main()`을 실행한다.

### 메인 스택의 시작 주소

```ld
_estack = ORIGIN(RAM) + LENGTH(RAM);
```

`ORIGIN(RAM)`은 RAM의 시작 주소이고, `LENGTH(RAM)`은 RAM의 크기이다. 이를 더하면 RAM 끝 바로 다음 주소가 되며, 메인 스택의 초기 SP 값으로 사용한다. 스택은 높은 주소에서 낮은 주소 방향으로 사용한다.

> 지금까지는 STM32CubeIDE에서 링커 스크립트를 생성해 줬는데, 추후 Cortex-A 같은 환경을 사용할 때는 메모리 시작 주소나 크기 등을 직접 설정해야 하는 경우도 있겠네.
