---
hidden: true
---

# Abaqus 사용자 지침서

본 문서는 누리온 시스템에서 ABAQUS 소프트웨어 사용을 위한 기초적인 정보를 제공하고 있습니다. 따라서, ABAQUS 소프트웨어 사용법 및 한강/리눅스 사용법은 포함되어 있지 않습니다. 한강/리눅스 사용법에 대한 정보는 KISTI 홈페이지 (https://www.ksc.re.kr)의 기술지원 > 지침서 내 한강 사용자 지침서 등을 참고 바랍니다.

## 가. 사용 신청 시 유의사항

* 사용 가능 사용자 그룹 : 대학교/산업체(중소기업)/출연연구소 사용자
* 신규사용자의 경우 KSC 홈페이지 사용 신청서 작성 시 반드시 '사용할 애플리케이션'에 Abaqus를 명시하여야 합니다.
* 기존사용자의 경우 account@ksc.re.kr로 계정, 소속, 아이디를 명기하고 신청 바랍니다.
* 산업체(중소기업) 소속의 경우 account@ksc.re.kr로 관련 서류(중소기업 확인서, 벤처기업 확인서 등)를 제출해야 합니다.
* 사용 중 소속이 변경되어 해당 소속에 해당되지 않는 경우 반드시 account@ksc.re.kr로 알려주십시오.

## 나. 사용 정책

* 사용자별 최대 40개 CPU 코어 수행 가능합니다.
* 한정된 라이선스를 슈퍼컴 사용자들이 함께 사용하므로, 사용정책 기준을 초과하여 사용할 경우 해당 작업은 관리자가 강제 종료 합니다.
* 부득이하게 많은 라이선스가 필요할 경우, KISTI 홈페이지 (https://www.ksc.re.kr)를 통해 사전에 관리자와 협의해야 합니다.
* 작업 제출 전 "lic\_check" 명령에서 메뉴 선택을 통해 라이선스 상태를 확인 한 다음 작업을 제출하시기 바랍니다.
* 로그인 노드에서의 Pre/post 작업은 허가하지 않습니다. 다만, VDI를 통해서 일부 pre/post 작업이 가능합니다.

## 다. 소프트웨어 설치 정보

### 1. 설치 버전

* 2024, 2025, 2026

### 2. 설치 위치

* /apps/commercial/abaqus

### 3. 실행 파일 경로

* /apps/commercial/abaqus/ 디렉터리 내 위치
  * v2024 : /apps/commercial/abaqus/2024/x86\_64/Commands
  * v2025 : /apps/commercial/abaqus/2025/x86\_64/Commands
  * v2026 : /apps/commercial/abaqus/2026/x86\_64/Commands

## 라. 소프트웨어 실행 방법

### 1. 실행 방법

* 다음과 같이 batch mode로 Job을 실행하기 위한 명령어를 입력합니다.
* 장시간의 계산 작업은 Slurm이라는 스케쥴러를 이용하여 작업을 제출해야 합니다.
* 작업 제출 전 "lic\_check" 명령을 실행하여 라이선스 상태를 확인 후 작업을 제출하시기 바랍니다.

### 2. 스케쥴러 작업 스크립트 파일 작성

※ 아래 예제는 한강 시스템에서 ABAQUS 2026 버전에 대한 예제입니다. (단일노드에서 수행)

```
# 단일 노드 예시
#!/bin/sh
#SBATCH -J abaqus-M10-T4
#SBATCH --partition=normal_cpu
#SBATCH -N 1
#SBATCH --exclusive
#SBATCH --ntasks-per-node=10
#SBATCH --cpus-per-task=4
#SBATCH --time=04:00:00
#SBATCH --comment="field=mae;appl=abaqus"

ulimit -s unlimited
ulimit -v unlimited
ulimit -d unlimited

module purge
module load craype-x86-turin
module load abaqus

export OMP_NUM_THREADS=4
export OMP_PROC_BIND=TRUE

input_file="s8.inp"
#TOTAL_CORES=$(($SLURM_NTASKS * $SLURM_CPUS_PER_TASK))
TOTAL_CORES=$(($SLURM_NTASKS_PER_NODE * $SLURM_CPUS_PER_TASK))

echo "SLURM_NTASKS : $SLURM_NTASKS"
echo "SLURM_NTASKS_PER_NODE : $SLURM_NTASKS_PER_NODE"
echo "total_cores : $TOTAL_CORES"
echo "OMP_NUM_THREADS: $OMP_NUM_THREADS"

abaqus j=$input_file cpus=$TOTAL_CORES int verbose=3 threads_per_mpi_process=4
```

***

※ 아래 예제는 한강 시스템에서 ABAQUS 2026 버전에 대한 예제입니다. (멀티노드에서 수행)

```
# 멀티 노드 예시
#!/bin/sh
#SBATCH -J abaqus-64core-N2-M8-T8
#SBATCH --partition=normal_cpu
#SBATCH -N 2
#SBATCH --exclusive
#SBATCH --ntasks-per-node=8
#SBATCH --cpus-per-task=8
#SBATCH --time=04:00:00
#SBATCH --comment="field=mae;appl=abaqus"

module purge
module load craype-x86-turin
module load abaqus

cd /scratch/optpar18/JOBSUBMIT-abaqus
SCRATCH_DIR="/scratch/optpar18/JOBSUBMIT-abaqus/abq-scratch_$SLURM_JOB_ID"
mkdir -p $SCRATCH_DIR

export I_MPI_HYDRA_BOOTSTRAP=slurm
export OMP_NUM_THREADS=8
export OMP_PROC_BIND=TRUE

input_file="s8.inp"
#TOTAL_CORES=$(($SLURM_JOB_NUM_NODES * $SLURM_NTASKS_PER_NODE * $SLURM_CPUS_PER_TASK))
TOTAL_CPUS=$((SLURM_NTASKS_PER_NODE * SLURM_CPUS_PER_TASK * SLURM_NNODES))
CPUS_PER_NODE=$((SLURM_NTASKS_PER_NODE * SLURM_CPUS_PER_TASK))
cat << EOF > abaqus_v6.env
abaquslm_license_file = "2501@vaccine02.ext"
mp_mode = MPI
scratch = '$SCRATCH_DIR'
mp_host_list = [
EOF

# mp_host_list 작성
for host in $(scontrol show hostname $SLURM_JOB_NODELIST); do
    echo "    ['$host', $CPUS_PER_NODE]," >> abaqus_v6.env
done

echo "]" >> abaqus_v6.env

# 디버깅용: 생성된 env 파일 내용 출력
echo "=== Generated abaqus_v6.env ==="
cat abaqus_v6.env
echo "==============================="

echo "total_cpus : $TOTAL_CPUS"
echo "OMP_NUM_THREADS: $OMP_NUM_THREADS"

abaqus j=$input_file cpus=$TOTAL_CPUS mp_mode=mpi int verbose=3 threads_per_mpi_process=8
```

* 한강 시스템에서는 로그인 노드에서 Slurm이라는 스케쥴러를 사용하여 작업을 제출해야 합니다.
* 한강 시스템에서 Slurm을 사용하는 예제 파일들이 아래의 경로에 존재하므로 사용자 작업용 파일을 만들때 이를 참고하시기 바랍니다.
* \--comment="field=mae;appl=abaqus" 옵션이 없는 경우 작업제출이 되지 않습니다.
* 작업 제출은 스크래치 디렉토리에서만 가능합니다.
* 멀티노드 작업시 --exclusive 옵션을 사용해야 합니다.
* 사용자별 스크래치 디렉토리는 /scratch/$USER입니다.
* 기타 Slrum에 관련한 명령어 및 사용법은 한강 사용자 지침서를 참조하시면 됩니다.

### 3. 작업 제출 방법

* 예제 : 스크립트 파일 이름이 abaqus.sh 인 경우

```
$sbatch abaqus.sh
```

### 4. 작업 상태 확인

```
$squeue
```

### 5. 제출된 작업을 강제로 종료

* 사용 방법 : scancel
* 작업ID는 squeue 명령어 실행 시 제일 왼쪽에 표시되는 정보입니다.
* 예제 : 작업ID가 123456789.slurm인 경우

```
$scancel 123456789
```

### 6. Slurm 상에서 사용 가능한 자원 확인

```
$sinfo
```
