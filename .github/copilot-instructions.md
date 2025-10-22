# STM32G4 SyncPulseDisplay 프로젝트 - AI 에이전트 지침

## 프로젝트 아키텍처
STM32G474RET6 마이크로컨트롤러 프로젝트로 STM32CubeMX 코드 생성과 CMake 빌드 시스템을 사용합니다. NUCLEO-G474RE 개발 보드를 대상으로 합니다.

### 주요 구성 요소
- **타겟 MCU**: STM32G474RET6 (Cortex-M4, 512KB Flash, 128KB RAM)
- **보드**: NUCLEO-G474RE (온보드 LED, 버튼, USB-UART 브리지 포함)
- **생성된 코드**: STM32CubeMX가 `Core/` 디렉토리에서 주변장치 초기화를 관리
- **빌드 시스템**: ARM GCC 툴체인과 Debug/Release 프리셋을 사용하는 CMake

## 핵심 개발 패턴

### STM32CubeMX 통합
- **절대 수동으로 편집하지 마세요** - `/* USER CODE BEGIN */`과 `/* USER CODE END */` 블록 외부의 생성된 파일
- 모든 주변장치 설정은 STM32CubeMX의 `SyncPulseDisplay.ioc` 파일을 통해 진행
- 재생성 시 USER CODE 섹션을 제외한 모든 것이 덮어씌워짐
- 메인 애플리케이션 로직은 `Core/Src/main.c`의 USER CODE 블록에 작성

### 빌드 및 개발 워크플로우
```bash
# 구성 및 빌드 (프리셋 사용)
cmake --preset Debug
cmake --build build/Debug

# OpenOCD/ST-Link를 사용한 플래시 (일반적인 명령어)
openocd -f interface/stlink.cfg -f target/stm32g4x.cfg -c "program build/Debug/SyncPulseDisplay.elf verify reset exit"
```

### 프로젝트 구조 규칙
- `Core/Inc/`와 `Core/Src/` - STM32CubeMX 통합이 있는 애플리케이션 코드
- `Drivers/` - STM32 HAL 드라이버와 BSP (Board Support Package)
- `cmake/stm32cubemx/CMakeLists.txt` - 생성된 빌드 구성
- `cmake/gcc-arm-none-eabi.cmake` - ARM GCC 툴체인 정의

## 하드웨어별 패턴

### 주변장치 사용법
- **타이머 TIM7**: 170-1 프리스케일러, 999 주기로 구성 (170MHz에서 1ms 틱)
- **GPIO**: BSP 함수를 통해 LED_GREEN과 BUTTON_USER 사용 가능
- **USART**: 115200 보드 디버그 출력용으로 COM1 구성
- **클록**: HSE와 PLL을 사용하여 170MHz에서 실행 (Cortex-M4 최대 주파수)

### BSP 함수 사용법
```c
// 직접 HAL 호출 대신 BSP 함수 사용
BSP_LED_Init(LED_GREEN);
BSP_LED_On(LED_GREEN);
BSP_PB_Init(BUTTON_USER, BUTTON_MODE_EXTI);
BSP_COM_Init(COM1, &BspCOMInit);
```

## 코드 구성 규칙

### 새로운 기능 추가
1. **주변장치 설정**: STM32CubeMX에서 주변장치 추가 후 재생성
2. **사용자 코드**: 재생성에서 살아남기 위해 USER CODE 섹션에 로직 배치
3. **헤더**: 사용자 정의 헤더를 `Core/Inc/`에 추가하고 main.h USER CODE 섹션에 포함
4. **소스 파일**: CMakeLists.txt의 `target_sources()` 사용자 소스 부분에 추가

### 메모리 고려사항
- **Flash**: 총 512KB, `STM32G474XX_FLASH.ld`를 통해 링크
- **RAM**: 총 128KB, 스택/힙이 링커 스크립트에 정의됨
- **최적화**: Release용 `-Os`, Debug용 `-O0 -g3`

### 인터럽트 처리
- **생성된 ISR**: `stm32g4xx_it.c`에서 사용자 정의 로직을 위해 USER CODE 섹션 사용
- **콜백 패턴**: main.c USER CODE 섹션에서 `HAL_*_Callback()` 함수 구현
- **NVIC 구성**: STM32CubeMX 핀 구성을 통해 수행

## 일반적인 구현 패턴

### 오류 처리
```c
if (HAL_StatusTypeDef_Function() != HAL_OK) {
    Error_Handler(); // main.c에 정의됨, 인터럽트 비활성화 및 무한 루프
}
```

### 사용자 정의 모듈 추가
1. 적절한 디렉토리에 `.c/.h` 파일 생성
2. 생성된 파일의 USER CODE 섹션에 인클루드 추가
3. CMakeLists.txt 사용자 소스 섹션 업데이트
4. 생성된 코드와의 분리 유지

### 디버그 고려사항
- SWD 핀 (SWDIO, SWCLK, SWO)이 구성되어 사용 가능
- 디버그 출력을 위해 USART로 printf 리디렉션 사용
- 맵 파일 생성 활성화 (`-Wl,-Map=SyncPulseDisplay.map`)

## 빌드 시스템 세부사항
- **툴체인**: `arm-none-eabi-gcc`가 PATH에 있어야 함
- **타겟 플래그**: `-mcpu=cortex-m4 -mfpu=fpv4-sp-d16 -mfloat-abi=hard`
- **스펙**: 더 작은 풋프린트를 위해 newlib nano 사용
- **링커**: 메모리 사용량 출력 및 가비지 컬렉션 자동 포함

이 프로젝트를 수정할 때는 항상 STM32CubeMX 코드 생성 경계를 존중하고 하드웨어 추상화를 위해 설정된 BSP 패턴을 사용하세요.
