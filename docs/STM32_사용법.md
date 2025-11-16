# SOEM STM32 사용 가이드

## 목차
1. [개요](#개요)
2. [하드웨어 요구사항](#하드웨어-요구사항)
3. [소프트웨어 요구사항](#소프트웨어-요구사항)
4. [프로젝트 설정](#프로젝트-설정)
5. [SOEM 포팅](#soem-포팅)
6. [예제 코드](#예제-코드)
7. [디버깅 및 문제 해결](#디버깅-및-문제-해결)

---

## 개요

SOEM(Simple Open EtherCAT Master)은 경량 EtherCAT 마스터 라이브러리로, STM32 마이크로컨트롤러에서 실시간 EtherCAT 통신을 구현할 수 있습니다.

### 주요 특징
- **경량 설계**: 약 8,500줄의 코어 코드
- **실시간 성능**: 분산 클럭(DC) 동기화 지원
- **모듈형 아키텍처**: OSAL/OSHW 추상화 계층
- **다중 프로토콜 지원**: CoE, FoE, SoE, EoE

---

## 하드웨어 요구사항

### STM32 MCU 권장 사양

| 항목 | 최소 사양 | 권장 사양 |
|------|----------|----------|
| **MCU 시리즈** | STM32F4 | STM32F7, STM32H7 |
| **Flash 메모리** | 512KB | 1MB 이상 |
| **RAM** | 128KB | 256KB 이상 |
| **CPU 속도** | 168MHz | 216MHz 이상 |
| **이더넷** | 10/100 Mbps | 10/100 Mbps |

### 추천 개발 보드
- **STM32F746G-DISCO**: ETH, 320KB RAM, 1MB Flash
- **STM32F767ZI Nucleo-144**: ETH, 512KB RAM, 2MB Flash
- **STM32H743ZI Nucleo-144**: ETH, 1MB RAM, 2MB Flash
- **STM32F429ZI Nucleo-144**: ETH, 256KB RAM, 2MB Flash

### 이더넷 PHY
- **LAN8742A** (대부분의 STM32 보드에 내장)
- **DP83848** (대체 옵션)

---

## 소프트웨어 요구사항

### 개발 환경
- **IDE**: STM32CubeIDE 또는 Keil MDK-ARM
- **HAL 라이브러리**: STM32 HAL 드라이버
- **RTOS** (선택 사항): FreeRTOS, RT-Thread, Azure RTOS

### 필수 라이브러리
- **LwIP**: 경량 TCP/IP 스택 (ETH 드라이버용)
- **CMSIS**: Cortex 마이크로컨트롤러 소프트웨어 인터페이스 표준

---

## 프로젝트 설정

### 1. STM32CubeMX 설정

#### 1.1 클럭 설정
```
- System Clock: 최대 클럭 속도 (F7: 216MHz, H7: 480MHz)
- AHB Clock: System Clock과 동일
- APB1 Clock: System Clock / 2
- APB2 Clock: System Clock과 동일
```

#### 1.2 이더넷 설정
```
ETH 설정:
  - Mode: RMII (Reduced Media Independent Interface)
  - PHY Address: 0 (LAN8742A 기본값)
  - MAC Address: 00:80:E1:00:00:00 (예시)

ETH DMA 설정:
  - RX Descriptors: 4개 이상
  - TX Descriptors: 4개 이상
  - RX Buffer Length: 1536 bytes
```

#### 1.3 GPIO 설정
```
RMII 핀:
  - RMII_REF_CLK:  PA1
  - RMII_MDIO:     PA2
  - RMII_MDC:      PC1
  - RMII_CRS_DV:   PA7
  - RMII_RXD0:     PC4
  - RMII_RXD1:     PC5
  - RMII_TX_EN:    PG11 (또는 PB11)
  - RMII_TXD0:     PG13 (또는 PB12)
  - RMII_TXD1:     PB13
```

#### 1.4 타이머 설정 (고정밀 타이밍용)
```
TIM2 설정:
  - Prescaler: (SystemClock / 1000000) - 1  // 1MHz (1μs)
  - Counter Period: 0xFFFFFFFF  // 32-bit 최대값
  - Auto-Reload Preload: Enable
```

#### 1.5 NVIC 설정
```
Interrupt Priority:
  - ETH interrupt: Priority 5
  - TIMx interrupt: Priority 6
```

### 2. FreeRTOS 설정 (선택 사항)

```c
// FreeRTOSConfig.h
#define configUSE_PREEMPTION                    1
#define configUSE_TIME_SLICING                  1
#define configCPU_CLOCK_HZ                      216000000  // STM32F7 기준
#define configTICK_RATE_HZ                      1000
#define configMAX_PRIORITIES                    7
#define configMINIMAL_STACK_SIZE                128
#define configTOTAL_HEAP_SIZE                   (64 * 1024)  // 64KB
#define configUSE_16_BIT_TICKS                  0
#define configUSE_MUTEXES                       1
#define configUSE_RECURSIVE_MUTEXES             1
```

---

## SOEM 포팅

### 1. OSAL (OS Abstraction Layer) 구현

#### 1.1 파일 구조
```
SOEM_STM32/
├── osal/
│   └── stm32/
│       ├── osal.c
│       ├── osal.h
│       └── osal_defs.h
└── oshw/
    └── stm32/
        ├── nicdrv.c
        ├── nicdrv.h
        ├── oshw.c
        └── oshw.h
```

#### 1.2 osal_defs.h 구현

```c
#ifndef _osal_defs_
#define _osal_defs_

#ifdef __cplusplus
extern "C" {
#endif

#include "stm32f7xx_hal.h"  // STM32 시리즈에 맞게 변경
#include <stdint.h>

// 타임스탬프 타입 정의
typedef int64_t ec_timet;

// 스레드/뮤텍스 정의 (FreeRTOS 사용 시)
#ifdef USE_FREERTOS
#include "FreeRTOS.h"
#include "task.h"
#include "semphr.h"

typedef TaskHandle_t    ec_threadtype;
typedef SemaphoreHandle_t ec_mutextype;

#else
// Bare-metal 구현
typedef int ec_threadtype;
typedef int ec_mutextype;
#endif

#ifdef __cplusplus
}
#endif

#endif
```

#### 1.3 osal.c 구현

```c
#include "osal.h"
#include "stm32f7xx_hal.h"

// TIM2를 1MHz (1μs) 타이머로 사용
static TIM_HandleTypeDef htim2;

// 타이머 초기화
void osal_timer_init(void)
{
    __HAL_RCC_TIM2_CLK_ENABLE();

    htim2.Instance = TIM2;
    htim2.Init.Prescaler = (SystemCoreClock / 1000000) - 1;  // 1MHz
    htim2.Init.CounterMode = TIM_COUNTERMODE_UP;
    htim2.Init.Period = 0xFFFFFFFF;  // 32-bit 최대값
    htim2.Init.ClockDivision = TIM_CLOCKDIVISION_DIV1;
    htim2.Init.AutoReloadPreload = TIM_AUTORELOAD_PRELOAD_ENABLE;

    HAL_TIM_Base_Init(&htim2);
    HAL_TIM_Base_Start(&htim2);
}

// 현재 타임스탬프 (마이크로초)
ec_timet osal_current_time(void)
{
    static uint32_t overflow_count = 0;
    static uint32_t last_count = 0;
    uint32_t current_count = __HAL_TIM_GET_COUNTER(&htim2);

    // 오버플로우 감지
    if (current_count < last_count)
    {
        overflow_count++;
    }
    last_count = current_count;

    return ((ec_timet)overflow_count << 32) | current_count;
}

// 타임스탬프 차이 계산 (마이크로초)
void osal_time_diff(ec_timet *start, ec_timet *end, ec_timet *diff)
{
    *diff = *end - *start;
}

// 마이크로초 단위 대기
void osal_usleep(uint32_t usec)
{
    uint32_t start = __HAL_TIM_GET_COUNTER(&htim2);
    while ((__HAL_TIM_GET_COUNTER(&htim2) - start) < usec)
    {
        __NOP();
    }
}

// 스레드 생성 (FreeRTOS 사용 시)
#ifdef USE_FREERTOS
int osal_thread_create(void *thandle, int stacksize,
                       void *func, void *param)
{
    BaseType_t ret;
    ret = xTaskCreate((TaskFunction_t)func, "EtherCAT",
                      stacksize / sizeof(StackType_t),
                      param, osPriorityNormal,
                      (TaskHandle_t *)thandle);
    return (ret == pdPASS) ? 1 : 0;
}

// 뮤텍스 생성
int osal_mutex_create(ec_mutextype *mutex)
{
    *mutex = xSemaphoreCreateMutex();
    return (*mutex != NULL) ? 1 : 0;
}

// 뮤텍스 잠금
int osal_mutex_lock(ec_mutextype *mutex)
{
    return (xSemaphoreTake(*mutex, portMAX_DELAY) == pdTRUE) ? 1 : 0;
}

// 뮤텍스 해제
int osal_mutex_unlock(ec_mutextype *mutex)
{
    return (xSemaphoreGive(*mutex) == pdTRUE) ? 1 : 0;
}
#else
// Bare-metal 더미 구현
int osal_thread_create(void *thandle, int stacksize,
                       void *func, void *param)
{
    return 0;
}

int osal_mutex_create(ec_mutextype *mutex)
{
    *mutex = 0;
    return 1;
}

int osal_mutex_lock(ec_mutextype *mutex)
{
    return 1;
}

int osal_mutex_unlock(ec_mutextype *mutex)
{
    return 1;
}
#endif
```

### 2. OSHW (OS Hardware Layer) 구현

#### 2.1 nicdrv.h

```c
#ifndef _nicdrv_
#define _nicdrv_

#ifdef __cplusplus
extern "C" {
#endif

#include "ethercattype.h"
#include "stm32f7xx_hal.h"

// 이더넷 버퍼 크기
#define EC_MAXBUF       1536

// 네트워크 인터페이스 정의
typedef struct
{
    ETH_HandleTypeDef *heth;
    uint8_t tx_buffer[EC_MAXBUF];
    uint8_t rx_buffer[EC_MAXBUF];
    int tx_buffer_size;
    int rx_buffer_size;
} ec_stackT;

// 함수 프로토타입
int ecx_setupnic(ecx_portt *port, const char *ifname, int secondary);
int ecx_closenic(ecx_portt *port);
void ecx_setbufstat(ecx_portt *port, int idx, int bufstat);
int ecx_getindex(ecx_portt *port);
int ecx_outframe(ecx_portt *port, int idx, int stacknumber);
int ecx_outframe_red(ecx_portt *port, int idx);
int ecx_waitinframe(ecx_portt *port, int idx, int timeout);
int ecx_srconfirm(ecx_portt *port, int idx, int timeout);

#ifdef __cplusplus
}
#endif

#endif
```

#### 2.2 nicdrv.c (핵심 부분)

```c
#include "nicdrv.h"
#include <string.h>

// 전역 ETH 핸들 (STM32CubeMX에서 생성)
extern ETH_HandleTypeDef heth;

// 네트워크 인터페이스 초기화
int ecx_setupnic(ecx_portt *port, const char *ifname, int secondary)
{
    ec_stackT *stack;

    // 스택 메모리 할당
    stack = (ec_stackT *)malloc(sizeof(ec_stackT));
    if (stack == NULL)
        return -1;

    stack->heth = &heth;
    stack->tx_buffer_size = 0;
    stack->rx_buffer_size = 0;

    port->stack.stack = stack;
    port->stack.txbuf[0] = &stack->tx_buffer[0];
    port->stack.txbuflength[0] = EC_MAXBUF;
    port->stack.rxbuf[0] = &stack->rx_buffer[0];
    port->stack.rxbufstat[0] = EC_BUF_EMPTY;

    // 이더넷 초기화 확인
    if (HAL_ETH_GetState(&heth) != HAL_ETH_STATE_READY)
    {
        free(stack);
        return -1;
    }

    return 0;
}

// 네트워크 인터페이스 종료
int ecx_closenic(ecx_portt *port)
{
    if (port->stack.stack != NULL)
    {
        free(port->stack.stack);
        port->stack.stack = NULL;
    }
    return 0;
}

// 프레임 전송
int ecx_outframe(ecx_portt *port, int idx, int stacknumber)
{
    ec_stackT *stack = (ec_stackT *)port->stack.stack;
    uint8_t *buf = (uint8_t *)port->stack.txbuf[idx];
    uint16_t len = port->stack.txbuflength[idx];

    // ETH DMA를 통한 전송
    if (HAL_ETH_Transmit(stack->heth, buf, len, 10) != HAL_OK)
    {
        return 0;
    }

    return len;
}

// 프레임 수신 대기
int ecx_waitinframe(ecx_portt *port, int idx, int timeout)
{
    ec_stackT *stack = (ec_stackT *)port->stack.stack;
    uint8_t *buf = (uint8_t *)port->stack.rxbuf[idx];
    uint32_t len = 0;
    uint32_t start_time = HAL_GetTick();

    while ((HAL_GetTick() - start_time) < timeout)
    {
        // ETH DMA를 통한 수신
        if (HAL_ETH_Receive(stack->heth, buf, &len, 1) == HAL_OK)
        {
            port->stack.rxbufstat[idx] = EC_BUF_RCVD;
            return len;
        }
    }

    return 0;
}
```

---

## 예제 코드

### 1. 메인 애플리케이션

```c
#include "main.h"
#include "ethercat.h"
#include <stdio.h>

// EtherCAT 설정
#define EC_TIMEOUTMON 500  // 타임아웃 모니터 (ms)

static char IOmap[4096];
static int expectedWKC;
static boolean needlf;
static volatile int wkc;
static boolean inOP;

// 슬레이브 상태 확인
void ecatcheck(void *ptr)
{
    int slave;

    while(1)
    {
        if(inOP && ((wkc < expectedWKC) || ec_group[0].docheckstate))
        {
            if(needlf)
            {
                needlf = FALSE;
                printf("\n");
            }

            // 슬레이브 상태 확인
            ec_group[0].docheckstate = FALSE;
            ec_readstate();

            for(slave = 1; slave <= ec_slavecount; slave++)
            {
                if((ec_slave[slave].group == 0) &&
                   (ec_slave[slave].state != EC_STATE_OPERATIONAL))
                {
                    ec_group[0].docheckstate = TRUE;

                    if(ec_slave[slave].state == (EC_STATE_SAFE_OP + EC_STATE_ERROR))
                    {
                        printf("ERROR : slave %d is in SAFE_OP + ERROR\n", slave);
                        ec_slave[slave].state = (EC_STATE_SAFE_OP + EC_STATE_ACK);
                        ec_writestate(slave);
                    }
                    else if(ec_slave[slave].state == EC_STATE_SAFE_OP)
                    {
                        printf("WARNING : slave %d is in SAFE_OP\n", slave);
                    }
                    else if(ec_slave[slave].state > EC_STATE_NONE)
                    {
                        if(ec_reconfig_slave(slave, EC_TIMEOUTMON))
                        {
                            ec_slave[slave].islost = FALSE;
                            printf("MESSAGE : slave %d reconfigured\n", slave);
                        }
                    }
                    else if(!ec_slave[slave].islost)
                    {
                        ec_statecheck(slave, EC_STATE_OPERATIONAL, EC_TIMEOUTRET);

                        if(ec_slave[slave].state == EC_STATE_NONE)
                        {
                            ec_slave[slave].islost = TRUE;
                            printf("ERROR : slave %d lost\n", slave);
                        }
                    }
                }

                if(ec_slave[slave].islost)
                {
                    if(ec_slave[slave].state == EC_STATE_NONE)
                    {
                        if(ec_recover_slave(slave, EC_TIMEOUTMON))
                        {
                            ec_slave[slave].islost = FALSE;
                            printf("MESSAGE : slave %d recovered\n", slave);
                        }
                    }
                    else
                    {
                        ec_slave[slave].islost = FALSE;
                        printf("MESSAGE : slave %d found\n", slave);
                    }
                }
            }

            if(!ec_group[0].docheckstate)
                printf("OK : all slaves resumed OPERATIONAL\n");
        }

        HAL_Delay(10);
    }
}

// EtherCAT 초기화 및 실행
void ethercat_task(void *argument)
{
    int i, oloop, iloop, chk;
    needlf = FALSE;
    inOP = FALSE;

    printf("Starting EtherCAT master\n");

    // EtherCAT 초기화
    if(ec_init("eth0"))
    {
        printf("ec_init succeeded\n");

        // 슬레이브 찾기 및 자동 설정
        if(ec_config_init(FALSE) > 0)
        {
            printf("%d slaves found and configured\n", ec_slavecount);

            // PDO 매핑
            ec_config_map(&IOmap);

            // 분산 클럭 설정
            ec_configdc();

            printf("Slaves mapped, state to SAFE_OP\n");

            // SAFE_OP 상태로 전환
            ec_statecheck(0, EC_STATE_SAFE_OP, EC_TIMEOUTSTATE * 4);

            expectedWKC = (ec_group[0].outputsWKC * 2) + ec_group[0].inputsWKC;
            printf("Calculated workcounter %d\n", expectedWKC);

            printf("Request operational state for all slaves\n");
            ec_slave[0].state = EC_STATE_OPERATIONAL;

            // 모든 슬레이브에게 출력 전송
            ec_send_processdata();
            ec_receive_processdata(EC_TIMEOUTRET);

            // OPERATIONAL 상태 요청
            ec_writestate(0);

            chk = 200;
            do
            {
                ec_send_processdata();
                ec_receive_processdata(EC_TIMEOUTRET);
                ec_statecheck(0, EC_STATE_OPERATIONAL, 50000);
            }
            while(chk-- && (ec_slave[0].state != EC_STATE_OPERATIONAL));

            if(ec_slave[0].state == EC_STATE_OPERATIONAL)
            {
                printf("Operational state reached for all slaves\n");
                inOP = TRUE;

                // 순환 통신 루프
                for(i = 1; i <= 10000; i++)
                {
                    ec_send_processdata();
                    wkc = ec_receive_processdata(EC_TIMEOUTRET);

                    if(wkc >= expectedWKC)
                    {
                        // 정상 통신
                        // 여기서 입력 데이터 처리 및 출력 데이터 갱신
                    }

                    // 사이클 타이밍 (1ms)
                    osal_usleep(1000);
                }

                inOP = FALSE;
            }
            else
            {
                printf("Not all slaves reached operational state\n");
                ec_readstate();

                for(i = 1; i <= ec_slavecount; i++)
                {
                    if(ec_slave[i].state != EC_STATE_OPERATIONAL)
                    {
                        printf("Slave %d State=0x%2.2x StatusCode=0x%4.4x : %s\n",
                               i, ec_slave[i].state, ec_slave[i].ALstatuscode,
                               ec_ALstatuscode2string(ec_slave[i].ALstatuscode));
                    }
                }
            }

            printf("Request init state for all slaves\n");
            ec_slave[0].state = EC_STATE_INIT;
            ec_writestate(0);
        }
        else
        {
            printf("No slaves found!\n");
        }

        ec_close();
    }
    else
    {
        printf("ec_init failed\n");
    }

    printf("End EtherCAT master\n");
}

int main(void)
{
    HAL_Init();
    SystemClock_Config();

    // 주변장치 초기화
    MX_GPIO_Init();
    MX_ETH_Init();
    MX_TIM2_Init();

    // OSAL 타이머 초기화
    osal_timer_init();

    printf("SOEM STM32 EtherCAT Master\n");

    // FreeRTOS 태스크 생성
    #ifdef USE_FREERTOS
    xTaskCreate(ethercat_task, "EtherCAT", 2048, NULL, osPriorityNormal, NULL);
    xTaskCreate(ecatcheck, "ECATCheck", 1024, NULL, osPriorityNormal, NULL);
    vTaskStartScheduler();
    #else
    ethercat_task(NULL);
    #endif

    while(1)
    {
        HAL_Delay(1000);
    }
}
```

### 2. 간단한 I/O 예제

```c
// 디지털 출력 슬레이브 제어 예제
void simple_io_example(void)
{
    uint8_t *outputs;
    uint8_t *inputs;

    if(ec_init("eth0"))
    {
        if(ec_config_init(FALSE) > 0)
        {
            ec_config_map(&IOmap);
            ec_configdc();

            ec_statecheck(0, EC_STATE_SAFE_OP, EC_TIMEOUTSTATE * 4);
            ec_slave[0].state = EC_STATE_OPERATIONAL;

            ec_send_processdata();
            ec_receive_processdata(EC_TIMEOUTRET);
            ec_writestate(0);
            ec_statecheck(0, EC_STATE_OPERATIONAL, EC_TIMEOUTSTATE);

            if(ec_slave[0].state == EC_STATE_OPERATIONAL)
            {
                // 슬레이브 1의 출력 포인터
                outputs = ec_slave[1].outputs;
                inputs = ec_slave[1].inputs;

                for(int i = 0; i < 1000; i++)
                {
                    // 출력 설정 (예: LED 토글)
                    outputs[0] = (i % 2) ? 0xFF : 0x00;

                    ec_send_processdata();
                    wkc = ec_receive_processdata(EC_TIMEOUTRET);

                    // 입력 읽기
                    printf("Input: 0x%02X\n", inputs[0]);

                    osal_usleep(1000);  // 1ms
                }
            }

            ec_slave[0].state = EC_STATE_INIT;
            ec_writestate(0);
        }
        ec_close();
    }
}
```

### 3. CoE (CAN over EtherCAT) SDO 읽기/쓰기

```c
// SDO 읽기 예제
int read_sdo_example(uint16 slave, uint16 index, uint8 subindex)
{
    int size;
    uint32 data;

    size = sizeof(data);

    if(ec_SDOread(slave, index, subindex, FALSE, &size, &data, EC_TIMEOUTRXM) > 0)
    {
        printf("SDO read successful: 0x%X\n", data);
        return data;
    }
    else
    {
        printf("SDO read failed\n");
        return -1;
    }
}

// SDO 쓰기 예제
int write_sdo_example(uint16 slave, uint16 index, uint8 subindex, uint32 value)
{
    int size = sizeof(value);

    if(ec_SDOwrite(slave, index, subindex, FALSE, size, &value, EC_TIMEOUTRXM) > 0)
    {
        printf("SDO write successful\n");
        return 0;
    }
    else
    {
        printf("SDO write failed\n");
        return -1;
    }
}
```

---

## 디버깅 및 문제 해결

### 1. 일반적인 문제

#### 문제: 슬레이브를 찾을 수 없음
**원인**:
- 이더넷 케이블 연결 불량
- PHY 초기화 실패
- MAC 주소 설정 오류

**해결**:
```c
// ETH 링크 상태 확인
if(HAL_ETH_GetState(&heth) == HAL_ETH_STATE_READY)
{
    printf("ETH Link UP\n");
}
else
{
    printf("ETH Link DOWN\n");
}

// PHY 레지스터 읽기
uint32_t regvalue;
HAL_ETH_ReadPHYRegister(&heth, PHY_BSR, &regvalue);
printf("PHY Basic Status: 0x%X\n", regvalue);
```

#### 문제: WKC (Working Counter) 불일치
**원인**:
- 통신 타이밍 문제
- 슬레이브 상태 오류
- 네트워크 지연

**해결**:
```c
// WKC 검증
if(wkc < expectedWKC)
{
    printf("WKC mismatch: expected=%d, actual=%d\n", expectedWKC, wkc);

    // 슬레이브 상태 확인
    ec_readstate();
    for(int i = 1; i <= ec_slavecount; i++)
    {
        printf("Slave %d: State=0x%X, WKC=%d\n",
               i, ec_slave[i].state, ec_slave[i].wkc);
    }
}
```

#### 문제: 실시간 성능 부족
**원인**:
- CPU 부하 과다
- 인터럽트 우선순위 설정 오류
- 타이머 정밀도 부족

**해결**:
```c
// 사이클 타이밍 측정
ec_timet start, end, diff;

start = osal_current_time();

ec_send_processdata();
ec_receive_processdata(EC_TIMEOUTRET);

end = osal_current_time();
osal_time_diff(&start, &end, &diff);

printf("Cycle time: %lld us\n", diff);

// 1ms 목표인 경우
if(diff > 1000)
{
    printf("WARNING: Cycle time exceeded!\n");
}
```

### 2. 디버그 출력 활성화

```c
// ec_print.c의 디버그 레벨 설정
#define EC_DEBUG_LEVEL  3  // 0=None, 1=Error, 2=Warning, 3=Info, 4=Debug

// 사용자 정의 printf 함수 (UART 출력)
int _write(int file, char *ptr, int len)
{
    HAL_UART_Transmit(&huart3, (uint8_t*)ptr, len, HAL_MAX_DELAY);
    return len;
}
```

### 3. 와이어샤크를 이용한 패킷 분석

- STM32와 PC를 이더넷 스위치로 연결
- PC에서 와이어샤크 실행
- EtherCAT 필터 적용: `ecat`
- 프레임 타입 확인:
  - `0x88A4`: EtherCAT 프레임

### 4. 메모리 사용량 최적화

```c
// ec_options.h 설정 조정
#define EC_MAXSLAVE     8       // 슬레이브 수에 맞게 조정 (기본값: 200)
#define EC_MAXBUF       4       // 버퍼 수 감소 (기본값: 16)
#define EC_MAXMBX       512     // 메일박스 크기 감소 (기본값: 1486)
#define EC_MAXGROUP     1       // 그룹 수 감소 (기본값: 2)

// 링커 스크립트에서 힙 크기 증가
_Min_Heap_Size = 0x4000;  // 16KB
_Min_Stack_Size = 0x2000; // 8KB
```

### 5. 성능 프로파일링

```c
// CPU 사용률 측정
uint32_t idle_count = 0;
uint32_t total_count = 0;

void performance_monitor(void)
{
    total_count++;

    if(/* CPU가 유휴 상태일 때 */)
    {
        idle_count++;
    }

    // 1초마다 출력
    if(total_count % 1000 == 0)
    {
        float cpu_usage = 100.0f * (1.0f - ((float)idle_count / total_count));
        printf("CPU Usage: %.2f%%\n", cpu_usage);

        idle_count = 0;
        total_count = 0;
    }
}
```

---

## 참고 자료

### 공식 문서
- **SOEM 공식 문서**: https://docs.rt-labs.com/soem
- **STM32 HAL 문서**: https://www.st.com/en/embedded-software/stm32cube-mcu-mpu-packages.html
- **EtherCAT 기술 규격**: https://www.ethercat.org/

### 예제 프로젝트
- **STM32 + SOEM GitHub**: 검색어 "STM32 SOEM EtherCAT"
- **EtherCAT 슬레이브 제조사 예제 코드**

### 도구
- **와이어샤크**: 네트워크 패킷 분석
- **TwinCAT**: EtherCAT 마스터/슬레이브 테스트
- **STM32CubeIDE**: 통합 개발 환경

---

## 라이선스

SOEM은 이중 라이선스로 제공됩니다:
- **GPLv3**: 오픈소스 프로젝트
- **Commercial License**: 상용 제품

자세한 내용은 `LICENSE.md` 파일을 참조하세요.
