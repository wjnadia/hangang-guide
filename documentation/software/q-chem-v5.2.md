---
hidden: true
---

# Q-CHEM v5.2

슈퍼컴퓨팅인프라센터 2026.11.23. 16:37

본 문서는 한강 시스템에서 Q-Chem 소프트웨어 사용을 위한 기초적인 정보를 제공하고 있습니다. 따라서 Q-Chem 소프트웨어 사용법 및 한강/리눅스 사용법 등은 포함되어 있지 않습니다. 한강/리눅스 사용법에 대한 정보는 KISTI 홈페이지 (https://www.ksc.re.kr)의 기술지원 > 지침서 내 한강 사용자 지침서 등을 참고하시기 바랍니다.

## 가. Q-Chem 소개

* Q-Chem은 분자구조, 반응성, 진동 및 NMR 스펙트럼 등을 예측하는 제일원리 양자 화학 패키지입니다.
* 자세한 사항은 Q-Chem 홈페이지를 방문하시기 바랍니다. ([https://www.q-chem.com/](https://www.q-chem.com/))

## 나. 소프트웨어 설치 정보

### 1. 설치 버전

* Q-Chem v5.2.0

### 2. 설치 위치

* /apps/commercial/qchem/v5.2

### 3. 실행 파일 경로

* /apps/commercial/qchem/v5.2/x86\_64/bin

## 다. 소프트웨어 실행 방법

### 1. 스케줄러 작업 스크립트 파일 작성

* 한강 시스템에서는 로그인 노드에서 Slurm 이라는 스케줄러를 사용하여 작업을 제출해야 합니다.
* Q-Chem을 이용하기 위해서는 특별한 환경 설정 없이 스케줄러 스크립트 파일 내 환경 설정 변수를 이용합니다.
* 예제파일 경로
  * ../../../예제.sh ->수정

※아래는 한강 시스템에서의 작업 제출 예제입니다. (단일노드에서 수행)

```bash
#단일노드 예시
#!/bin/sh
#SBATCH -J qchem-5.2.0-N1-M4-T1
#SBATCH --partition=normal_cpu
#SBATCH -N 1
#SBATCH --ntasks-per-node=4
#SBATCH --cpus-per-task=1
#SBATCH --exclusive
#SBATCH --time=05:00:00
#SBATCH --comment="field=chem;appl=q-chem"

cd $SLURM_SUBMIT_DIR

module purge
module load qchem/v5.2

INP="인풋 파일명"

export FI_MR_CACHE_MONITOR=kdreg2
export FI_CXI_RX_MATCH_MODE=hybrid

export QC=$QCHEM
export QCEXEDIR=$QCHEM/exe
export QCMPI=SLURM
export QCMPIRUN=/apps/library/openmpi/1.10.7/GNU/7.5.0/x86_64/bin/mpirun
export QCSCRATCH=/scratch/$USER/JOBSUBMIT-qchem/

export OMP_NUM_THREADS=1
export OMP_DYNAMIC=FALSE

TOTAL_CPUS=$(( SLURM_JOB_NUM_NODES * SLURM_NTASKS_PER_NODE ))

qchem -mpi -np "$TOTAL_CPUS" ${INP} ${SLURM_JOB_NAME}_${SLURM_JOB_ID}.out
```

***

※아래는 한강 시스템에서의 작업 제출 예제입니다. (멀티노드에서 수행)

```
#멀티노드 예시
#!/bin/sh
#SBATCH -J qchem-5.2.0-N2-M4-T1
#SBATCH --partition=normal_cpu
#SBATCH -N 2
#SBATCH --ntasks-per-node=4
#SBATCH --cpus-per-task=1
#SBATCH --exclusive
#SBATCH --time=05:00:00
#SBATCH --comment="field=chem;appl=q-chem"

cd $SLURM_SUBMIT_DIR

module purge
module load qchem/v5.2

INP="인풋 파일명"

export FI_MR_CACHE_MONITOR=kdreg2
export FI_CXI_RX_MATCH_MODE=hybrid

export QC=$QCHEM
export QCEXEDIR=$QCHEM/exe
export QCMPI=SLURM
export QCMPIRUN=/apps/library/openmpi/1.10.7/GNU/7.5.0/x86_64/bin/mpirun
export QCSCRATCH=/scratch/$USER/JOBSUBMIT-qchem/

export OMP_NUM_THREADS=1
export OMP_DYNAMIC=FALSE

export OMPI_MCA_btl=self,vader,tcp
export OMPI_MCA_btl_tcp_if_include=hsn0
export OMPI_MCA_oob_tcp_if_include=hsn0

NT=${SLURM_CPUS_PER_TASK}

TOTAL_CPUS=$(( SLURM_JOB_NUM_NODES * SLURM_NTASKS_PER_NODE ))

echo "Job ID: $SLURM_JOB_ID"
echo "Nodes: $SLURM_JOB_NODELIST"
echo "MPI tasks: $SLURM_NTASKS"
echo "Open MPI: $(which mpirun)"
echo "Q-Chem: $QCHEM"
echo "Total CPUs : $TOTAL_CPUS"

qchem -mpi -np "$TOTAL_CPUS" ${INP} ${SLURM_JOB_NAME}_${SLURM_JOB_ID}.out
```

* \--comment 종류 : "field=chem;appl=q-chem" 설정합니다. (없을 경우 작업이 제출되지 않습니다.)
* \--partition 종류 : cpu 노드의 작업을 하는 경우 nomal\_cpu를 사용합니다.
* 각 사용자별 홈 디렉터리 disk quota 제한이 설정되어 있으므로, 스크래치 디렉터리에서 작업 수행을 권장합니다. 특히 작업별 디렉토리를 따로 만들어 사용할것을 권장합니다.
* 사용자별 스크래치 디렉터리는 /scratch/${USER} 입니다.
* mpi rank가 256을 초과하는 작업의 경우 불가능합니다.
* 기타 Slurm에 관련된 명령어 및 사용법은 한강 사용자 지침서를 참조하시면 됩니다.

### 2. 작업 제출 방법

* 예제 : 스크립트 파일 이름이 qchem\_hangang.sh인 경우

```
$sbatch qchem_hangang.sh
```

### 3. 작업 상태 확인

```
$squeue (또는 squeue -u $USER)
```

### 4. 제출된 작업을 강제로 종료

* 사용 방법 : scancel {작업ID}
* 작업ID는 squeue 명령 실행시 제일 왼쪽에 표시되는 정보이다.
* 예제 : 작업ID가 123456789.slurm인 경우

```
$scancel 123456789
```

## 라. 테스트 환경

* 기타 예제 파일들은 ...../samples 경로에 있습니다.
