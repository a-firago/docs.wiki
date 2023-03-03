# Overview
This page is a collection of notes on how to build and boot various pieces of software for StarFive Visionfive2 board.

# Debug UART
UART settings - 115200 8n1

![image](https://user-images.githubusercontent.com/126761959/222820025-ffd09148-bf74-4574-a641-d155d4bd5e77.png)

# Boot Mode Settings
| Boot Mode      | RGPIO_0 | RGPIO_1 |
|----------------|---------|---------|
| QSPI NOR Flash | 0       | 0       |
| SDIO3.0        | 1       | 0       |
| eMMC           | 0       | 1       |
| UART           | 1       | 1       |

![image](https://user-images.githubusercontent.com/126761959/222820491-0d6e6450-40b9-4543-b60f-c18683a45343.png)

# References
* [Quick Start Guide](https://doc-en.rvspace.org/VisionFive2/PDF/VisionFive2_QSG.pdf)
* [JH7110 Boot User Guide](https://doc-en.rvspace.org/VisionFive2/Developer_Guide/JH7110_Boot_UG.pdf)

