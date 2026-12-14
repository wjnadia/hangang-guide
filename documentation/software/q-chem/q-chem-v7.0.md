# Q-Chem v7.0

본 문서는 한강 시스템에서 Q-Chem 소프트웨어 사용을 위한 기초적인 정보를 제공하고 있습니다. 따라서 Q-Chem 소프트웨어 사용법 및 한강/리눅스 사용법 등은 포함되어 있지 않습니다. 한강/리눅스 사용법에 대한 정보는 KISTI 홈페이지 ([https://www.ksc.re.kr](https://www.ksc.re.kr/))의 기술지원 > 지침서 내 한강 사용자 지침서 등을 참고하시기 바랍니다.

## 가. Q-Chem 소개

Q-Chem은 분자구조, 반응성, 진동 및 NMR 스펙트럼 등을 예측하는 제일원리 양자 화학 패키지입니다.

자세한 사항은 Q-Chem 홈페이지를 방문하시기 바랍니다. ([https://www.q-chem.com/](https://www.q-chem.com/))

## 나. 소프트웨어 설치 정보

### 1. 설치 버전

Q-Chem v7.0.1 (cluster version, MVAPICH 빌드 / 한강 Cray MPICH로 실행)

### 2. 설치 위치

`/apps/commercial/qchem/v7.0`

### 3. 실행 파일 경로

`/apps/commercial/qchem/v7.0/x86_64/bin`

## 다. 소프트웨어 실행 방법

### 1. 스케줄러 작업 스크립트 파일 작성

한강 시스템에서는 로그인 노드에서 Slurm 이라는 스케줄러를 사용하여 작업을 제출해야 합니다.

Q-Chem을 이용하기 위해서는 `module load qchem/v7.0` 만 실행하면 됩니다. 실행에 필요한 환경(PrgEnv-gnu, cray-mpich, Q-Chem 경로, 라이선스, MPI 실행 방식)은 module에서 모두 설정됩니다.

{% hint style="info" %}
Q-Chem 7.0에서는 `-np N` 만 지정하면 MPI가 아니라 **스레드 N개**로 실행됩니다. MPI로 실행하려면 반드시 `-mpi` 옵션을 함께 사용하십시오.

* MPI 실행 : `qchem -mpi -np <프로세스 수> 입력파일 출력파일`
* OpenMP(스레드) 실행 : `qchem -nt <스레드 수> 입력파일 출력파일`
{% endhint %}

※아래는 한강 시스템에서의 작업 제출 예제입니다. (단일노드에서 MPI로 수행)

```bash
#!/bin/sh
#SBATCH -J qchem-7.0.1-N1-M16-T1
#SBATCH --partition=normal_cpu
#SBATCH -N 1
#SBATCH --ntasks-per-node=16
#SBATCH --cpus-per-task=1
#SBATCH --exclusive
#SBATCH --time=05:00:00
#SBATCH --comment="field=분야;appl=q-chem"

cd $SLURM_SUBMIT_DIR

module purge
module load qchem/v7.0

INP="인풋 파일명"

export QCSCRATCH=/scratch/$USER/qchem_scratch/$SLURM_JOB_ID
mkdir -p $QCSCRATCH

export OMP_NUM_THREADS=1

qchem -mpi -np $SLURM_NTASKS ${INP} ${SLURM_JOB_NAME}_${SLURM_JOB_ID}.out

rm -rf $QCSCRATCH
```

※아래는 한강 시스템에서의 작업 제출 예제입니다. (멀티노드에서 MPI로 수행)

```bash
#!/bin/sh
#SBATCH -J qchem-7.0.1-N2-M8-T1
#SBATCH --partition=normal_cpu
#SBATCH -N 2
#SBATCH --ntasks-per-node=8
#SBATCH --cpus-per-task=1
#SBATCH --exclusive
#SBATCH --time=05:00:00
#SBATCH --comment="field=분야;appl=q-chem"

cd $SLURM_SUBMIT_DIR

module purge
module load qchem/v7.0

INP="인풋 파일명"

export QCSCRATCH=/scratch/$USER/qchem_scratch/$SLURM_JOB_ID
mkdir -p $QCSCRATCH

export OMP_NUM_THREADS=1

echo "Job ID: $SLURM_JOB_ID"
echo "Nodes: $SLURM_JOB_NODELIST"
echo "MPI tasks: $SLURM_NTASKS"
echo "Q-Chem: $QCHEM"

qchem -mpi -np $SLURM_NTASKS ${INP} ${SLURM_JOB_NAME}_${SLURM_JOB_ID}.out

rm -rf $QCSCRATCH
```

※아래는 한강 시스템에서의 작업 제출 예제입니다. (단일노드에서 OpenMP 스레드로 수행)

```bash
#!/bin/sh
#SBATCH -J qchem-7.0.1-N1-T16
#SBATCH --partition=normal_cpu
#SBATCH -N 1
#SBATCH --ntasks-per-node=1
#SBATCH --cpus-per-task=16
#SBATCH --exclusive
#SBATCH --time=05:00:00
#SBATCH --comment="field=분야;appl=q-chem"

cd $SLURM_SUBMIT_DIR

module purge
module load qchem/v7.0

INP="인풋 파일명"

export QCSCRATCH=/scratch/$USER/qchem_scratch/$SLURM_JOB_ID
mkdir -p $QCSCRATCH

qchem -nt $SLURM_CPUS_PER_TASK ${INP} ${SLURM_JOB_NAME}_${SLURM_JOB_ID}.out

rm -rf $QCSCRATCH
```

* \--comment 종류 : `"field={분야};appl=q-chem"` 설정합니다. (없을 경우 작업이 제출되지 않습니다.)
* \--partition 종류 : cpu 노드의 작업을 하는 경우 `normal_cpu`를 사용합니다.
* 작업 제출 전 "lic\_check" 명령을 실행하여 라이선스 상태를 확인 후 작업을 제출하시기 바랍니다.
* MPI 실행은 module에 설정된 대로 Slurm(`srun`)을 통해 실행됩니다. `QCMPI`, `QCMPIRUN` 값을 따로 바꾸지 마십시오. (바꾸면 병렬 실행이 되지 않을 수 있습니다.)
* 진동수 계산(`JOBTYPE = FREQ`)은 MPI 실행 시 해석적 헤시안을 지원하지 않아 바로 종료됩니다. 진동수 계산은 단일노드 OpenMP(`qchem -nt`)로 수행하십시오.
* `module load qchem/v7.0` 실행 시 프로그래밍 환경이 PrgEnv-gnu + cray-mpich로 변경되며, 다른 PrgEnv 및 openmpi module은 해제됩니다.
* 각 사용자별 홈 디렉터리 disk quota 제한이 설정되어 있으므로, 스크래치 디렉터리에서 작업 수행을 권장합니다. 특히 작업별 디렉토리를 따로 만들어 사용할것을 권장합니다.
* 사용자별 스크래치 디렉터리는 `/scratch/${USER}` 입니다.
* 기타 Slurm에 관련된 명령어 및 사용법은 한강 사용자 지침서를 참조하시면 됩니다.

### 2. 작업 제출 방법

예제 : 스크립트 파일 이름이 qchem\_hangang.sh인 경우

```bash
$ sbatch qchem_hangang.sh
```

### 3. 작업 상태 확인

```bash
$ squeue -u $USER
```

### 4. 제출된 작업을 강제로 종료

사용 방법 : `scancel {작업ID}`

작업ID는 squeue 명령 실행시 제일 왼쪽에 표시되는 정보이다.

예제 : 작업ID가 123456789인 경우

```bash
$ scancel 123456789
```

## 라. 테스트 환경

* 테스트 입력 : 벤젠(C6H6) B3LYP/def2-TZVP 단일점 에너지 계산
* 파티션 : normal\_cpu (--exclusive)

| 구성                                 | 실행 방법                | 결과                     |
| ---------------------------------- | -------------------- | ---------------------- |
| 단일노드 MPI 16 프로세스                   | `qchem -mpi -np 16`  | 정상 (E = -232.33716485) |
| 멀티노드(2노드) MPI 8×2 프로세스             | `qchem -mpi -np 16`  | 정상 (E = -232.33716485) |
| 단일노드 OpenMP 16 스레드                 | `qchem -nt 16`       | 정상 (E = -232.33716483) |
| 멀티노드(4노드) MPI 16×4 프로세스            | `qchem -mpi -np 64`  | 정상 (E = -232.33716485) |
| 멀티노드(4노드) MPI 32×4 프로세스, def2-QZVP | `qchem -mpi -np 128` | 정상 (E = -232.35378466) |
| 단일노드 OpenMP 16 스레드, 진동수 계산         | `qchem -nt 16`       | 정상 (47초)               |
