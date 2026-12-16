# DMA

DMA(Direct Memory Access)는 CPU가 데이터 하나하나를 읽고 쓰는 일을 대신한다. CPU가 소스와 대상 주소, 전송 개수, 전송 단위 등을 설정해 두면 DMA가 데이터를 옮기는 동안 CPU는 다른 작업을 할 수 있다.

> 오버헤드가 있음. 뭐냐고? DMA한테 데이터 이동하라고 설정할 때 드는 비용임.

DMA의 이점은 CPU가 복사에 쓰는 시간을 줄이는 데 있다. 작은 데이터는 초기 설정 비용이 상대적으로 크고, 실제 전송 속도는 주변장치의 요청 속도와 버스 상태에 따라 달라진다.

## DMA 컨트롤러 구성

![STM32F429 DMA 블록 다이어그램](img/DMA_block_diagram.png)

STM32F429에는 DMA1과 DMA2가 있고, 각 컨트롤러에는 스트림 8개가 있다. 한 스트림은 주소 생성과 데이터 전송을 담당하고, 각각 4워드 FIFO를 갖는다. DMA는 메모리 포트와 주변장치 포트 두 AHB 마스터 포트로 데이터를 읽고 쓴다.

- **스트림과 채널** — 스트림은 실제 전송을 수행한다. 채널은 그 스트림이 받을 주변장치 요청을 고르는 번호다. 가능한 조합은 DMA request mapping 표에서 찾는다.
- **DMA 중재자(Arbiter)** — 각 포트에서 여러 스트림이 경쟁하면 `DMA_SxCR.PL`의 4단계 우선순위로 정한다. 우선순위가 같으면 번호가 낮은 스트림이 먼저다.
- **버스 매트릭스** — CPU와 DMA 등이 같은 메모리나 주변장치에 접근하면 하드웨어가 버스 접근을 중재한다. 라운드 로빈 방식으로 순서를 조정하며, 각 마스터의 실제 대역폭은 경쟁하는 마스터 수와 전송 조건에 따라 달라진다.

> SRAM에서 A 주소 데이터를 B 주소로 옮기면 CPU가 버스 제어권을 넘겨주고 기다리는 건가?

STM32F429에서 DMA는 자체 AHB 마스터다. DMA가 버스를 쓰는 동안 CPU도 실행할 수 있다. CPU와 DMA가 같은 대상에 동시에 접근할 때는 하드웨어 중재에 따라 한쪽이 기다린다. USART가 DMA에 보내는 요청(`DREQ`)과 DMA가 USART에 보내는 응답(`ACK`)도 하드웨어에서 처리한다. [ST AN4031의 버스 중재 설명](https://www.st.com/resource/en/application_note/dm00046011-using-the-direct-memory-access-controller-on-stm32-microcontrollers-stmicroelectronics.pdf#page=18)

## 전송 방향과 주소

![주변장치에서 메모리로 전송하는 경로](img/Peripheral-to-memory.png)

| `DMA_SxCR.DIR` | 방향 | 주소와 전송 흐름 |
| --- | --- | --- |
| `00` | 주변장치 → 메모리 | `PAR`에서 읽어 `M0AR` 쪽에 쓴다. 주변장치 요청이 들어올 때 읽고, FIFO 모드에서는 임계값에 도달하면 메모리에 쓴다. |
| `01` | 메모리 → 주변장치 | `M0AR` 쪽에서 읽어 `PAR`에 쓴다. FIFO 모드에서는 메모리 데이터를 미리 채워 두고, 주변장치 요청이 올 때 내보낸다. |
| `10` | 메모리 → 메모리 | `PAR`가 소스, `M0AR`가 대상이다. 스트림을 켜면 복사가 시작된다. STM32F429에서는 DMA2만 지원하며 FIFO를 사용한다. |

주변장치 간 전송(P→P)도 DMA의 일반적인 설명에서 나오지만, STM32F429의 `DIR`에는 위 세 가지가 정의돼 있다. 위 그림의 `M1AR`는 이중 버퍼 모드에서 사용하는 두 번째 메모리 주소다.

강의 메모에 나온 **Single-address** 방식은 일부 DMA에서 한쪽 주소를 내고 외부 장치에 전송 응답을 보내 데이터를 직접 주고받는 방식이다. 이 실습에서는 `PAR`와 `M0AR`에 읽을 주소와 쓸 주소를 각각 둔다.

## 레지스터 설정 순서

STM32F429에서는 `DMA_SxCR`처럼 `Sx`가 붙은 스트림 레지스터를 사용한다. 강의 자료의 `CPARx`, `CMARx`, `CNDTRx`, `CCRx`에 해당하는 역할이 이 칩에서는 `SxPAR`, `SxM0AR`, `SxNDTR`, `SxCR`에 나뉘어 있다.

1. DMA 컨트롤러 클럭을 켠다. 이 실습은 `RCC_AHB1ENR.DMA2EN`을 사용한다. 기존에 스트림이 켜져 있다면 `EN`을 내리고 실제로 `0`이 될 때까지 기다린다.
2. `DMA_LIFCR` 또는 `DMA_HIFCR`에 해당 스트림의 클리어 비트를 써서 이전 플래그를 지운다.
3. `SxPAR`, `SxM0AR`, `SxNDTR`에 주소와 전송할 데이터 개수를 넣는다.
4. `SxCR`과 `SxFCR`에서 요청 채널, 방향, 폭, 주소 증가, 우선순위, FIFO·버스트, 순환 여부와 필요한 인터럽트를 설정한다.
5. `SxCR.EN = 1`로 스트림을 켠다. 주변장치가 요청을 보내는 실습에서는 주변장치 쪽의 DMA 요청도 켠다.

| 레지스터·비트 | 하는 일 |
| --- | --- |
| `SxPAR` / `SxM0AR` | 주변장치 포트 / 메모리 포트가 사용할 시작 주소 |
| `SxNDTR.NDT` | 처리할 데이터 개수. 시작 후에는 남은 개수를 읽을 수 있다. |
| `SxCR.CHSEL` / `DIR` / `PL` | 요청 채널 선택 / 전송 방향 / 스트림 우선순위 |
| `SxCR.PSIZE` / `MSIZE` | 주변장치 포트 / 메모리 포트의 전송 폭(1 B, 2 B, 4 B) |
| `SxCR.PINC` / `MINC` | 각 포트 주소를 고정할지, 전송 후 증가시킬지 정한다. |
| `SxCR.CIRC` / `EN` | 순환 모드 / 스트림 활성화 |
| `SxCR.PBURST` / `MBURST` | 주변장치 포트 / 메모리 포트의 버스트 길이 |
| `SxFCR.DMDIS` / `FTH` | `DMDIS=0`은 직접 모드, `1`은 FIFO 모드. `FTH`는 FIFO 임계값이다. |

일반 모드에서는 설정한 전송이 끝나면 하드웨어가 `EN`을 내린다. **순환 모드**(`CIRC=1`)에서는 버퍼 끝까지 전송하면 카운트와 내부 주소 포인터를 초기 설정으로 되돌려 이어서 처리한다. ADC 스캔처럼 요청이 계속 들어오는 경우에 사용한다. 메모리 간 전송에는 순환 모드를 사용할 수 없다.

### DMA 인터럽트와 상태 플래그

| 상태 플래그 | 활성화 비트 | 언제 발생하냐 |
| --- | --- | --- |
| `HTIF` | `HTIE` | 전송의 절반이 대상에 도착했을 때 |
| `TCIF` | `TCIE` | 설정한 전송이 끝났을 때 |
| `TEIF` | `TEIE` | 읽기·쓰기 중 버스 오류 등이 발생했을 때 |
| `DMEIF` | `DMEIE` | 직접 모드 오류 조건이 발생했을 때 |
| `FEIF` | `SxFCR.FEIE` | FIFO 오류 조건이 발생했을 때 |

스트림 0~3의 플래그는 `LISR`, 4~7은 `HISR`에서 확인한다. 지울 때는 `LIFCR` 또는 `HIFCR`의 해당 클리어 비트에 `1`을 쓴다. 인터럽트로 받으려면 NVIC에서 해당 DMA 스트림 IRQ도 활성화한다.

RM0090에서 `DMEIF`는 Peripheral → Memory 직접 모드에서 `MINC=0`일 때 정의하는 오류 플래그다. 앞선 데이터가 메모리에 쓰이기 전에 다음 요청이 들어오면 설정될 수 있다.

## 실습 — USART1으로 받은 10바이트를 SRAM에 저장

> PC에서 문자 `a`를 보내면 USART로 들어오겠지? 이걸 SRAM까지 옮기는 일을 DMA에 맡김. 한 글자마다 CPU가 처리하면 오버헤드가 클 것 같은데, 요청부터 전송까지 하드웨어가 처리함.

```text
PC → RX 핀 → USART1 수신 회로 → USART1_DR
                              └─ USART1_RX DMA 요청
                                  ↓
             DMA2 Stream 2 / Channel 4 → SRAM의 dst 버퍼
```

1. **왜 RX로 연결돼 있냐?** RX 핀으로 들어온 문자를 USART1이 받아 수신 데이터 레지스터에 놓는다. `USART1_CR3.DMAR`가 켜져 있으면 USART1이 내부 수신 DMA 요청을 보낸다. DMA는 그 요청을 받고 `USART1_DR`을 읽는다.
2. **Stream 2는 어떻게 알았냐?** 디버거에서 본 이름이 `DMA2_S2CR`이므로 **Stream 2**이고, 그 안의 `CHSEL=0x4`가 **Channel 4**다. DMA2의 request mapping 표에서 두 값이 만나는 항목이 `USART1_RX`다. 표에는 Stream 5 / Channel 4도 가능하다고 나와 있다.
3. **DR은 쓰는 레지스터 아닌가?** STM32F429의 `USART_DR`은 같은 주소를 **읽으면 수신 버퍼(RDR)**, **쓰면 송신 버퍼(TDR)**에 접근한다. 이번에는 Peripheral → Memory이므로 DMA가 읽는다. [STM32F429 DMA 요청 매핑](https://www.st.com/resource/en/reference_manual/rm0090-stm32f407-advanced-armbased-32bit-mcus-stmicroelectronics.pdf#page=311) · [USART 데이터 경로](https://www.st.com/resource/en/reference_manual/rm0090-stm32f407-advanced-armbased-32bit-mcus-stmicroelectronics.pdf#page=971)

### 디버거에서 본 설정

| 레지스터·비트 | 실습 값과 이유 |
| --- | --- |
| `S2CR.CHSEL` / `DIR` | `4` / `00`. DMA2 Stream 2에서 USART1 RX 요청을 받아 메모리로 옮긴다. |
| `S2CR.PINC` / `MINC` | `0` / `1`. USART1의 `DR` 주소는 고정하고, SRAM 주소는 다음 `dst` 칸으로 이동한다. |
| `S2CR.PSIZE` / `MSIZE` | 8비트 UART 수신에서 바이트 단위로 읽고 쓴다. |
| `S2CR.DMEIE` / `EN` | `DMEIE`는 직접 모드 **오류 알림**, `EN`은 스트림 활성화다. STM32F4 HAL의 `HAL_DMA_Start_IT()`는 전송 완료·오류 알림을 함께 켠다. `DMEIE=1`은 오류를 받을 수 있게 설정했다는 뜻이다. |
| `S2PAR` | `&USART1->DR = 0x40011000 + 0x04 = 0x40011004`. USART1의 베이스 주소에 DR 오프셋을 더한다. |
| `S2M0AR` | `dst`의 시작 주소. 첫 문자는 `dst[0]`에 들어간다. |
| `S2NDTR` | `0xA = 10`. 1바이트씩 받으므로 남은 개수가 `10 → 9 → … → 0`으로 줄어든다. |

[STM32F4 HAL의 DMA 시작 코드](https://github.com/STMicroelectronics/stm32f4xx-hal-driver/blob/master/Src/stm32f4xx_hal_dma.c#L412-L446) · [HAL의 USART DMA 수신 코드](https://github.com/STMicroelectronics/stm32f4xx-hal-driver/blob/master/Src/stm32f4xx_hal_uart.c#L3070-L3110)

```c
HAL_UART_Receive_DMA(&huart1, dst, 10);

while (1)
{
    /* CPU는 여기서 다른 작업을 할 수 있다. */
}
```

> while문에 실제로 아무 값도 없었음. DMA가 데이터 옮기는 동안 CPU는 다른 작업 해도 되니까.

일반 모드에서 `dst`의 10바이트가 모두 채워지면 DMA 전송 완료를 확인할 수 있다. HAL을 쓴 실습에서는 DMA IRQ를 통해 `HAL_UART_RxCpltCallback()`에서 완료를 받을 수 있다.

## 버스트 모드 — 중요!

> 버스트 모드가 살짝 하나로 묶어 주는 거인 듯. 이게 성능에 얼마나 영향을 주는지 궁금함.

**1 beat**는 버스에서 데이터 한 단위를 옮기는 동작이다. **버스트(burst)**는 그 동작을 연속된 한 묶음으로 실행한다. `Single`은 한 beat씩, `INCR4`는 네 beat씩 묶는다. `INCR8`, `INCR16`은 각각 여덟 beat와 열여섯 beat다. 같은 데이터량에 필요한 beat 수는 그대로이고, 묶어서 요청하면 버스 중재 비용을 줄일 수 있다. 한 버스트가 진행되는 동안 같은 버스 경로에 접근하려는 다른 요청은 기다릴 수 있다.

| 설정 위치 | 한 beat의 크기 | 한 번에 묶는 beat 수 |
| --- | --- | --- |
| 주변장치 포트 | `PSIZE` | `PBURST` |
| 메모리 포트 | `MSIZE` | `MBURST` |

같은 `INCR4`라도 `MSIZE=Byte`면 **4 B**, `MSIZE=Half-word`면 **8 B**, `MSIZE=Word`면 **16 B**가 한 메모리 버스트다. 두 포트를 따로 설정할 수 있으므로 USART 쪽은 `PBURST=Single`로 1바이트씩 읽고, 메모리 쪽만 `MBURST=INCR4`로 묶을 수 있다. 주변장치 쪽에 버스트를 쓰려면 그 장치와 요청 방식이 해당 버스트를 지원해야 한다.

### 1024바이트 계산 — NDTR와 버스트 횟수

```text
전송할 데이터량(B)    = 초기 NDTR × PSIZE의 바이트 수
메모리 버스트 크기(B) = MBURST의 beat 수 × MSIZE의 바이트 수
```

`NDTR`은 **주변장치 포트 쪽 데이터 개수**를 센다. 메모리 간 전송에서도 `PAR`가 가리키는 소스의 폭인 `PSIZE`가 기준이다.

| 목표가 1024 B일 때 | `PSIZE` / `MSIZE` | 초기 `NDTR` | 메모리 쪽 전송 |
| --- | --- | ---: | --- |
| 바이트 단위 + Single | Byte / Byte | 1024 | 1 B씩 1,024번 |
| 바이트 단위 + INCR4 | Byte / Byte | 1024 | 1 B씩 4 beat, 완전한 버스트 256개 |
| 워드 단위 + INCR4 | Word / Word | 256 | 4 B씩 4 beat, 완전한 버스트 64개 |

> `1024 = 1 × 1024`랑 `1024 = 4 × 256`이 같은데, 이때 256을 어디에 넣는 거지?

바이트 단위 예시에서 `256`은 **4 B씩 묶은 버스트 횟수**다. 초기 `NDTR`은 `1024` 그대로다. 워드 단위 예시에서 `256`은 **4 B짜리 데이터 개수**라 초기 `NDTR`에 넣는다. 소스와 대상의 접근 폭이 서로 다를 때는 FIFO가 묶거나 풀어서 이 차이를 맞춘다. 예를 들어 `PSIZE=Byte`, `MSIZE=Word`이면 메모리에는 4바이트씩 써도 1024바이트의 `NDTR`은 `1024`다.

### FIFO 임계값과 마지막에 남은 데이터

STM32F429의 스트림 FIFO는 4워드, 즉 **16 B**다. FIFO 모드는 `DMDIS=1`로 활성화하며, 임계값은 `FTH`에서 4 B, 8 B, 12 B, 16 B 중 하나로 선택한다. 메모리 버스트를 쓰면 **임계값이 버스트 크기의 정수배**가 되어야 한다.

| 메모리 전송 폭 | `INCR4` 크기 | 가능한 FIFO 임계값 |
| --- | ---: | --- |
| Byte | 4 B | 1/4, 1/2, 3/4, Full |
| Half-word | 8 B | 1/2, Full |
| Word | 16 B | Full |

직접 모드(`DMDIS=0`)에서는 양쪽이 `PSIZE` 폭으로 단건 전송하며, FIFO 임계값과 버스트는 FIFO 모드에서 사용한다. FIFO 모드에서 메모리 버스트 조합이 맞지 않으면 `FEIF`가 뜰 수 있다. 버스트를 구성할 때는 연속 주소가 해당 전송 폭에 정렬되어 있고 한 버스트가 AHB의 1 KB 주소 경계를 넘지 않도록 한다.

> 끝에 네 개가 안 남으면 STM32가 자동으로 Single로 바꿔 주는 건가?

일반 모드의 **주변장치 → 메모리** 전송에서 마지막 FIFO 데이터가 버스트 하나보다 적으면, DMA가 남은 데이터를 단건 전송으로 비운다. 예를 들어 양쪽 모두 Byte, `NDTR=10`, `PBURST=Single`, `MBURST=INCR4`, `FTH=1/4`이면 메모리 쪽에서 **4 + 4 + 1 + 1 B**를 쓸 수 있다. `MBURST` 설정값은 `INCR4`로 유지된다. 메모리 폭이 더 큰 패킹 설정에서는 마지막 데이터가 메모리 폭의 배수인지도 확인해야 한다. 순환 모드에서 메모리 버스트를 쓴다면 버퍼 한 바퀴의 바이트 수(`NDTR × PSIZE`)를 메모리 버스트 크기의 정수배로 맞춘다. 

### PWM 실습에서 Single과 INCR4 비교하기

> `MBURST=Single`이랑 `INCR4`, PWM 사용해서 성능 차이가 얼마나 나는지 확인해 보자.

PWM의 CCR 값 배열을 DMA로 전달할 때 타이머 주기, 전송 개수, 데이터 폭, FIFO 설정을 같은 조건으로 두고 `MBURST`만 바꿔 비교한다. 타이머 요청마다 CCR에 한 값씩 쓰므로 완료까지의 시간은 요청 간격에 크게 좌우된다. 메모리 버스트의 효과를 따로 보고 싶다면 DMA2 메모리 복사에서 같은 크기의 버퍼를 옮기며 전송 완료까지 걸린 시간을 비교할 수 있다.
