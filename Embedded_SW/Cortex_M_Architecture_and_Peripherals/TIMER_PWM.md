# TIMER

2026-12-14

## TIMER 장치의 용도

1. **PIT(Periodic Interrupt Timer)** — 주기적으로 인터럽트를 발생시켜 시간 지연(delay), 시간 측정, 시스템 틱(tick)에 사용한다.
2. **PWM(Pulse Width Modulation)** — 주기와 펄스 폭을 설정해 디지털 신호를 만든다.
3. **IC(Input Capture)** — 입력 신호의 에지가 들어온 순간의 카운터 값을 저장해 주기나 펄스 폭을 측정한다.

`SysTick`은 Cortex-M 코어에 들어 있는 시스템 타이머다. STM32의 `TIMx`는 MCU 주변장치이며, 사용할 수 있는 PWM이나 입력 캡처 기능은 타이머마다 다르다.

## PIT 흐름도

`hwTimerDelay(10);`으로 10 ms 시간 지연을 만든다고 해보자. 아래 예시에서는 `PITR` 값이 카운트 횟수라고 가정한다.

```text
SPCLK 2 MHz → 클럭 게이트 → ÷500 → 4 kHz → 클럭 MUX → ÷4 → PITCLK 1 kHz
```

500으로 나누면 4 kHz가 남겠지? 마지막에 4로 더 나누면 1 kHz라서 카운터가 1 ms마다 한 번 움직인다. `PITR`에 `10`을 넣으면 모듈러스 카운터에서 10번 세고 10 ms가 지난다. 주기 모드에서는 카운트가 끝나면 설정값을 다시 불러와 반복한다.

### 인터럽트로 1 ms 틱 세기

같은 예시에서 `PITR`에 `1`을 넣어 1 ms마다 인터럽트가 들어오게 하면, `tick`을 하나씩 늘려서 시작 후 얼마나 지났는지 알 수 있음.

```c
static volatile uint32_t tick = 0;

void hwtimer_isr(void)
{
    tick++;
}
```

`uint32_t` 틱 값은 최대값을 넘으면 0으로 돌아온다. 한 바퀴보다 짧은 경과 시간은 `now - start`를 같은 부호 없는 타입으로 계산하면 래핑을 넘어서도 구할 수 있다.

## STM32 타이머 동작

![STM32 타이머 블록 다이어그램](img/TIMER_회로도.png)

시간을 세는 부분은 일단 블록 다이어그램에서 `PSC`랑 `CNT`만 보면 됨.

```text
CK_PSC (분주기 입력 클럭) → PSC (분주기) → CK_CNT (카운터 클럭) → CNT (카운터)
```

### PSC (Prescaler)

`TIMx_PSC`의 `[15:0]`에 분주값을 넣는다. 카운터 클럭은 `CK_CNT = CK_PSC / (적용된 PSC 값 + 1)`이다. `PSC=0`은 분주비 `÷1`, `PSC=1`은 `÷2`를 뜻한다.

#### PSC 타이밍 그림 읽기

![업데이트 이벤트에서 PSC 값이 적용되는 타이밍](img/psc_cnt.png)

> `PSC`에 값을 넣었는데 `CK_CNT`가 바로 안 바뀜. 그림을 보니까 `FC`에서 `00`으로 넘어갈 때 `UEV`가 뜨고 그때 바뀌네. 그럼 Prescaler buffer랑 Prescaler counter는 뭐지?

그림에서 `CEN`이 올라가는 건 `TIMx_CR1.CEN`이 `0`에서 `1`로 바뀌어 카운터가 활성화되는 시점을 표시한다. 그 뒤 분주기가 내보낸 `CK_CNT`에 맞춰 `CNT`가 증가한다.

| 그림의 표시 | 역할 |
| --- | --- |
| **Prescaler control register (`TIMx_PSC`)** | 소프트웨어가 새 분주값을 써 두는 레지스터. 그림에서는 먼저 `0`에서 `1`로 바뀐다. |
| **Prescaler buffer** | 분주기가 **현재 사용 중인 설정값**을 보관하는 내부 레지스터. `UEV`가 발생하면 `TIMx_PSC`의 새 값을 가져온다. |
| **Prescaler counter** | `CK_PSC`의 입력 틱을 세는 내부 카운터. 적용값이 `1`이면 `0 → 1`을 반복하며 입력 두 틱마다 `CK_CNT` 한 틱을 만든다. |

이 그림에서는 `CNT`가 `0xFC`에서 오버플로해 `0x00`으로 돌아갈 때 `UEV`가 발생한다. 이때 buffer에 `1`이 반영돼 분주비가 `÷1`에서 `÷2`로 바뀐다. 소프트웨어에서 `TIMx_EGR.UG`로 업데이트를 발생시킬 수도 있다.

### CK_PSC 클럭 확인

> IDE에서 `PSC` 값 확인. TIM이 어느 버스에 붙었나 보니까 APB2였고, `.ioc`에서 84 MHz를 봤음. 왜 근데 `CK_PSC`가 시스템 버스 속도인 거지?

내부 클럭을 쓰면 RCC가 APB 분주 설정과 `TIMPRE` 설정을 바탕으로 `TIMxCLK`를 공급한다. STM32F429에서 `TIMPRE=0`일 때 APB 분주비가 `1`이면 타이머 클럭은 `PCLKx`와 같고, 분주비가 `2` 이상이면 `2 × PCLKx`다. CubeMX의 **Clock Configuration**에서 APB2 버스 클럭과 **APB2 timer clocks**를 확인한다.

`PSC = 0x53 = 83`이고 타이머 입력 `CK_PSC`가 84 MHz라면 다음과 같다.

```text
CK_CNT = 84,000,000 / (83 + 1) = 1,000,000 Hz
카운터 한 틱 = 1 / 1,000,000초 = 1 µs
```

84 MHz가 `PCLK2`이고 APB2 분주비가 `2`라면, `TIMPRE=0` 기준으로 타이머 입력은 168 MHz다. 같은 `PSC` 값이면 카운터 한 틱은 0.5 µs가 된다.

### ARR (Auto-Reload Register)

업카운트 모드에서는 `CNT`가 `0`부터 `ARR`까지 센 뒤 `0`으로 돌아온다. 반복 카운터를 사용하지 않을 때 업데이트 주기는 `(ARR + 1) / CK_CNT`다. 업데이트 인터럽트를 켜면 이 주기로 요청이 들어온다.

| `CK_CNT`가 1 MHz일 때 | 필요한 카운터 틱 | `ARR` |
| --- | --- | --- |
| 1 ms 주기 | 1,000 | 999 |
| 10 ms 주기 | 10,000 | 9,999 |

#### ARPE와 ARR 적용 시점

> **`ARPE=0`이면 ARR 값이 즉시 적용되는 걸 알아야 함.** Buffered라는 게 지금 바로 적용하냐, 다음 업데이트까지 기다리냐의 차이인 듯. 나중에 PWM 주기를 바꿀 때 알아야 함.

`ARPE`(Auto-reload preload enable)는 `TIMx_CR1`의 비트 7이다.

| `ARPE` | 새 `TIMx_ARR` 값이 적용되는 시점 |
| --- | --- |
| `0` | 쓰는 즉시 적용된다. 카운트 중에 쓰면 진행 중인 주기에 영향을 줄 수 있다. |
| `1` | 프리로드에 저장됐다가 다음 업데이트 이벤트(`UEV`)에서 실제 카운트에 쓰는 섀도 레지스터에 반영된다. |

### 업데이트 이벤트(UEV)와 플래그(UIF)

업카운트에서 반복 카운터를 사용하지 않고 `UDIS=0`이면, `CNT`가 오버플로하거나 소프트웨어가 `TIMx_EGR.UG`에 `1`을 쓸 때 `UEV`가 발생한다. 이때 `TIMx_PSC`의 값이 분주기 버퍼에 반영되고, `ARPE=1`이면 `TIMx_ARR`의 값도 섀도 레지스터에 반영된다.

`UIF`는 `TIMx_SR`의 업데이트 플래그다. `UDIS=0`에서 `URS=1`이면, `UG`를 써도 `UEV`로 프리로드 값은 반영된다. 이때 `UG`로는 `UIF`가 새로 설정되지 않는다.

#### UG(Update Generation) 비트

![UG로 업카운터가 0부터 다시 시작하는 타이밍](img/internal_clock_divided.png)

`UG`는 `TIMx_EGR`의 비트 0이다. `1`을 쓰면 하드웨어가 카운터와 분주기 내부 카운터를 초기화한다. 그림에서는 `UG` 뒤에 `CNT_INIT` 신호가 올라오고, 업카운터가 `0x36`에서 `0x00`으로 돌아가 다시 세기 시작한다.

## PWM (Pulse Width Modulation)

PWM은 주파수를 일정하게 유지하면서 디지털 신호의 펄스 폭을 조절하는 방식이다. 한 주기에서 High인 시간의 비율을 **듀티비(duty cycle)**라고 한다. 듀티비를 바꾸면 한 주기의 평균 전압이 달라지므로, 저역통과 필터를 거쳐 아날로그 전압처럼 사용할 수 있다.

> 듀티비가 커지면 LED는 더 밝게 빛나고 모터는 더 빨리 돌 수 있음. 그래서 밝기나 모터 속도를 PWM으로 조절할 수 있다는 거임.

High일 때의 전압은 일정하다. 듀티비를 높이면 한 주기 안에서 High가 더 오래 유지된다. 그만큼 LED가 켜져 있는 시간이 길어지고, 같은 구동 조건에서는 DC 모터에 인가되는 평균 전압이 높아진다.

### TIM4 설정과 주기 계산

> `PSC`를 알고 싶나? 그럼 TIM4 클럭을 봐야겠지. 36 MHz에서 `CK_CNT`를 1 MHz로 맞추고 싶으면 `PSC`를 35로 설정하면 됨.

STM32F429의 `TIM4`는 APB1에 연결된다. 내부 클럭을 쓰면 CubeMX의 **Clock Configuration → APB1 timer clocks**가 타이머 입력 클럭이다. 이 값이 36 MHz면 `CK_CNT = 36 MHz / (35 + 1) = 1 MHz`이고, 카운터 한 틱은 1 µs다.

업카운트, PWM mode 1, active-high 출력 기준으로 `ARR`는 전체 주기를 정하고, `CCR3`는 High 펄스의 길이를 정한다. 아래 식은 `CCR3`가 `0`부터 `ARR + 1` 사이일 때 적용된다.

```text
PWM 한 주기 = (ARR + 1) / CK_CNT
High 시간   = CCR3 / CK_CNT
듀티비      = CCR3 / (ARR + 1) × 100%
```

`CNT`가 `0`부터 `ARR`까지 세므로, 예를 들어 `CK_CNT = 1 MHz`에서 1 ms 주기(1 kHz)를 만들려면 `ARR = 999`로 설정한다. `CCR3 = 500`이면 처음 500틱 동안 High가 되어 듀티비는 50%다. CubeMX의 **Counter Period**가 `ARR`이고, 채널 3의 **Pulse**가 `CCR3`다. Auto-reload preload(`ARPE`)를 켜면 변경한 `ARR` 값은 다음 `UEV`에서 적용된다.

### CCR3과 출력이 바뀌는 시점

채널 3의 `TIM4_CCMR2.OC3M = 0b110`은 **PWM mode 1**이다. 하드웨어가 `CNT`와 `CCR3`를 비교해 `CNT < CCR3`일 때 `OC3REF`를 High로 유지한다. `CNT`가 `CCR3`에 도달하면 Low가 되고, `0 < CCR3 ≤ ARR`이면 오버플로로 `CNT`가 `0`으로 돌아갈 때 다시 High가 된다.

토글 모드(`OC3M = 0b011`)에서는 `CNT`와 `CCR3`가 일치할 때마다 출력 상태를 뒤집는다. 비교 일치로 인터럽트가 필요하면 `CC3IE`와 NVIC의 해당 IRQ를 활성화한다.

> `OC1` 앞에 있는 Output control은 보낼지 말지 정하는 곳인가?

채널 3도 같은 구조다. 비교 결과는 내부 신호 `OC3REF`이고, Output control에서 `CC3E`로 출력 활성화 여부를, `CC3P`로 극성을 정한다. GPIO를 `TIM4_CH3` 대체 기능으로 설정하면 채널의 파형이 핀으로 출력된다.

### 실습에서 소리가 안 난 이유

> 근데 소리가 안 나는 거임. `CCR`을 설정 안 해줬더라고. `ARR`을 반으로 나눈 값을 `CCR3`에 넣어줬더니 해결. 근데 왜 안 됐었지?

`CCR3`의 초기값이 `0`이면 업카운트에서 `CNT < CCR3`가 성립하는 구간이 없어서 듀티비가 0%다. Active-high 출력은 계속 Low라 버저를 구동할 펄스가 생기지 않는다. `CCR3`에 주기 틱 수의 절반인 `(ARR + 1) / 2`를 넣으면 High와 Low가 반복된다. 전체 틱 수가 짝수이면 High와 Low 유지 시간이 같아져서 듀티비가 정확히 50%가 된다.
