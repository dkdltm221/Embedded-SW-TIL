# I2C

2026-12-17

## I2C 개요

I²C는 가까운 칩이나 장치끼리 통신할 때 사용하는 직렬 버스다. **SDA(데이터)**와 **SCL(클럭)** 두 선을 여러 장치가 공유한다. 여러 마스터가 동시에 통신을 시작할 때는 SDA 상태를 비교하는 버스 중재로 전송을 이어갈 마스터를 정한다.

![SDA·SCL의 풀업 저항과 여러 장치의 공용 버스 연결](img/I2C_Diagram.jpeg)

깃에 정리된 그림을 참고했다. 그림처럼 마스터 하나에 여러 슬레이브를 연결할 수 있다.

> MCU라고 무조건 마스터가 아님. 전송을 시작하고 클럭을 보내는 놈이 마스터라는 걸 명심하라.

## I2C 버스와 GPIO 설정

> 풀업·풀다운이랑 오픈드레인은 GPIO 설정에서 둘 중 하나 고르는 줄 알았음. 왜 I²C에서는 풀업 저항을 달지?

GPIO에서 **출력 방식**은 `OTYPER`로, **내부 풀업·풀다운**은 `PUPDR`로 설정한다. 같은 핀에 오픈드레인과 풀업을 함께 설정할 수 있다. [STM32F429 GPIO 설정](https://www.st.com/resource/en/reference_manual/dm00031020-stm32f405-415-stm32f407-417-stm32f427-437-and-stm32f429-439-advanced-arm-based-32-bit-mcus-stmicroelectronics.pdf#page=280)

| 출력값 | Push-Pull | Open-Drain |
| --- | --- | --- |
| `1` | 전원 쪽으로 직접 구동해 High를 만든다. | 선을 놓는다(Hi-Z). 풀업이 있으면 High가 된다. |
| `0` | GND 쪽으로 직접 구동해 Low를 만든다. | 선을 GND로 당겨 Low를 만든다. |

- **I²C는 SDA와 SCL에 각각 풀업이 필요함.** 오픈드레인(또는 오픈컬렉터)으로 공유하는 선은 장치 하나라도 당기면 Low, 모두 놓으면 풀업에 의해 High가 된다. 풀업이 없으면 선을 놓았을 때 전압이 떠서 값이 불확실해진다. 풀다운을 쓰면 선을 놓은 상태와 Low로 당긴 상태가 둘 다 Low가 된다.
- **STM32의 I²C 핀 설정**은 Alternate Function Open-Drain이다. 보드에 외부 풀업이 달려 있으면 MCU 내부 저항 설정은 `No Pull`로 둘 수 있다.
- **왜 Push-Pull을 쓰면 충돌하냐?** ACK 구간에서 송신기가 SDA를 놓으면 수신기가 SDA를 Low로 당길 수 있다. 송신기가 High로 직접 구동하고 있으면 두 장치의 출력이 충돌한다. [NXP I²C 버스 규격](https://www.nxp.com/docs/en/user-guide/UM10204.pdf#page=10)

## I2C 프로토콜

7비트 주소로 통신할 때의 흐름이다.

```text
START → 7비트 주소 + R/W → ACK → 데이터 8비트 → ACK/NACK → … → STOP
```

1. **START** — 마스터가 SCL이 High일 때 SDA를 High에서 Low로 바꿔 전송을 시작한다.
2. **슬레이브 주소와 방향** — 마스터가 7비트 주소와 `R/W` 비트를 함께 보낸다. `R/W=0`이면 마스터가 쓰고, `R/W=1`이면 마스터가 읽는다. 버스의 장치들은 받은 주소를 자신의 주소와 비교한다. 주소가 일치하는 장치가 9번째 SCL 펄스에서 SDA를 Low로 당기면 ACK다. 아무 장치도 당기지 않으면 풀업으로 High가 유지돼 NACK가 된다.
3. **데이터 전송** — 바이트의 최상위 비트(MSB)부터 보낸다. 일반 데이터 비트는 SCL이 Low일 때 바뀌고 High일 때 안정적으로 유지된다. 바이트 하나에 데이터 8펄스와 ACK/NACK 1펄스를 쓴다.
4. **STOP** — 마스터가 SCL이 High일 때 SDA를 Low에서 High로 바꿔 전송을 끝낸다. 버스를 계속 점유하면서 다음 주소나 방향을 보내려면 반복 START를 사용할 수 있다.

**9번째 클럭은 마스터가 만들고, SDA는 해당 바이트를 받은 쪽이 응답한다.** 쓰기에서는 슬레이브가 ACK를 보내고, 읽기에서는 마스터가 다음 바이트를 더 받으려면 ACK를 보낸다. 읽기의 마지막 바이트에서는 마스터가 NACK를 보낸다. [NXP I²C 데이터 전송과 ACK](https://www.nxp.com/docs/en/user-guide/UM10204.pdf#page=10)

### 클럭 스트레칭

슬레이브는 처리할 시간이 더 필요할 때 SCL을 Low로 유지할 수 있다. 마스터는 SCL을 놓은 뒤 실제로 High가 될 때까지 기다렸다가 High 구간을 센다. 이렇게 Low 구간을 연장하는 동작을 **클럭 스트레칭**이라고 한다.

## STM32F429 I2C 컨트롤러

![I²C 컨트롤러 구조 참고 그림](img/I2C_BLOCK_DIAGRAM.png)

위 그림은 RM0090의 STM32F40x/41x 블록도다. CPU는 APB 쪽 레지스터에 접근하고, I²C 주변장치는 SDA와 SCL에서 직렬 신호를 처리한다. 송수신에 DMA를 사용하면 CPU가 바이트마다 레지스터를 읽고 쓰는 부담을 줄일 수 있다.

- **마스터** — SCL 클럭과 START·STOP을 생성한다. 여러 마스터가 공유하는 버스에서는 중재를 지원한다.
- **슬레이브** — 설정한 자체 주소와 STOP을 감지한다. 이중 주소 설정을 사용하면 두 개의 자체 주소를 인식할 수 있다. I²C 인터페이스는 7비트·10비트 주소 지정과 일반 호출을 지원한다.
- **속도와 필터** — Standard-mode는 최대 100 kHz, Fast-mode는 최대 400 kHz다. 입력에 아날로그 노이즈 필터가 있다.
- **상태와 오류** — 송수신 모드, 바이트 전송 상태, 버스 사용 여부를 플래그로 확인한다. 오류 플래그에는 중재 상실(`ARLO`), ACK 실패(`AF`), 버스 오류(`BERR`), 클럭 스트레칭을 끈 슬레이브에서의 오버런·언더런(`OVR`)이 있다.
- **인터럽트** — 주소·데이터 같은 이벤트 인터럽트와 오류 인터럽트가 각각 있다.

### 마스터 모드 설정 순서

GPIO 핀과 주변장치 클럭을 설정한 뒤, `CR1.PE=0`인 상태에서 타이밍을 설정한다.

| 레지스터 | 설정하는 값 |
| --- | --- |
| `I2C_CR2.FREQ` | I²C에 들어오는 APB1 클럭(`PCLK1`)을 MHz 단위로 설정한다. |
| `I2C_CCR` | SCL의 High·Low 구간을 정한다. Fast-mode에서는 듀티 설정도 반영한다. |
| `I2C_TRISE` | 통신 모드에서 허용하는 SCL 상승 시간을 기준으로 타이밍 보정값을 설정한다. |
| `I2C_CR1.PE` | 타이밍 설정 후 `1`로 써서 I²C 주변장치를 켠다. |

버스가 비어 있을 때 `CR1.START=1`로 START를 요청한다. START가 전송되면 `SR1.SB`가 설정되고 하드웨어가 마스터 모드로 들어간다. `CR2.ITEVTEN`을 켜면 이벤트 인터럽트가 발생한다. `SR1`을 읽은 다음 주소 바이트를 `DR`에 쓰면 `SB`가 지워진다. [STM32F429 마스터 모드와 START](https://www.st.com/resource/en/reference_manual/dm00031020-stm32f405-415-stm32f407-417-stm32f427-437-and-stm32f429-439-advanced-arm-based-32-bit-mcus-stmicroelectronics.pdf#page=849)

### 마스터 수신 (Master receiver)

- 읽기 주소를 보낸 뒤 ACK를 받으면 `SR1.ADDR`가 설정된다. `SR1`을 읽고 이어서 `SR2`를 읽으면 `ADDR`가 지워진다.
- SDA로 들어온 바이트는 시프트 레지스터를 거쳐 `DR`에 들어간다. 읽을 데이터가 생기면 `RxNE`가 설정된다. `ITEVTEN`과 `ITBUFEN`을 켜면 이 상태를 인터럽트로 받을 수 있다.
- `DR`의 이전 바이트를 읽기 전에 새 바이트까지 수신되면 `BTF`가 설정되고, 하드웨어는 데이터를 읽어 갈 때까지 SCL을 Low로 유지한다.
- 수신 중에는 `CR1.ACK`를 사용하고 마지막 바이트에는 NACK를 보낸다. 1바이트 수신에서는 `ADDR`를 지우기 전에 `ACK`를 내려야 한다. 마지막 바이트를 처리하는 설정 순서는 수신 개수에 따라 달라진다. [STM32F429 마스터 수신 흐름](https://www.st.com/resource/en/reference_manual/dm00031020-stm32f405-415-stm32f407-417-stm32f427-437-and-stm32f429-439-advanced-arm-based-32-bit-mcus-stmicroelectronics.pdf#page=853)

### SPI 비교 메모

> SPI는 칩 셀렉으로 고르고 I²C는 주소 기반임. SPI는 클럭 하나에 방향이 정해진 데이터선이 두 개.

일반적인 전이중 SPI에서는 `CS`로 장치를 선택하고 `SCK`를 공유한다. `MOSI`는 마스터에서 슬레이브로, `MISO`는 슬레이브에서 마스터로 데이터를 보낸다. I²C는 양방향 데이터선 `SDA` 한 개를 공유한다.

## CH 13. IWDG (Independent Watchdog)

감시 타이머는 소프트웨어가 멈추거나 비정상적으로 실행될 때 시스템을 복구하는 데 사용한다. STM32F429의 IWDG는 **12비트 다운 카운터**와 독립적인 내부 RC 발진기 **LSI**를 사용한다. 메인 클럭이 멈추거나 Stop·Standby에 들어가도 IWDG는 계속 동작할 수 있다. 카운터가 끝까지 내려가면 리셋 신호를 보낸다.

정상 동작 중에는 타임아웃 전에 주기적으로 카운터를 다시 로드한다.

| `IWDG_KR`에 쓰는 값 | 역할 |
| --- | --- |
| `0xCCCC` | 소프트웨어에서 IWDG를 시작한다. |
| `0x5555` | 분주기(`IWDG_PR`)와 리로드 값(`IWDG_RLR`)에 쓸 수 있게 한다. |
| `0xAAAA` | `IWDG_RLR` 값으로 카운터를 다시 로드한다. |

독립적인 감시가 필요하고 타임아웃의 정밀도 요구가 낮은 경우에 적합하다. [STM32F429 IWDG 키 레지스터](https://www.st.com/resource/en/reference_manual/dm00031020-stm32f405-415-stm32f407-417-stm32f427-437-and-stm32f429-439-advanced-arm-based-32-bit-mcus-stmicroelectronics.pdf#page=713)

## CH 14. RTC (Real-Time Clock)

RTC는 현재 시각과 날짜를 유지하는 타이머다. 32.768 kHz LSE 수정 발진기를 쓰는 경우, 프리스케일러로 나눠 달력이 1초씩 증가하도록 한다.

1. **시계(Human watch)** — 시·분·초를 센다.
2. **달력(Calendar)** — 연·월·일과 요일을 관리한다.
3. **알람(Alarm)** — 설정한 시각 또는 날짜 조건에 맞으면 이벤트를 발생시킨다.
4. **Wake-up (+ 알파)** — 설정한 간격이 지나면 CPU를 깨우는 데 사용할 수 있다.

> 시간을 다루는데 RTC는 CPU를 깨우는 기능도 있음. GPIO 인터럽트도 있고, 어떤 걸로 깨울 수 있는지는 저전력 모드마다 다름.

| 저전력 모드 | RTC로 깨우기 |
| --- | --- |
| **Sleep** | RTC 동작이 유지되고, 활성화한 RTC 인터럽트로 Sleep에서 깨어날 수 있다. |
| **Stop** | RTC 클럭이 LSE 또는 LSI라면 RTC 알람이나 Wake-up 이벤트로 깨어날 수 있다. |
| **Standby** | RTC 클럭이 LSE 또는 LSI라면 RTC 알람이나 Wake-up 이벤트로 깨어날 수 있다. |

RTC 알람과 Wake-up 인터럽트는 각각 설정할 수 있으며 EXTI를 거친다. [STM32F429 RTC와 저전력 모드](https://www.st.com/resource/en/reference_manual/dm00031020-stm32f405-415-stm32f407-417-stm32f427-437-and-stm32f429-439-advanced-arm-based-32-bit-mcus-stmicroelectronics.pdf#page=817)
