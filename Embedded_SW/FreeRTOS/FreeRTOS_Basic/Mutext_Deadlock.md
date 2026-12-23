# 뮤텍스(Mutex)

2026-12-23

## Priority Inversion(우선순위 역전)

- 높은 우선순위의 태스크가 낮은 우선순위의 태스크가 점유한 공유 자원을 기다리며 Blocked 상태에 빠지는 현상이다.
- 이때 중간 우선순위의 태스크가 낮은 우선순위의 태스크를 선점하면 자원 해제가 지연되어 높은 우선순위 태스크의 대기 시간이 더욱 길어질 수 있다.

```text
낮은 우선순위 태스크 L: 자원 획득
높은 우선순위 태스크 H: 자원 획득 시도 → Blocked
중간 우선순위 태스크 M: L을 선점하여 실행
                        → L의 자원 해제가 지연됨
                        → H도 계속 기다림
```

## Priority Inheritance(우선순위 상속)

Priority Inversion으로 인한 대기 시간을 줄이기 위한 기법이다.

높은 우선순위 태스크가 공유 자원을 기다리며 Blocked 상태에 있는 동안, 그 자원을 점유한 낮은 우선순위 태스크의 우선순위를 대기 중인 높은 우선순위 태스크의 수준까지 일시적으로 올린다.

이를 통해 낮은 우선순위 태스크가 중간 우선순위 태스크에 선점되는 것을 방지하고 자원을 빠르게 해제하도록 한다. FreeRTOS의 Mutex는 보유 중인 Mutex를 모두 반환하면 상속받은 우선순위를 원래 우선순위로 복원한다.

우선순위 상속은 우선순위 역전의 영향을 줄이지만, 여러 공유 자원을 서로 기다리는 Deadlock(교착 상태)까지 방지할 수는 없다.

```text
Task A: Mutex 1 획득 → Mutex 2 대기
Task B: Mutex 2 획득 → Mutex 1 대기
```

서로 상대방이 점유한 자원이 해제되기를 기다리므로 두 태스크 모두 작업을 진행하지 못한다.

### 우선순위 천장(Priority Ceiling Protocol, PCP)

각 공유 자원에 해당 자원을 사용하는 태스크 중 가장 높은 우선순위를 천장(Ceiling)으로 지정한다.

- 기본 PCP는 자원 획득 가능 여부를 다른 태스크가 점유 중인 자원의 천장과 비교하여 판단한다.
- 즉시 우선순위 천장(Immediate Priority Ceiling)은 태스크가 자원을 획득하는 즉시 해당 자원의 천장 수준까지 우선순위를 올린다.
- 단일 프로세서의 고정 우선순위 스케줄링 환경에서 정해진 자원 획득 규칙을 준수하면 Deadlock 및 연쇄 블로킹을 방지할 수 있다.

FreeRTOS의 일반 Mutex는 우선순위 상속을 기본적으로 지원하며, PCP는 별도의 자원 접근 프로토콜이다.

## 그래서 상호 배제 세마포어(Mutex)가 무엇인가?

Mutex는 하나의 태스크만 공유 자원을 점유할 수 있도록 하는 동기화 객체이다. FreeRTOS에서는 이진 세마포어와 유사한 API를 사용하면서 소유권과 우선순위 상속 기능을 제공한다.

| 동작 | 역할 |
| --- | --- |
| `xSemaphoreTake()` | Mutex 획득 및 공유 자원 점유 |
| `xSemaphoreGive()` | Mutex 반환 및 공유 자원 해제 |

**중요!** Mutex는 획득한 태스크가 직접 반환해야 한다. ISR에서는 Mutex를 사용할 수 없다.

### 뮤텍스 설정 상수

```c
// FreeRTOSConfig.h
#define configUSE_MUTEXES 1
#define configSUPPORT_DYNAMIC_ALLOCATION 1
```

### 뮤텍스 서비스 — xSemaphoreCreateMutex()

뮤텍스 생성 시 상태와 소유권을 관리하기 위한 일정량의 RAM을 사용한다. `xSemaphoreCreateMutex()`는 FreeRTOS Heap에서 해당 메모리를 할당하며, 정적 할당 방식인 `xSemaphoreCreateMutexStatic()`을 이용해 개발자가 직접 메모리를 제공할 수도 있다.

```c
SemaphoreHandle_t xSemaphoreCreateMutex(void);
```

사용 예시

```c
SemaphoreHandle_t xSemaphore = NULL;

// 사용하는 태스크가 실행되기 전에 호출
void initMutex(void)
{
    xSemaphore = xSemaphoreCreateMutex();
    if (xSemaphore == NULL)
    {
        // Heap 메모리 부족 등에 대한 오류 처리
    }
}

void vAnotherTask(void *pvParameters)
{
    if (xSemaphore != NULL)
    {
        if (xSemaphoreTake(xSemaphore, 10) == pdTRUE)
        {
            // Mutex 획득 성공, 공유 자원에 접근 가능
            xSemaphoreGive(xSemaphore);
        }
        else
        {
            // 10 Tick 동안 기다렸으나 Mutex 획득 실패
        }
    }

    vTaskDelete(NULL);
}
```

`xSemaphoreTake(xSemaphore, 10)`의 두 번째 인자는 최대 대기 시간이며 단위는 Tick이다. 이미 Mutex가 사용 중이면 최대 10 Tick까지 Blocked 상태로 대기한다. `xSemaphoreTake()`에 성공한 경우에만 공유 자원에 접근하고, 작업이 끝나면 Mutex를 반환한다.

## 멀티프로세서 환경에서의 상호 배제 문제(SMP)

SMP(Symmetric Multiprocessing, 대칭형 다중 처리)는 여러 프로세서 또는 코어가 공유 메모리를 사용하며 각자의 작업을 실행하는 구조이다.

FreeRTOS는 초기에는 싱글코어 기반으로 설계되었으며 현재는 SMP를 지원하는 포트에서도 사용할 수 있다. 멀티코어 시스템을 개발할 때는 SMP를 지원하는 Zephyr RTOS도 선택지로 고려할 수 있다.

단일 코어 환경에서는 인터럽트를 마스킹하여 문맥 전환을 막는 방식으로 임계 영역을 보호할 수 있다. SMP 환경에서는 한 코어의 인터럽트를 마스킹해도 다른 코어는 계속 실행되므로 코어 간 상호 배제가 필요하다.

> 뮤텍스로 임계 영역을 보호하면 되는 거 아닌가? 왜 버스를 막는 방식을 사용하는 걸까?

SMP에서도 모든 태스크가 동일한 Mutex를 사용하면 공유 자원을 보호할 수 있다. 이때 Mutex 자체를 획득하는 과정에서도 두 코어가 동시에 접근할 수 있다는 문제가 있다.

가령 공유 메모리에 `lock` 변수가 있고 `0`이면 UNLOCKED, `1`이면 LOCKED라고 가정한다.

```c
if (lock == 0)
{
    lock = 1;
    // 임계 영역 실행
}
```

| Core 0 | Core 1 |
| --- | --- |
| `lock` 읽기 → 0 | `lock` 읽기 → 0 |
| `lock = 1` 저장 | `lock = 1` 저장 |
| 임계 영역 진입 | 임계 영역 진입 |

두 코어가 모두 잠금 획득에 성공했다고 판단할 수 있다. 일반적인 `LDR`와 `STR`은 각각 메모리 읽기와 쓰기를 수행하므로 이 두 명령을 조합한 전체 잠금 획득 과정의 원자성(Atomicity)을 보장하려면 추가적인 동기화가 필요하다.

이 문제를 해결하는 하드웨어 방식 중 하나가 ARM의 `LDREX`, `STREX`이다. FreeRTOS SMP 포트에서는 코어별 인터럽트 마스킹과 코어 간 잠금(Spinlock 등)을 함께 사용하여 커널의 임계 영역을 보호한다.

### LDREX, STREX(Exclusive Access)

| 명령어 | 동작 |
| --- | --- |
| `LDREX` | 메모리로부터 데이터를 읽고 Exclusive Monitor에 배타적 접근 상태를 기록한다. |
| `STREX` | 배타적 접근 상태가 유효하면 데이터를 저장하고, 유효하지 않으면 해당 메모리를 수정하지 않는다. |

```text
Core 0: LDREX → lock = 0 읽기
Core 1: LDREX → lock = 0 읽기
Core 0: STREX → lock = 1 저장 성공
Core 1: STREX → 실패, 다시 시도
```

두 코어의 접근이 동일한 공유 메모리 위치에 대해 시스템의 Exclusive Monitor로 감시된다고 가정한 예시이다.

> 코드로 구현하는 것 같은데, 버스나 하드웨어에서 해야 하는 작업을 코드로 하는 게 가능한가?

`LDREX`, `STREX`를 코드로 실행하면 CPU가 하드웨어의 배타적 접근 감시 기능을 사용한다. 다른 코어가 감시 중인 메모리 영역을 수정하면 배타적 접근 상태가 무효화될 수 있으며, `STREX`는 그 상태를 확인한 후 저장 성공 또는 실패를 반환한다. 이 방식에서는 다른 주소에 대한 버스 접근도 계속 가능하다.

```text
Mutex(애플리케이션)
        ↓
커널의 코어 간 잠금
        ↓
원자적 메모리 연산(LDREX, STREX 등)
        ↓
CPU와 메모리 시스템의 Exclusive Monitor
```

### LDREX, STREX를 이용한 잠금 예제

ARMv7-A 계열에서 공유 메모리의 Spinlock을 구현하는 원리를 나타낸 어셈블리 예시이다. `r0`에는 잠금 변수의 주소가 들어 있다고 가정한다.

```asm
.equ UNLOCKED, 0
.equ LOCKED,   1

lock_mutex:
    LDREX r1, [r0]      ; 잠금 상태 읽기 및 배타적 접근 기록
    CMP   r1, #LOCKED
    BNE   try_lock

    CLREX               ; 현재 배타적 접근 상태 해제
    WFE                 ; 잠금이 걸려 있으면 이벤트 대기
    B     lock_mutex    ; 깨어나면 잠금 상태를 다시 확인

try_lock:
    MOV   r1, #LOCKED
    STREX r2, r1, [r0]  ; 잠금 설정 시도
    CMP   r2, #0
    BNE   lock_mutex    ; 저장 실패 시 처음부터 재시도

    DMB SY              ; 잠금 획득 후 메모리 접근 순서 보장
    BX    lr

unlock_mutex:
    DMB SY              ; 공유 자원 수정이 잠금 해제보다 먼저 반영되도록 보장
    MOV   r1, #UNLOCKED
    STR   r1, [r0]      ; 잠금 해제
    DSB SY              ; 잠금 해제 저장 완료 후 이벤트 전송
    SEV                 ; WFE로 대기 중인 코어에 이벤트 전달
    BX    lr
```

#### STREX r2, r1, [r0]의 의미

- `r0` — 잠금 상태가 저장된 메모리 주소
- `r1` — 해당 메모리에 저장할 값(LOCKED = 1)
- `r2` — 저장 성공 여부(0이면 성공, 1이면 실패)

`r0`가 가리키는 메모리의 값이 0일 때 잠금 획득을 시도한다. `LDREX` 이후 다른 코어가 동일한 잠금을 획득할 수도 있기 때문에 `STREX`로 저장 성공 여부를 확인하고 실패하면 다시 처음부터 수행한다.

#### WFE, SEV, DMB

- `WFE`(Wait For Event) — CPU가 이벤트를 기다리도록 하는 명령어이다. FreeRTOS 태스크를 Blocked 상태로 전환하는 API와 동작이 다르다. 깨어난 뒤 잠금 상태를 다시 확인한다.
- `SEV`(Send Event) — 다른 코어 등을 포함한 시스템에 이벤트를 전달한다.
- `DMB`(Data Memory Barrier) — 잠금 획득·해제 전후 공유 메모리 접근 순서를 보장하기 위해 사용한다.
- `DSB`(Data Synchronization Barrier) — 앞선 메모리 접근의 완료를 기다리는 데 사용한다.

실제 SMP 환경에서 이러한 잠금을 사용하려면 코어와 메모리 시스템이 공유 메모리에 대한 배타적 접근을 지원해야 한다.


## EVENT FLAG (Event Group)

여러 이벤트의 발생 여부를 하나의 비트 변수에 모아서 관리하는 IPC(Inter-Process Communication) 방식이다. 각 비트에 특정 이벤트를 대응시키고, 태스크가 필요한 이벤트의 발생을 기다리도록 하는 데 사용한다.

```c
int flag = 0;

if (flag & (1U << 0))
{
    // Bit 0에 해당하는 이벤트 처리
}
```

```text
Event Group = 0b00000101

Bit 0 = 1 → 센서 데이터 수신 완료
Bit 1 = 0 → 통신 완료 대기 중
Bit 2 = 1 → 초기화 완료
```

여러 비트 중 하나라도 설정되었을 때(OR), 또는 모두 설정되었을 때(AND) 태스크를 깨우도록 설정할 수 있다. Event Group은 이벤트 전달과 태스크 동기화에 사용하며, 공유 자원에 대한 상호 배제는 Mutex로 보호한다.

### Event Group 생성 및 사용

```c
#define ENGINE_OIL_PRES_OK (1U << 0)
#define ENGINE_OIL_TEMP_OK (1U << 1)

EventGroupHandle_t group_id;

group_id = xEventGroupCreate();
if (group_id == NULL)
{
    printf("xEventGroupCreate error found\n");
    // 생성 실패 시 Event Group 사용 중단
}
```

Event Group이 정상적으로 생성된 후 아래 API를 사용한다. 예시에서 오일 압력과 오일 온도의 정상 여부를 각각 하나의 이벤트 비트로 관리한다.

### xEventGroupWaitBits()

```c
// 이벤트를 기다리는 태스크
EventBits_t uxBits = xEventGroupWaitBits(
    group_id,
    ENGINE_OIL_PRES_OK | ENGINE_OIL_TEMP_OK,
    pdTRUE,
    pdFALSE,
    portMAX_DELAY);

UNUSED(uxBits);
```

| 인자 | 의미 |
| --- | --- |
| `group_id` | Event Group의 핸들 |
| `uxBitsToWaitFor` | 기다릴 비트의 마스크 (`ENGINE_OIL_PRES_OK` 및 `ENGINE_OIL_TEMP_OK`) |
| `xClearOnExit` | 대기 조건 충족 시 해당 비트들을 자동으로 지울지 결정 |
| `xWaitForAllBits` | 모든 비트를 기다릴지, 하나라도 충족되면 실행할지 결정 |
| `xTicksToWait` | 최대 대기 시간(Tick 단위) |

**중요!** 여기서 `pdTRUE`와 `pdFALSE`의 위치가 중요하다.

- `xClearOnExit = pdTRUE` — 대기 조건이 충족되면 기다리도록 지정한 비트들을 자동으로 Clear한 후 반환한다. 반환값 `uxBits`에는 Clear하기 전 비트 상태가 담겨 있다.
- `xClearOnExit = pdFALSE` — 자동으로 Clear하지 않는다. 필요할 때 `xEventGroupClearBits()`를 호출해 수동으로 지울 수 있다.
- `xWaitForAllBits = pdTRUE` — 지정한 모든 비트가 설정되어야 대기 상태에서 벗어난다(AND).
- `xWaitForAllBits = pdFALSE` — 지정한 비트 중 하나라도 설정되면 대기 상태에서 벗어난다(OR).

위 예시는 오일 압력이나 오일 온도 중 하나라도 정상 이벤트가 발생하면 태스크를 깨우고 해당 이벤트 비트들을 자동으로 Clear한다. 두 조건이 모두 정상일 때 실행하려면 네 번째 인자를 `pdTRUE`로 설정한다.

`portMAX_DELAY`는 `INCLUDE_vTaskSuspend`가 1인 설정에서 무기한 대기하도록 지정하는 값이다. 반환값을 사용하지 않는 예에서는 `UNUSED(uxBits)`와 같은 매크로로 처리할 수 있다. 이벤트별로 다른 동작을 수행하려면 `uxBits`의 비트를 검사한다.

### xEventGroupSetBits()와 xEventGroupClearBits()

```c
// 이벤트를 전달하는 다른 태스크
EventBits_t uxBits = xEventGroupSetBits(group_id, ENGINE_OIL_PRES_OK);
UNUSED(uxBits);
```

`xEventGroupSetBits()`로 지정한 이벤트 비트를 1로 만들면, 그 비트를 기다리던 태스크 중 대기 조건을 충족한 태스크들이 Ready 상태가 된다. ISR에서는 `xEventGroupSetBitsFromISR()`를 사용한다.

수동 Clear 예시는 다음과 같다.

```c
xEventGroupClearBits(group_id, ENGINE_OIL_PRES_OK);
```

자동 Clear를 사용하면 이벤트 확인과 Clear 사이에 새로운 이벤트가 발생하여 그 이벤트를 함께 지우는 문제를 줄일 수 있다. 다만 Event Group은 이벤트 발생 여부를 비트로 표현하므로 동일 이벤트의 발생 횟수는 카운팅 세마포어 등을 이용하여 관리한다.

## printf와 임계 영역

`printf()`도 여러 태스크가 동시에 호출할 때 라이브러리 내부 상태나 UART 등의 출력 자원을 공유할 수 있다. 라이브러리와 출력 드라이버 구현에 따라 문자열이 섞이거나 동시성 문제가 발생할 수 있다.

> printf도 엄연히 임계 영역이 있는 친구임. 크리티컬 섹션으로 감싸면 오버헤드가 너무 커질 수 있어서 그냥 안 함.

`printf()` 전체를 `taskENTER_CRITICAL()`로 감싸면 출력 시간이 긴 경우 인터럽트 응답 시간이 증가하며, 인터럽트에 의존하는 UART 드라이버에서는 출력이 멈출 수도 있다. 여러 태스크의 출력을 직렬화해야 할 때는 Mutex로 보호하거나 전용 출력 태스크에 메시지를 전달하는 방법을 사용할 수 있다.

## 이벤트 서비스 큐(Message Queue)

태스크 간 IPC 방식 중 하나로, 이벤트나 데이터를 큐에 저장하고 다른 태스크가 이를 꺼내 처리하도록 할 수 있다. 송신 태스크의 작업과 수신 태스크의 작업을 분리하며, 수신 태스크가 바로 실행되지 못하더라도 큐의 용량만큼 메시지를 보관할 수 있다.

```text
송신 태스크 → Queue [메시지 1, 메시지 2, 메시지 3] → 수신 태스크
             xQueueSend()                         xQueueReceive()
```

### 큐 생성 및 메시지 전송

예를 들어 `uint32_t` 자료형의 메시지를 최대 3개까지 보관하는 큐를 먼저 생성한다.

```c
QueueHandle_t qid = xQueueCreate(3, sizeof(uint32_t));
```

생성에 성공했다고 가정하고, 송신 태스크에서 메시지를 전송한다.

```c
uint32_t xMessage = 1;

if (xQueueSend(qid, &xMessage, 0) != pdPASS)
{
    // 큐가 가득 찬 경우의 처리
}
```

| 인자 | 의미 |
| --- | --- |
| `qid` | 메시지를 보낼 큐의 핸들 |
| `&xMessage` | 큐에 복사할 메시지의 주소 |
| `0` | 큐가 가득 차도 기다리지 않고 즉시 반환 |

FreeRTOS의 `xQueueSend()`는 내부에서 큐에 여유 공간이 있는지 검사한다. 큐가 가득 찼고 대기 시간이 0이면 `errQUEUE_FULL`을 반환하므로 반드시 반환값을 확인하여 실패했을 때의 처리를 구현해야 한다.

`uxQueueSpacesAvailable(qid)`를 호출하여 큐의 여유 공간을 미리 확인할 수도 있다. 다만 확인 후 다른 태스크가 큐에 메시지를 추가할 수 있으므로 실제 송신 성공 여부는 `xQueueSend()`의 반환값을 기준으로 판단한다.

수신 태스크에서는 다음과 같이 메시지를 꺼낸다.

```c
uint32_t receivedMessage;

if (xQueueReceive(qid, &receivedMessage, portMAX_DELAY) == pdPASS)
{
    // 수신한 메시지 처리
}
```

### 큐의 임계 영역 보호와 SMP

> 송신 태스크와 수신 태스크가 동시에 큐에 접근하면 읽기 위치가 꼬일 수도 있지 않나? 멀티프로세서라면 임계 영역에 문제가 생기는 거 아닌가?

FreeRTOS 큐는 다음과 같은 상태 정보를 사용해 메시지를 관리한다.

| 내부 멤버 | 역할 |
| --- | --- |
| `pcWriteTo` | 다음 메시지를 저장할 위치 |
| `pcReadFrom` | 마지막으로 읽은 위치(다음 수신 시 다음 위치로 이동) |
| `uxMessagesWaiting` | 현재 저장된 메시지 개수 |

```text
큐 위치        4     5     6     7
             [ A ][ B ][ C ][   ]
               ↑                 ↑
          다음 읽기 위치        쓰기 위치
```

수신 태스크가 4번의 데이터를 꺼내면 다음 읽기 위치는 5번으로 이동한다. 송신 태스크는 별도로 관리되는 쓰기 위치에 메시지를 추가한다. 읽기와 쓰기 위치는 큐의 끝에 도달하면 다시 시작 위치로 돌아간다.

FreeRTOS는 메시지 복사와 포인터, 메시지 개수 등의 상태 갱신 과정에서 내부적으로 임계 영역을 보호한다. `xQueueSend()`와 `xQueueReceive()`를 호출하는 태스크에서 추가로 `taskENTER_CRITICAL()`로 감쌀 필요는 없다.

SMP에서는 한 코어의 인터럽트만 마스킹하면 다른 코어가 계속 실행되므로 그것만으로는 큐의 공유 상태를 보호할 수 없다. 정상적으로 구현된 FreeRTOS SMP 포트는 코어별 인터럽트 마스킹과 코어 간 잠금(Spinlock 등)을 함께 사용한다. 따라서 여러 코어에서 동일한 큐를 사용하더라도 해당 큐의 내부 상태에 대한 동시 수정은 커널에서 보호된다.

직접 큐를 구현하거나 큐에서 전달받은 포인터가 가리키는 공유 데이터를 여러 태스크가 접근하는 경우에는 애플리케이션에서도 적절한 상호 배제 또는 동기화를 고려해야 한다.

### 태스크 우선순위에 따른 큐 동작

> 태스크 두 개의 우선순위가 같으면 번갈아 실행되고, 서로 다르면 높은 우선순위의 태스크만 계속 실행되던데 왜 그럴까?

싱글코어의 선점형 스케줄링 환경에서 두 태스크가 모두 Ready 상태라면 우선순위에 따라 다음과 같이 실행된다.

| 설정 | 동작 |
| --- | --- |
| 동일한 우선순위 | Time Slicing을 사용하면 Tick을 기준으로 번갈아 실행할 수 있다. |
| 서로 다른 우선순위 | 높은 우선순위의 태스크가 실행 가능한 동안 그 태스크가 선택된다. |

송신 태스크의 우선순위가 수신 태스크보다 높고, 반복문에서 `xQueueSend(qid, &xMessage, 0)`을 계속 호출하는 경우를 생각해 보자.

```text
높은 우선순위 송신 태스크 실행
 → 메시지를 계속 전송하여 큐가 가득 참
 → xQueueSend(..., 0)이 즉시 실패
 → 송신 태스크가 계속 반복 실행됨
 → 낮은 우선순위 수신 태스크가 실행되지 못함
 → 큐가 계속 가득 찬 상태
```

이런 경우 높은 우선순위 태스크가 CPU를 계속 점유하면 시스템이 멈춘 것처럼 보일 수 있다. FreeRTOS의 `xQueueSend()`는 대기 시간에 따라 동작이 달라진다.

| 큐가 가득 찼을 때의 대기 시간 | 동작 |
| --- | --- |
| `0` | 즉시 실패 반환 |
| `pdMS_TO_TICKS(100)` | 공간이 생길 때까지 최대 100 ms에 해당하는 Tick 동안 Blocked 상태로 대기 |
| `portMAX_DELAY` | `INCLUDE_vTaskSuspend = 1`인 설정에서 공간이 생길 때까지 무기한 대기 |

송신 태스크가 적절한 대기 시간을 지정하면 큐가 가득 찼을 때 Blocked 상태로 들어가 수신 태스크가 실행할 기회를 얻을 수 있다. 수신 태스크가 큐에서 메시지를 꺼내면 기다리던 송신 태스크가 다시 Ready 상태로 전환된다.

### 참고 — Event Group과 Timer Service Queue

FreeRTOS의 Event Group에서 ISR이 `xEventGroupSetBitsFromISR()`를 호출하면 실제 비트 설정 작업을 Timer Service Task(Daemon Task)에 요청한다. 요청은 커널 내부의 Timer Service Queue(Timer Command Queue)에 저장된다.

```text
ISR → Timer Service Queue → Timer Service Task → Event Group 비트 설정
```

Event Group을 기다리는 태스크가 몇 개나 깨어날지 미리 확정할 수 없기 때문에 해당 처리를 ISR 밖의 태스크에서 수행한다. 내부 큐가 가득 차면 요청 전송에 실패할 수 있으므로 반환값을 확인해야 한다.

Timer Service Queue의 길이는 `configTIMER_QUEUE_LENGTH`, Timer Service Task의 우선순위는 `configTIMER_TASK_PRIORITY`로 설정한다. 이 큐는 소프트웨어 타이머 명령 처리에도 사용된다.

## 교착 상태(Deadlock)

두 개 이상의 태스크가 각자 다른 태스크가 점유하고 있는 자원의 해제를 서로 기다리며 더 이상 작업을 진행하지 못하는 상태이다.

```text
Task A: 자원 A 획득 → 자원 B 대기
Task B: 자원 B 획득 → 자원 A 대기
```

### 교착 상태 예방 방법

- 작업을 진행하기 전에 필요한 모든 자원을 한꺼번에 획득한다. 일부 자원만 획득한 상태에서 나머지를 계속 기다리는 상황을 피할 수 있지만, 자원 활용률이 떨어질 수 있다.
- 모든 태스크가 정해진 동일한 순서로 자원을 획득하도록 한다.

```text
예시: 모든 태스크에 자원 A → 자원 B 순서 강제

Task A: A 획득 → B 획득
Task B: A 대기 → A 획득 후 B 획득
```

**중요!** 단순히 각 태스크가 자기만의 순서로 자원을 획득하는 것으로는 충분하지 않다. 모든 태스크의 자원 획득 순서를 통일하여 원형 대기(Circular Wait)가 발생하지 않도록 해야 한다. 이렇게 하면 해당 자원들의 순환 대기에 의한 교착 상태를 예방할 수 있다.

## FreeRTOS 포팅

### 포팅(Porting)이란?

실행 가능한 프로그램이나 소스 코드를 원래 설계된 환경과 다른 컴퓨팅 환경(CPU, 운영체제, 컴파일러, 서드파티 라이브러리 등)에서도 동작할 수 있도록 수정하고 이식하는 과정이다.

하나의 소스 코드 기반으로 여러 플랫폼에서 사용할 수 있는 것을 크로스 플랫폼(Cross-platform)이라고 한다.

### RTOS에서 포팅은 무엇인가?

리얼타임 커널을 특정 마이크로프로세서나 마이크로컨트롤러에서 동작하도록 하드웨어 및 컴파일러에 맞게 이식하는 작업이다.

FreeRTOS는 공통 커널 소스와 하드웨어에 따라 달라지는 포팅 코드로 구성된다.

| 파일 | 역할 |
| --- | --- |
| `tasks.c`, `queue.c` 등 | 태스크 관리, 스케줄링, IPC 등의 공통 커널 기능 |
| `port.c`, `portmacro.h` 및 필요 시 어셈블리 파일 | 스택 초기화, 문맥 전환, Tick 인터럽트, 임계 영역 보호 등 CPU·컴파일러별 구현 |
| `FreeRTOSConfig.h` | 애플리케이션에 맞는 커널 기능 및 설정 |

### 포팅 단계

1. 대상의 사양을 파악하고 기존 포팅 사례 및 참고 소스를 확인한다. 유사한 CPU 또는 컴파일러 환경에 대한 포팅 선례를 확인하여 가능성을 판단한다. **제일 중요함!**
2. 기존 포팅 소스와 새 환경의 차이점(DIFF)을 분석한다.
3. 참고할 소스를 찾았다면 포팅을 시작한다. 대상의 메모리 맵, 스택 구조, 인터럽트 및 부트 흐름 등을 그림으로 시각화한다.
4. 기존 예제 또는 최소 실행 프로그램을 빌드하여 실행 테스트를 진행한다.
5. 부트 코드(`crt0.S` 등의 Startup Code)와 `main()`을 준비하고 테스트한다. 초기 스택 설정, `.data` 초기화, `.bss` 초기화 및 `main()` 진입이 정상적으로 동작하는지 확인한다. 파일명은 플랫폼과 툴체인에 따라 다르다.
6. 타이머 및 인터럽트를 포팅한다. RTOS Tick 생성, 문맥 저장·복원, 인터럽트 마스킹 등을 구현한다.
7. 디렉터리 구조를 생성하고 공통 커널 소스, 대상별 포팅 파일, 설정 파일을 배치한다.
8. 클린 빌드를 진행한다.
9. LED, `printf()` 등을 활용하여 디버깅한다.
10. 테스트 결과에 따라 포팅 코드와 필요한 커널 설정을 수정한다. 공통 커널 소스의 수정이 필요한 경우 기존 기능에 미치는 영향도 확인한다.
11. 커널의 스케줄러가 정상적으로 동작하는지 확인한다. 태스크 생성 및 문맥 전환, 지연, 우선순위와 IPC 등을 테스트한다.
12. 기타 기능(LCD, 파일시스템, 네트워크, USB, SD 카드 등)을 단계적으로 구현한다.
