# 시스템 개요 및 구성

## 가. 국가슈퍼컴퓨터 6호기

### 1. HPE Cray EX4000 기반 슈퍼컴퓨터

HANGANG은 모델링, 시뮬레이션, AI/ML 워크로드를 통합 지원하는 차세대 국가 플래그십 슈퍼컴퓨터입니다. GH200 기반 GPU 파티션, H200 GPU-Fat 노드, AMD Turin 기반 CPU 파티션, 205PB ClusterStor 스토리지와 HPE Slingshot 인터커넥트를 함께 제공합니다.

## 나. 시스템 구성

### 1. 계산노드

#### 1) GPU Partition

<table data-search="false"><thead><tr><th width="272.28466796875" align="center" valign="middle">구분</th><th align="center">내용</th></tr></thead><tbody><tr><td align="center" valign="middle">모델</td><td align="center">HPE Cray EX4000 MPP</td></tr><tr><td align="center" valign="middle">운영체제</td><td align="center">Cray OS (SUSE)</td></tr><tr><td align="center" valign="middle">노드수</td><td align="center">2,084개 노드 (1노드당 4개 GH200 SuperChip 탑재)</td></tr><tr><td align="center" valign="middle">CPU</td><td align="center">Arm Grace CPU / 72-core 3.1GHz / 4 CPUs per node</td></tr><tr><td align="center" valign="middle">GPU</td><td align="center">NVIDIA Hopper GPU / 4 GPUs per node (총 8,336 GPUs)</td></tr><tr><td align="center" valign="middle">메인 메모리</td><td align="center">노드 당 LPDDR5X 480GB + HBM3 384GB</td></tr><tr><td align="center" valign="middle">인터커넥트</td><td align="center">노드 당 1,600Gbps (400Gbps/GPU)</td></tr><tr><td align="center" valign="middle">이론 성능</td><td align="center">588.28PF (FP64, Peak)</td></tr></tbody></table>

#### 2) CPU Partition

<table data-search="false"><thead><tr><th align="center" valign="middle">구분</th><th align="center" valign="middle">내용</th></tr></thead><tbody><tr><td align="center" valign="middle">모델</td><td align="center" valign="middle">HPE Cray EX4000 MPP</td></tr><tr><td align="center" valign="middle">운영체제</td><td align="center" valign="middle">Cray OS (SUSE)</td></tr><tr><td align="center" valign="middle">노드수</td><td align="center" valign="middle">800개 노드</td></tr><tr><td align="center" valign="middle">CPU</td><td align="center" valign="middle">AMD EPYC 9745 / 2 CPUs per node / 256 CPU cores per node (총 1,600 CPUs)</td></tr><tr><td align="center" valign="middle">메인 메모리</td><td align="center" valign="middle">노드 당 DDR5 768GB</td></tr><tr><td align="center" valign="middle">인터커넥트</td><td align="center" valign="middle">노드 당 400Gbps</td></tr><tr><td align="center" valign="middle">이론 성능</td><td align="center" valign="middle">15.72PF (FP64, Peak)</td></tr></tbody></table>

#### 3) GPU-Fat 노드

<table data-search="false"><thead><tr><th align="center">구분</th><th align="center">내용</th></tr></thead><tbody><tr><td align="center">모델</td><td align="center">HPE Cray XD685 GPU 클러스터</td></tr><tr><td align="center">운영체제</td><td align="center">Cray OS (SUSE)</td></tr><tr><td align="center">노드수</td><td align="center">20개 노드 (1노드당 8 H200 GPU 탑재)</td></tr><tr><td align="center">CPU</td><td align="center">AMD EPYC 9355 / 2 CPUs per node / 64 CPU cores per node (총 40 CPUs)</td></tr><tr><td align="center">GPU</td><td align="center">NVIDIA H200 / 8 GPUs per node (총 160 GPUs)</td></tr><tr><td align="center">메인 메모리</td><td align="center">노드 당 DDR5 1,536GB + HBM3e 1,128GB</td></tr><tr><td align="center">인터커넥트</td><td align="center">노드 당 1,600Gbps</td></tr><tr><td align="center">이론 성능</td><td align="center">10.72PF (FP64, Peak)</td></tr></tbody></table>

#### 4) 대용량 메모리 노드

|   구분   |              내용             |
| :----: | :-------------------------: |
|   노드수  |            2개 노드            |
|   CPU  | Intel SPR 32 CPUs x 2 nodes |
| 메인 메모리 |       노드 당 48TB Memory      |

## 다. 주요 구성

### 1. GPU 계산노드

노드당 4개의 GH200 SuperChip을 탑재하며, 각 GH200은 Arm Grace CPU 72Core 3.1GHz와 NVIDIA Hopper GPU로 구성됩니다.

GH200당 LPDDR5X 120GB와 HBM3 96GB를 제공하고, CPU-GPU NVLink 900GB/s 및 GPU-GPU NVLink 150GB/s per link를 지원합니다.

### 2. 인터커넥션 네트워크

HPE Slingshot 기반 400Gbps/GPU 네트워크와 Non-blocking Dragonfly Topology를 적용합니다.

GPU 노드당 400Gbps 4포트 구성을 기반으로 파티션 간 대규모 병렬 통신과 파일 I/O 트래픽을 지원합니다.

### 3. 직접수냉식 냉각

9MW급 시스템을 대상으로 liquid-to-air-cool ratio 96:4, inlet temperature 26℃ 기준의 직접수냉식 냉각 구조를 적용합니다.

Primary side는 Facility water와 CDU, Secondary side는 CDU와 Compute 장비 사이에서 PGW를 활용해 순환합니다.

## 라. 스토리지 및 데이터 환경

한강 시스템은 고성능 스토리지 HPE Cray CS-E2000에 Lustre 병렬 파일시스템을 적용하여 HPC 시뮬레이션과 AI 학습·추론 작업을 모두 지원합니다. Flash와 HDD를 결합한 계층형(Tiered) 스토리지와 분산 메타데이터 구조를 통해, HPC의 대규모 병렬 입출력뿐 아니라 AI 환경에서 요구되는 작은 데이터 단위의 무작위 접근(Small Random Access)과 다수 파일의 동시 접근을 지원합니다.

<figure><img src="../.gitbook/assets/image (18).png" alt=""><figcaption></figcaption></figure>

#### 1) Lustre 병렬 파일시스템 구성

한강 시스템은 `/home01`, `/apps`, `/scratch`, `/appsdata`  4개의  병렬 파일시스템을 제공합니다. 전체 데이터 용량은 약 206.94 PiB이며, 총 648개의 OST(Object Storage Target)로 구성됩니다.

`/home01`과 `/apps`는 HDD 기반으로 구성되며, `/scratch와 /appsdata`와 는 Flash와 HDD 계층형으로 구성되며 파일의 속성에 따라 자동으로 데이터를 이동합니다. 파일시스템별 데이터 용량과 OST 구성은 다음과 같습니다.

<table data-header-hidden data-search="false"><thead><tr><th align="center"></th><th align="center"></th><th align="center"></th><th align="center"></th><th align="center"></th></tr></thead><tbody><tr><td align="center">파일시스템 </td><td align="center">/home01</td><td align="center">/apps</td><td align="center">/scratch</td><td align="center">/appsdata</td></tr><tr><td align="center">전체 데이터 용량</td><td align="center">5.6 PiB</td><td align="center">5.6 PiB</td><td align="center">107.3 PiB</td><td align="center">88.3 PiB</td></tr><tr><td align="center">Flash 용량</td><td align="center">-</td><td align="center">-</td><td align="center">10.9 PiB</td><td align="center">8.94PiB</td></tr><tr><td align="center">HDD 용량</td><td align="center">5.6 PiB</td><td align="center">5.6 PiB</td><td align="center">96.3 PiB</td><td align="center">79.3 PiB</td></tr><tr><td align="center">전체 OST 수</td><td align="center">8</td><td align="center">8</td><td align="center">408</td><td align="center">224</td></tr><tr><td align="center">Flash OST 수</td><td align="center">0</td><td align="center">0</td><td align="center">272</td><td align="center">112</td></tr><tr><td align="center">HDD OST 수</td><td align="center">8</td><td align="center">8</td><td align="center">136</td><td align="center">112</td></tr></tbody></table>

용량은 구성 사양 기준이며, 반올림으로 인해 세부 용량의 합과 전체 용량에 차이가 있을 수 있습니다.\
&#x20;PiB와 TiB는 각각 2⁵⁰바이트와 2⁴⁰바이트를 의미합니다.

#### 2) 스토리지 서버 및 고가용성 구성

메타데이터 처리는 MDS/MGS 노드가 담당하고, 파일 데이터 입출력은 OSS(Object Storage Server) 노드가 담당합니다. 전체 파일시스템은 MDS/MGS 28대와 OSS 196대로 구성되며, 각각 HA Pair를 구성합니다.

<table data-header-hidden><thead><tr><th align="center" valign="middle"></th><th align="center" valign="middle"></th><th align="center"></th><th align="center"></th><th align="center"></th></tr></thead><tbody><tr><td align="center" valign="middle">항목</td><td align="center" valign="middle">/home01</td><td align="center">/apps</td><td align="center">/scratch</td><td align="center">/appsdata</td></tr><tr><td align="center" valign="middle">MDS/MGS 노드</td><td align="center" valign="middle">2</td><td align="center">2</td><td align="center">12</td><td align="center">12</td></tr><tr><td align="center" valign="middle">OSS 노드</td><td align="center" valign="middle">2</td><td align="center">2</td><td align="center">136</td><td align="center">56</td></tr></tbody></table>

`/scratch`는 OSS 136대가 노드당 3개의 OST를 담당하여 총 408개의 OST를 제공합니다. 이 중 Flash OST는 272개, HDD OST는 136개입니다.

#### 3) 메타데이터 및 데이터 보호

파일과 디렉터리의 메타데이터를 저장하는 MDT(Metadata Target)는 전체 56개이며, MDU 14개에 MDU당 4개씩 구성됩니다.

| 항목         |  /home01  |   /apps   |  /scratch  |  /appsdata |
| ---------- | :-------: | :-------: | :--------: | :--------: |
| MDU 수      |     1     |     1     |      6     |      6     |
| MDT 수      |     4     |     4     |     24     |     24     |
| MDT 전체 용량  | 70.18 TiB | 70.18 TiB | 421.10 TiB | 421.10 TiB |
| 전체 inode 수 |  약 170억 개 |  약 170억 개 | 약 1,000억 개 |   1,000억 개 |

MDT당 용량은 약 17.55 TiB이며, MDT당 inode 수는 42억 개입니다. 전체(/scratch+/appsdata) inode 수는 약 2,000억 개이며, 메타데이터 용량은 데이터 용량과 구분됩니다.

#### 4) Lustre Pool 구성

계층형(Tiering) 기반의 Lustre Pool은 OST를 논리적으로 묶어 관리하는 구성입니다. `/appsdata와` `/scratch`에는 기본적으로 계층에 따라 2개의 Pool이 구성되어 있습니다.

`/scratch, /appsdata`의 Pool은 다음과 같습니다.

|             Pool 이름             |    구분    |
| :-----------------------------: | :------: |
| `scratch.flash, appsdata.flash` | Flash 계층 |
|  `scratch.disk, appsdata.disk`  |  HDD 계층  |

Pool 구성 확인 : Pool의 실제 OST 구성은 다음 명령으로 확인할 수 있습니다.

```
lfs pool_list scratch.flash
lfs pool_list scratch.disk
lfs pool_list appsdata.flash
lfs pool_list appsdata.disk
```

#### 5) 파일시스템별 용도 및 할당량

한강 시스템은 작업 특성에 따라 `/scratch`와 `/appsdata`를 구분하여 사용합니다. 두 파일시스템 모두 Flash와 HDD 계층을 제공하며, 각 용도에 맞는 데이터 배치 정책을 적용합니다.

<table data-header-hidden data-search="false"><thead><tr><th width="158" align="center"></th><th width="206" align="center"></th><th width="196" align="center"></th><th width="199" align="center"></th></tr></thead><tbody><tr><td align="center">구분</td><td align="center"><code>/home01</code></td><td align="center"><code>/scratch</code></td><td align="center"><code>/appsdata</code></td></tr><tr><td align="center">권장 용도</td><td align="center">사용자 기본 디렉터리</td><td align="center">AI 기반 응용 프로그램 및 데이터 입출력이 집중되는 작업</td><td align="center">전통적인 HPC 시뮬레이션 및 대용량 데이터 처리 작업</td></tr><tr><td align="center">주요 활용</td><td align="center">사용자의 기본환경 설정 및 코드 컴파일, 작업제출</td><td align="center">학습 데이터의 반복 읽기, 전처리, 학습 중 체크포인트 저장</td><td align="center">대용량 입력 데이터의 순차 읽기, 계산 결과 저장</td></tr><tr><td align="center">용량 한도</td><td align="center">64 GB (user)</td><td align="center">80 TB (group)</td><td align="center">20 TB (group)</td></tr><tr><td align="center">그룹별 파일 수 한도</td><td align="center">50만 개</td><td align="center">500만 개</td><td align="center">500만 개</td></tr><tr><td align="center">자동 삭제 기준</td><td align="center">해당 없음</td><td align="center">마지막 접근 후 15일 경과</td><td align="center">해당 없음</td></tr><tr><td align="center">데이터 보유 기간</td><td align="center">계정 만료 후 6개월 (180일)</td><td align="center">해당 없음</td><td align="center">계정 만료 후 1개월</td></tr></tbody></table>

할당량은 그룹 구성원이 공동으로 사용하는 한도입니다. 용량 또는 파일 수 중 하나라도 한도에 도달하면 파일 생성이나 데이터 저장이 제한됩니다.\
\* 추가 쿼터 요구사항에 대해서는 별도의  요금 정책에 따라 사용량 단위로 과금 됩니다.

#### 6) 작업별 사용 가이드

* **AI 작업:** `/scratch` 사용을 권장합니다. 학습 데이터를 반복적으로 읽거나 다수 GPU가 동시에 입출력하는 작업에 맞춰 활용합니다.
* **전통 HPC 작업:** `/appsdata` 사용을 권장합니다. 대용량 데이터를 순차적으로 읽고 쓰는 시뮬레이션과 계산 작업에 활용합니다.

위 구분은 권장 용도이며, 실제 성능은 파일 크기, 접근 방식, 데이터 배치 및 시스템 부하에 따라 달라집니다. 작은 파일을 과도하게 생성하지 않도록 하고, 가능한 경우 데이터를 적절한 크기의 파일로 묶어 사용합니다.

#### 7) 데이터 보존 정책

**/home01** 파일시스템은 로그인 시 기본 위치인 홈 디렉터리로, 소스 코드·스크립트·환경 설정 파일처럼 용량이 작고 중요한 파일을 보관합니다. 쿼터는 사용자별 64 GB, 파일 수 50만 개입니다. 퍼지 대상이 아니며 계정 활성 기간에는 주기적으로 백업합니다. 계정 만료 후에는 백업을 중단하고 테이프 라이브러리에 6개월간 보관한 뒤 삭제합니다.

**/scratch** 파일시스템은계산 작업 중 입출력 데이터를 위한 고속 병렬 파일시스템으로, 그룹(과제)별 80 TB, 파일 수 500만 개가 제공됩니다. **마지막 접근 시각(Access Time)을 기준으로 15일 동안 접근하지 않은 데이터를 자동으로 삭제하는 퍼지(purge) 정책이** 적용되며, 백업은 지원하지 않습니다. 퍼지는 계정 만료 후에도 동일하게 적용되므로, 재사용할 입력 데이터, 최종 결과물 및 보존이 필요한 체크포인트 등은 삭제 전에 별도의 보관 공간으로 복사해야 합니다.&#x20;

**/appsdata** 파일시스템은 AI 환경의 코드·모델, 계약 기간 동안 유지해야 하는 데이터, 여러 사용자가 함께 쓰는 공유 데이터를 위한 공간입니다. 쿼터는 그룹(과제)별 20 TB, 파일 수 500만 개입니다. 퍼지 대상에서 제외되어 계약 기간 동안 데이터가 유지되지만 백업은 지원하지 않습니다. 계정 만료 후 1개월까지 보존한 뒤 삭제합니다.

**사용자 Archiving**은 사용자가 직접 장기 보관할 자료를 아카이빙하는 저장소로, 그룹(과제)별 100 TB, 파일 수 100만 개가 제공됩니다. 자주 쓰지 않지만 계약 종료 후에도 보관이 필요한 자료에 적합합니다. 계정 만료 후 1년까지 보존한 뒤 삭제합니다.

<figure><img src="../.gitbook/assets/image (17).png" alt=""><figcaption></figcaption></figure>

#### 8) 스토리지 쿼터 증설 및 과금 (안)  &#x20;

( 최종 결정시 야래의 과금 정책은 변경될 수 있습니다.)

**기본 쿼터와 증설**\
계산노드 사용요금에는 스토리지 기본 사용료가 포함되어 있어, 그룹(과제)별 기본 쿼터(/scratch 80 TB·500만 개, /appsdata 20 TB·500만 개)는 별도 비용 없이 사용할 수 있습니다. 기본 쿼터가 부족하면 용량과 파일 수를 각각 그룹 단위로 추가 증설할 수 있습니다. 쿼터가 늘어나도 퍼지·만료 후 보존 등 파일시스템별 데이터 보존 정책은 동일하게 적용됩니다.

**증설 사용료** \
추가 쿼터는 용량 100 TB, 파일 수 100만 개를 각각 1단위로 하며, 할당받은 쿼터를 기준으로 과금합니다(실사용량과 무관). /scratch는 단위당 610원/시간입니다. /appsdata는 퍼지 없이 데이터를 계속 보존하므로 단위당 1,220원/시간 입니다. 예를 들어 /scratch에 용량 100 TB와 파일 수 100만 개를 함께 증설하면 610원 + 610원 = 1,220원/시간입니다.

| 구분        |                증설 단위                |   시간당  |    1일   |          6개월          |            1년           |
| --------- | :---------------------------------: | :----: | :-----: | :-------------------: | :---------------------: |
| /scratch  | <p>용량 100 TB <br>또는 파일 수 100만 개</p> |  610원  | 14,640원 | 2,671,800원 (2.67 SRU) |  5,343,600원 (5.34 SRU)  |
| /appsdata | <p>용량 100 TB <br>또는 파일 수 100만 개</p> | 1,220원 | 29,280원 | 5,343,600원 (5.34 SRU) | 10,687,200원 (10.69 SRU) |

**증설 한도와 신청 제한**\
그룹당 최대 추가 증설량은 /scratch 500 TB·1,000만 개, /appsdata 200 TB·500만 개입니다. 파일시스템 전체 사용률이 용량 70% 또는 파일 수 50%를 넘으면 해당 파일시스템의 증설 신청을 받지 않습니다.

**신청 및 납부**\
증설은 계산노드 계약 신청 시 또는 사용 기간 중에 신청할 수 있습니다. 사용료는 계약 만료일까지 남은 기간으로 계산하며, 6개월 단위 정액형 또는 남은 일수 기준 일할형 중 선택합니다. 납부는 SRU(1 SRU = 100만 원)로 환산해 세 가지 중 선택합니다.

* 계약 시 증설분을 함께 납부
* 사용 기간 중 추가 납부
* 이미 계약한 SRU 잔량에서 차감(차감한 만큼 계산 시간이 줄어듦)

**종료**\
증설 쿼터는 계산노드 계약 종료일에 함께 종료되어 기본 쿼터로 돌아가며, 이후 데이터는 파일시스템별 보존 정책에 따라 처리됩니다.

## 마. 사용자 환경

<table><thead><tr><th width="180.96044921875" align="center">구분</th><th align="center">내용</th></tr></thead><tbody><tr><td align="center">운영체제</td><td align="center">Cray OS (SUSE)</td></tr><tr><td align="center">스케줄러</td><td align="center">Slurm</td></tr><tr><td align="center">컴파일러</td><td align="center">HPE Compile Environment, Intel oneAPI, AMD AOCC compiler</td></tr><tr><td align="center">디버깅·프로파일링</td><td align="center">NVIDIA Nsight, Cray Comparative Debugger, Cray Programming Environment</td></tr><tr><td align="center">라이브러리·프레임워크</td><td align="center">HPE Cray MPI, OpenMPI, NVIDIA HPC SDK, PyTorch, Quantum Interface Library</td></tr><tr><td align="center">웹 서비스</td><td align="center">MyKSC 기반 VS Code, RStudio, JupyterLab, File Browser, Web Terminal, VNC, Batch Job launch</td></tr></tbody></table>

