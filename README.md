# Programming & Raspberry Pi Exercises

C/C++, Python, Raspberry Pi 센서·모터 제어, 웹 연동 학습 코드를 모아 둔 저장소입니다. 파일별 독립 실습으로 구성되어 있습니다.

## 코드 찾아보기

| 위치 | 주제 |
| --- | --- |
| [C_coding/](C_coding/) | C 기초 실습 |
| [7FLASK/](7FLASK/) | 7-segment와 Flask 연동 |
| [DCmotor/](DCmotor/) | DC 모터와 웹 제어 화면 |
| [GPIO.cpp](GPIO.cpp), [GPIO.h](GPIO.h) | GPIO 관련 코드 |
| [SPI_ADC_74595_test.cpp](SPI_ADC_74595_test.cpp), [spi_595.c](spi_595.c) | SPI·ADC·shift register 실습 |
| [mcp4725_DAC.py](mcp4725_DAC.py), [sine_mcp4725_DAC.py](sine_mcp4725_DAC.py) | DAC 출력 실습 |
| [weatherStation.cpp](weatherStation.cpp), [raindrop.py](raindrop.py) | 환경 센서 실습 |
| [exam_Kmean_clusterAlgorithm.py](exam_Kmean_clusterAlgorithm.py) | 군집화 학습 예제 |

## 사용 방법

실행할 예제 하나를 선택한 뒤 해당 파일의 import/include, GPIO 핀과 장치 주소를 확인하세요. 하드웨어 실습은 Raspberry Pi와 연결된 센서·모터가 필요합니다.

파일마다 필요한 라이브러리와 실행 환경이 다르므로 저장소 전체를 실행하는 공통 명령이나 단일 의존성 목록은 제공하지 않습니다. 기존 실행 파일과 작업본은 소스와 비교할 수 있도록 함께 보관되어 있습니다.
