# ROMS

ROMS(Regional Ocean Modeling System)는 해양 및 연안 환경을 시뮬레이션하는 지역 해양 순환 모델입니다. 이 문서는 KISTI 6호기(한강) **CPU 파티션**에서 ROMS를 설치하고 실행하는 방법을 설명합니다.

> * 기준 버전: **ROMS v3.9 (svn r1054)**
> * 6호기 기본 환경에서 추가로 설치해야 하는 필수 라이브러리는 없습니다.
> * 6호기에서는 **GNU 또는 Cray CCE 컴파일러**를 권장합니다.&#x20;

***

## 1. CPU 파티션

### 설치 환경

<table data-search="false"><thead><tr><th>항목</th><th>내용</th></tr></thead><tbody><tr><td>시스템</td><td>6호기 한강 CPU 파티션</td></tr><tr><td>OS</td><td>SUSE Linux Enterprise Server 15 SP6</td></tr><tr><td>CPU</td><td>AMD EPYC 9745 128-Core Processor × 2</td></tr><tr><td>메모리</td><td>768 GB (노드당)</td></tr><tr><td>컴파일러</td><td>GCC 14.2.0</td></tr><tr><td>MPI</td><td>Cray MPICH 9.1.0</td></tr><tr><td>ROMS</td><td>v3.9 (r1054)</td></tr></tbody></table>

### 가. 설치 방법

#### 1) 소스 다운로드

myroms.org의 svn 저장소에서 r1054를 받습니다. 다운로드 권한을 받으려면 myroms.org 포럼에 문의해야 할 수 있습니다. 소스다운로드 및 컴파일은 디버깅 노드(cdebug01 \~ cdebug04)에 접속해서 진행합니다.

```bash
$ ssh cdebug01

$ export ROMS_HOME=<ROMS 소스 경로>
$ svn checkout -r 1054 https://www.myroms.org/svn/src/trunk ${ROMS_HOME}
```

벤치마크 예제는 사용자 정의 헤더 `nwp.h`를 사용하므로 Include 디렉터리에 복사합니다.

```bash
$ cp nwp.h ${ROMS_HOME}/ROMS/Include
```

#### 2) 모듈 설정

```bash
$ module purge
$ module load PrgEnv-gnu
$ module load gcc-native/14
$ module load craype-x86-turin
$ module load cray-mpich
$ module load cray-hdf5-parallel
$ module load cray-netcdf-hdf5parallel
$ module load cray-parallel-netcdf
```

#### 3) build 디렉터리 생성 및 설치 경로 설정

ROMS는 cmake 대신 **build script(`build_roms.sh`)**&#xB85C; 빌드합니다. 샘플 build script를 복사해 수정하며, 빌드 디렉터리와 실행 파일 위치도 이 스크립트 안에서 지정합니다. (참고: [https://www.myroms.org/wiki/build\_roms](https://www.myroms.org/wiki/build_roms))

```bash
$ cd ${ROMS_HOME}
$ cp ROMS/Bin/build_roms.sh ./build_roms_hangang_gnu.sh
$ chmod +x build_roms_hangang_gnu.sh
```

build script에서 반드시 확인·수정할 항목:

| 항목                 | 설명                                           |
| ------------------ | -------------------------------------------- |
| module             | 2)의 모듈 설정과 일치하는지 확인                          |
| `MY_ROOT_DIR`      | 작업 최상위 경로                                    |
| `ROMS_ROOT_DIR`    | ROMS 소스 경로 (`${ROMS_HOME}`)                  |
| `ROMS_APPLICATION` | 응용 이름 (벤치마크: `nwp.h` → `NWP`)                |
| `FORT`             | `ftn-gnu` → `Compilers/Linux-ftn-gnu.mk`를 참조 |
| `FFLAGS`           | 컴파일 옵션 (4) 참고)                               |

> 별도의 configuration을 쓰는 경우 새로운 build script와 `*.mk` 파일을 따로 만드는 것을 권장합니다.

#### 4) cmake/make 실행 (컴파일 옵션 설정)

`FORT=ftn-gnu`로 지정하면 `Compilers/Linux-ftn-gnu.mk`의 설정을 사용하므로, 이 파일(또는 build script)에서 `FFLAGS` 등을 수정합니다.

권장 GNU 컴파일 옵션:

```makefile
FFLAGS += -O3 -ffast-math -march=znver5
```

> * `-O3`를 적용합니다. `-march=znver5`는 계산 성능에 큰 영향은 없지만 명시적으로 포함합니다.
>
> (한강 CPU 파티션, 4노드 1,024 프로세스 기준)

#### 5) 빌드 및 설치

```bash
$ ./build_roms_hangang_gnu.sh -j 8 2>&1 | tee build.log
```

**설치 확인**

빌드 로그에 별도의 성공 메시지가 없으므로 아래와 같이 확인합니다.

```bash
# 값이 0이면 오류 없음
$ grep "^Error" build.log | wc -l

# 실행 파일(romsM) 생성 확인
$ ls -al bin_gnu/
```

### 나. 실행 방법

> * 5호기와 달리 MPI 실행은 `mpirun`이 아니라 **`srun`**&#xC744; 사용합니다.
> * **MPI 태스크 수 = `NtileI × NtileJ`**&#xAC00; 되도록 입력 파일(`*.in`)의 타일 분할 값을 수정해야 합니다.

#### 입력 파일 준비

벤치마크 입력(NWP 영역) 구성:

사용할 코어 수에 맞게 `*.in` 파일의 partition 정보를 수정합니다. 예: 2,048 프로세스(8노드 × 256)

```fortran
!     NtileI == 70                              ! I-direction partition
!     NtileJ == 64                              ! J-direction partition
      NtileI == 32                              ! I-direction partition
      NtileJ == 64                              ! J-direction partition
```

#### 배치 스크립트 샘플 (`roms_cpu.sh`)

8노드 × 256 프로세스 = 2,048 MPI 태스크(`NtileI=32`, `NtileJ=64`)로 실행하는 예제입니다.

```bash
#!/bin/bash
#SBATCH --job-name=ROMS3.9_HANGANG_N08_2048P
#SBATCH --comment="field=ees;appl=roms"
#SBATCH --partition=normal_cpu
#SBATCH --nodes=8
#SBATCH --ntasks-per-node=256
#SBATCH --ntasks=2048                # NtileI x NtileJ 와 같아야 함
#SBATCH --cpus-per-task=1
#SBATCH --time=01:00:00
#SBATCH --exclusive
#SBATCH --output=%x_%j.out
#SBATCH --error=%x_%j.out

set -euo pipefail

# 1. 환경 설정
module purge
module load PrgEnv-gnu
module load gcc-native/14
module load craype-x86-turin
module load cray-mpich
module load cray-hdf5-parallel
module load cray-netcdf-hdf5parallel
module load cray-parallel-netcdf
module list

export FI_MR_CACHE_MONITOR=kdreg2
export FI_CXI_RX_MATCH_MODE=hybrid

# 2. 경로 설정
ROMS_EXE=<ROMS 소스 경로>/bin_gnu/romsM
RUN_PATH=<실행 경로>
ROMS_IN=${RUN_PATH}/roms_ens01.in

cd "${RUN_PATH}"
mkdir -p ncout
rm -f rst_ens01_prior.nc

echo "실행파일: ${ROMS_EXE}"
echo "입력파일: ${ROMS_IN}"
echo "MPI 태스크 수: ${SLURM_NTASKS} (입력 파일의 NtileI x NtileJ 와 일치해야 함)"
echo " Start time : $(date)"

# 3. 실행
time -p srun --unbuffered "${ROMS_EXE}" "${ROMS_IN}"

echo "===================================================="
echo " End time : $(date)"
echo "===================================================="
```

```bash
$ sbatch roms_cpu.sh
```

> * 노드 수를 바꿀 때는 `--nodes`, `--ntasks`와 입력 파일의 `NtileI × NtileJ`를 함께 맞춥니다.
> * 실행 시간은 출력 로그의 `time -p` 결과(`real`)로 확인할 수 있습니다.
