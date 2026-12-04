---
hidden: true
---

# ANSYS FLUENT

본 문서는 한강 시스템에서 ANSYS FLUENT 사용을 위한 기초적인 정보를 제공하고 있습니다. 따라서, ANSYS FLUENT 소프트웨어 사용법 및 6호기 시스템/리눅스 사용법 등은 포함되어 있지 않습니다. 6호기 시스템/리눅스 사용법에 대한 정보는 KISTI 홈페이지(https://wwww.ksc.re.kr)의 자료실 내에 한강 사용자 지침서 등을 참고 바랍니다.

## 가. 사용 신청 시 유의사항

* 사용 가능 사용자 그룹 : 대학교/산업체(중소기업)/출연연구소 사용자
* 신규사용자의 경우 KSC 홈페이지 사용 신청서 작성 시 반드시 '사용할 애플리케이션'에 Ansys Fluent를 명시하여야 합니다.
* 기존 사용자의 경우 account@ksc.re.kr로 계정, 소속, 아이디를 명기하고 신청 바랍니다.
* 사용 중 소속이 변경되어 해당 소속에 해당되지 않는 경우 반드시 account@ksc.re.kr로 알려 주십시오.

## 나. 사용 정책

* 한 사용자 아이디 당 최대 40개 CPU 코어로 프로그램 실행 가능합니다.
* 한정된 라이선스를 슈퍼컴 사용자들이 함께 사용하므로, 사용정책 기준을 초과하여 사용할 경우 해당 작업은 관리자가 강제 종료 합니다.
* 로그인 노드의 과부하 방지를 위해 로그인 노드에서의 pre/post 작업은 허가하지 않습니다.

## 다. 소프트웨어 설치 정보

### 1. 설치 버전

* 2026

### 2. 설치 위치

* /apps/commercial/ansys/v2026\_R1/x86\_64
* /apps/commercial/ansys/v2026\_R1/aarch64

### 3. 실행 파일 경로

* /apps/commercial/ansys/v2026\_R1/x86\_64/v261
* /apps/commercial/ansys/v2026\_R1/aarch64/ansys\_inc/v261/fluent/bin

## 라. 소프트웨어 실행 방법

* (예) fluent 2026을 사용하려면, 아래와 같이 수행합니다.

```
$module load fluent/2026
```

※ module 환경 설정 모듈 파일이 존재합니다. 위의 예제를 참고하여 알맞은 환경 설정을 하면 됩니다.

* 장시간의 계산 작업은 스케쥴러를 이용하여 작업을 제출해야 합니다.

### 1. Fluent input(journal) file 예제



### 2. 스케쥴러 작업 스크립트 파일 작성

6호기 한강 시스템에서는 로그인 노드에서 Slurm 이라는 스케쥴러를 사용하여 작업을 제출해야 합니다. 6호기 시스템에서 Slurm을 사용하는 예제 파일들이 아래의 경로에 존재하므로 사용자 작업용 파일을 만들때 이를 참고 바랍니다.

* 예제 파일
  * /apps/commercial/test\_samples/ANSYS/fluent.sh(단일노드에서 수행) -> 수정 해야함
  * /apps/commercial/test\_smaples/ANSYS/fluent.sh(멀티노드에서 수행) -> 수정 해야함

※ 아래는 한강 시스템에서의 작업 제출 예제입니다. (단일노드에서 수행)

```
# 단일노드 예시
#!/bin/sh
#SBATCH --job-name=fluent-N1-M64-T1
#SBATCH --partition=normal_cpu
#SBATCH --nodes=1
#SBATCH --exclusive
#SBATCH --ntasks-per-node=64
#SBATCH --cpus-per-task=1
#SBATCH --time=05:00:00
#SBATCH --output=slurm-%j.out
#SBATCH --comment="field=mae;appl=ansys"

module purge
module load fluent/2026_R1

export FI_CXI_RX_MATCH_MODE=hybrid
export FI_MR_CACHE_MONITOR=kdreg2

cd "${SLURM_SUBMIT_DIR}" || exit 1

TOTAL_CPUS=$((SLURM_JOB_NUM_NODES * SLURM_NTASKS_PER_NODE))

HOSTFILE="hostfile_$SLURM_JOB_ID"
scontrol show hostnames $SLURM_JOB_NODELIST | sed "s/$/:$SLURM_NTASKS_PER_NODE/" | sed 's/(x[0-9]\+)//g' | paste -s -d, > $HOSTFILE
HOST_STRING=$(cat $HOSTFILE)

fluent 3ddp -t${TOTAL_CPUS} \
            -mpi=intel \
            -cnf="${HOST_STRING}" \
            -g \
            -license=hpc_ultimate \
            -i steady.jou > ${SLURM_JOB_NAME}_${SLURM_JOB_ID}.out 2>&1
```

***

※ 아래는 한강 시스템에서의 작업 제출 예제입니다. (멀티노드에서 수행)

```
#멀티노드 예시
#!/bin/sh
#SBATCH --job-name=fluent-N4-M256-T1
#SBATCH --partition=normal_cpu
#SBATCH --nodes=4
#SBATCH --exclusive
#SBATCH --ntasks-per-node=256
#SBATCH --cpus-per-task=1
#SBATCH --time=05:00:00
#SBATCH --output=slurm-%j.out
#SBATCH --comment="field=mae;appl=ansys"

module purge
module load fluent/2026_R1

export FI_CXI_RX_MATCH_MODE=hybrid
export FI_MR_CACHE_MONITOR=kdreg2

cd "${SLURM_SUBMIT_DIR}" || exit 1

TOTAL_CPUS=$((SLURM_JOB_NUM_NODES * SLURM_NTASKS_PER_NODE))

HOSTFILE="hostfile_$SLURM_JOB_ID"
scontrol show hostnames $SLURM_JOB_NODELIST | sed "s/$/:$SLURM_NTASKS_PER_NODE/" | sed 's/(x[0-9]\+)//g' | paste -s -d, > $HOSTFILE
HOST_STRING=$(cat $HOSTFILE)

fluent 3ddp -t${TOTAL_CPUS} \
            -mpi=intel \
            -cnf="${HOST_STRING}" \
            -g \
            -license=hpc_ultimate \
            -i steady.jou > ${SLURM_JOB_NAME}_logfile.out 2>&1
```

***

※ 아래는 한강 시스템에서의 작업 제출 예제입니다. (GPU 가속기 멀티노드 수행)

```
#GPU 사용 예시
#!/bin/bash
#SBATCH --job-name=N2-gpu4
#SBATCH --partition=normal
#SBATCH --nodes=2
#SBATCH --ntasks-per-node=4
#SBATCH --cpus-per-task=1
#SBATCH --time=05:00:00
#SBATCH --gres=gpu:nvidia_gh200_120gb:4
#SBATCH --exclusive
#SBATCH --output=slurm-%j.out
#SBATCH --comment="field=mae;appl=ansys"

module purge
module load fluent/2026_R1

export FI_CXI_DISABLE_HOST_REGISTER=1
export FI_MR_CACHE_MONITOR=kdreg2
export FI_CXI_RX_MATCH_MODE=hybrid

cd "${SLURM_SUBMIT_DIR}" || exit 1

TOTAL_CPUS=$(($SLURM_NTASKS_PER_NODE * $SLURM_JOB_NUM_NODES))
HOSTFILE="hostfile_$SLURM_JOB_ID"
scontrol show hostnames $SLURM_JOB_NODELIST | sed "s/$/:$SLURM_NTASKS_PER_NODE/" | sed 's/(x[0-9]\+)//g' | paste -s -d, > $HOSTFILE
HOST_STRING=$(cat $HOSTFILE)

fluent 3ddp -t${TOTAL_CPUS} \
            -gpu=0,1,2,3 \
            -g \
            -cnf="${HOST_STRING}" \
            -license=hpc_ultimate \
            -i steady.jou > ${SLURM_JOB_NAME}_${SLURM_JOB_ID}.out 2>&1
```

* 위에서 내용을 사용자가 적절히 수정해야 합니다.
* \--comment="field=mae;appl=fluent" 옵션을 사용해야 합니다.
* gpu 사용시 노드당 할당 받을 gpu 개수만큼 ntasks-per-node에 설정해야 합니다.
* 멀티노드 작업시 --exclusive 옵션을 사용해야 합니다.
* 작업 제출은 스크래치 디렉토리에서만 가능합니다.
* 사용자별 스크래치 디렉토리는 /scratch/$USER 입니다.
* 스크래치 디스크는 작업 종료 후 일정 시간이 지나면 삭제되기 때문에, 작업이 완료 된 경우 빠른 시일 내에 백업하시길 권장합니다.
* 기타 스케줄러에 관련된 명령어 및 사용법은 누리온 사용자 지침서를 참고 바랍니다.

## 마. 작업 모니터링

### 1. 큐 조회

```
$squeue
```

### 2. 작업 제출 방법

* 예제 : 스크립트 파일 이름이 fluent.sh 인 경우

```
$sbatch fluent.sh
```

### 3. 제출된 작업을 강제로 종료

* 사용 방법 : scancel {작업ID}
* 작업ID는 squeue 명령어 실행 시 제일 왼쪽에 표시되는 정보입니다.
* 예제 : 작업ID가 123456789.slrum인 경우

```
$scancel 123456789
```
