# Gaussian

본 문서는 한강 시스템에서 가우시안 소프트웨어 사용을 위한 기초적인 정보를 제공하고 있습니다. 따라서, 가우시안 소프트웨어 사용법 및 한강/리눅스 사용법 등은 포함되어 있지 않습니다. 한강/리눅스 사용법에 대한 정보는 KISTI 홈페이지([https://www.ksc.re.kr](https://www.ksc.re.kr/))의 자료실 내에 누리온 사용자 지침서 등을 참고 바랍니다.

## 가. 가우시안 소개

* 가우시안은 에너지, 분자구조 및 진동주파수를 예측하는 분자 모델링 패키지이며, 화학, 물리, 생명과학, 공학 분야 연구자를 위한 프로그램입니다.
* 자세한 사항은 가우시안 사의 홈페이지를 통해 얻을 수 있습니다.
* 홈페이지 주소: [https://gaussian.com](https://gaussian.com/)

## 나. 설치 버전 및 라이선스

* KISTI 슈퍼컴퓨팅센터는 가우시안 16의 사이트 라이선스를 보유하고 있으며, 한강 시스템에는 가우시안16 Rev.c02가 설치되어있습니다.
* 현재 최신 버전인 가우시안16 Rev.c02의 경우 지원하는 GPU는 K40, K80, P100 (Rev. B.01), V100(Rev. C.01), A100(Rev. C.02)입니다.  한강 GPU인 GH200은 지원하지 않습니다. 따라서 **한강 시스템에서는 CPU 환경에서만 실행 가능**합니다.&#x20;
* 가우시안16을 사용하기 위해서는 **사용자의 계정이 가우시안 그룹(gauss group)에 등록**되어야 합니다. 가우시안 그룹 등록은 KISTI 홈페이지 또는 account@ksc.re.kr로 문의 바랍니다.
* 내 계정이 가우시안 그룹에 속해있는지 확인하는 방법은 다음과 같습니다. id 사용자ID 가우시안 그룹에 포함되어 있으면 출력 결과에 "1000009(gauss)"이 포함되어 있어야 합니다.
* 보안 문제로 사용자는 프로그램의 소스 코드에는 접근할 수 없고, 실행 파일과 기저함수(basis function)에만 접근할 수 있습니다. 실제로 프로그램을 사용하는데 아무런 지장이 없습니다.
* 가우시안에 연동하여 사용하는 프로그램을 사용하기 위해서는 사전에 일부 소스 코드 혹은 쉘 파일에 대한 접근 권한이 필요하며 (예: Gaussrate) 이 경우 KISTI 홈페이지 또는 account@ksc.re.kr 메일을 통해 요청 바랍니다.

## 다. 소프트웨어 실행 방법

### 1.환경설정

가우시안16은 module 명령을 통하여 환경을 로드할 수 있습니다.

```
$module load gaussian/g16.c02
```

### 2.스케쥴러 작업 스크립트 파일 작성

※아래는 한강 시스템에서의 작업 제출 예제입니다. (단일노드에서 수행)

```
#g16 예시
#!/bin/sh
#SBATCH --job-name=gaussian-N1-M1-T256
#SBATCH --partition=normal_cpu
#SBATCH --nodes=1
#SBATCH --exclusive
#SBATCH --ntasks-per-node=1
#SBATCH --cpus-per-task=256
#SBATCH --time=05:00:00
#SBATCH --output=slurm-%j.out
#SBATCH --comment="field=분야;appl=gaussian"

module purge
module load gaussian/g16.c02

export OMP_NUM_THREADS=256
export FI_CXI_RX_MATCH_MODE=hybrid
export FI_MR_CACHE_MONITOR=kdreg2

export GAUSS_PDEF=$SLURM_CPUS_PER_TASK
export GAUSS_MDEF="메모리 설정값"
export GAUSS_SCRDIR="/scratch/${USER}/작업 디렉토리/"

mkdir -p $GAUSS_SCRDIR
echo "GAUSS_PDEF=$SLURM_CPUS_PER_TASK"

g16 < 인풋 파일명 > ${SLURM_JOB_NAME}_${SLURM_JOB_ID}.log

RC=$?
echo "g16 exit code: $RC"

exit $RC
```

***

※아래는 한강 시스템에서의 작업 제출 예제입니다. (멀티노드에서 수행\[linda])

```
#g16.linda 예시
#!/bin/sh
#SBATCH --job-name=gaussian-N2-M1-T256
#SBATCH --partition=normal_cpu
#SBATCH --nodes=2
#SBATCH --exclusive
#SBATCH --ntasks-per-node=1
#SBATCH --cpus-per-task=256
#SBATCH --time=05:00:00
#SBATCH --output=slurm-%j.out
#SBATCH --comment="field=분야;appl=gaussian"

module purge
module load gaussian/g16.c02

export OMP_NUM_THREADS=256
export FI_CXI_RX_MATCH_MODE=hybrid
export FI_MR_CACHE_MONITOR=kdreg2

#nodelist 변수를 수정하지 마세요.
nodelist=$(scontrol show hostnames $SLURM_JOB_NODELIST \
        | sed 's/$/-hsn0/' | xargs -n1 getent hosts | awk '{print $1}' | paste -sd,)

export GAUSS_CDEF="0-$((SLURM_CPUS_PER_TASK-1))"
export GAUSS_MDEF="메모리 설정값"
export GAUSS_WDEF=${nodelist}
export GAUSS_SCRDIR="/scratch/${USER}/작업디렉토리"
export GAUSS_LFLAGS='-opt "Tsnet.Node.lindarsharg: ssh"'
mkdir -p $GAUSS_SCRDIR

g16 < 인풋파일명 > ${SLURM_JOB_NAME}_${SLURM_JOB_ID}.log

RC=$?
echo "g16 exit code: $RC"

exit $RC
```

* 한강 시스템에서는 로그인 노드에서 Slurm 스케쥴러를 사용하여 작업을 제출해야 합니다.
* \--comment="field={분야};appl=gaussian" 옵션이 없는 경우 작업이 제출되지 않습니다.
* GAUSS\_PDEF 변수는 %NProcShared 옵션과 동일하며, 입력파일에 %NProcShared 값이 있을 경우 해당 값이 적용됩니다.
  * 이 때 GAUSS\_PDEF 또는 %NProcShared의 옵션의 값이 hangang 계산노드 256코어가 장착되어져 있기 때문에 계산노드에 맞게 기입하여야 안정적인 계산 성능이 발휘됩니다.
* 작업 제출은 스크래치 디렉토리에서만 가능합니다.
* linda 작업시 --exclusive 옵션을 사용해야 합니다.
* linda 작업시 변수 nodes의 부분을 변경하지 마세요.&#x20;
* linda 작업시 GAUSS\_CDEF를 권장합니다.
* 사용자별 스크래치 디렉토리는 /scratch/${USER}입니다.
* 가우시안 입력 파일을 PC에서 작성 후 FTP로 전송한다면, 반드시 ascii mode로 전송해야만 합니다.
* 기타 Slurm에 관련된 명령어 및 사용법은 한강 사용자 지침서를 참고 바랍니다.
* Gaussian linda 사용 또한 같은 모듈로 묶여 있어 사용이 가능합니다.

### 3.GaussView 사용법

* GaussView는 GUI 기반 프로그램이기 때문에, MyKSC(웹 서비스 포털)의 VNC(원격 데스크톱)에서 실행할 수 있습니다.([MyKSC VNC 사용법](https://docs-ksc.gitbook.io/myksc-hangang/myksc/undefined-1/undefined-1/vnc-linux) 참조)
* MyKSC VNC에서 GaussView는 할당된 계산 자원의 한계로 입력 데이터 생성 및 결과 분석 용도로 사용할 것을 권장하며, 본격적인 계산 작업은 배치 작업 스케쥴러를 통해 실행해야 합니다.
