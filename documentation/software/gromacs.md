# GROMACS

GROMACS는 생체분자 시스템을 주 대상으로 하는 분자동역학(MD) 시뮬레이션 프로그램입니다. 이 문서는 KISTI 6호기(한강) **CPU 파티션**과 **GPU 파티션(GH200)**&#xC5D0;서 GROMACS를 설치하고 실행하는 방법을 설명합니다.

> * 기준 버전: **GROMACS 2025.4**
> * GPU 파티션에서는 **Grace CPU 전용 빌드**와 **CUDA 빌드** 두 가지를 사용할 수 있습니다.

{% hint style="info" %}
GROMACS 2025.4, 2026.4가 한강 시스템에 설치되어 있습니다. 직접 설치하지 않고 사용하려면 각 배치 스크립트 샘플의 **시스템 설치 모듈 사용** 탭을 참고하세요. 설치된 버전은 `module avail gromacs`로 확인할 수 있습니다.
{% endhint %}

***

## 1. CPU 파티션

### 설치 환경

<table data-search="false"><thead><tr><th>항목</th><th>내용</th></tr></thead><tbody><tr><td>시스템</td><td>6호기 한강 CPU 파티션</td></tr><tr><td>OS</td><td>SUSE Linux Enterprise Server 15 SP6</td></tr><tr><td>CPU</td><td>AMD EPYC 9745 128-Core Processor × 2</td></tr><tr><td>메모리</td><td>768 GB (노드당)</td></tr><tr><td>컴파일러</td><td>Cray CCE 21.0.0 (PrgEnv-cray)</td></tr><tr><td>MPI</td><td>Cray MPICH 9.1.0</td></tr><tr><td>FFT</td><td>cray-fftw</td></tr><tr><td>GROMACS</td><td>2025.4</td></tr></tbody></table>

### 가. 설치 방법

#### 1) 소스 다운로드

디버깅 노드(cdebug01\~cdebug04)에 접속해서 진행합니다.

```bash
$ ssh cdebug01

$ wget https://ftp.gromacs.org/gromacs/gromacs-2025.4.tar.gz
$ tar xzf gromacs-2025.4.tar.gz
$ cd gromacs-2025.4
```

#### 2) 모듈 설정

```bash
$ module purge
$ module load PrgEnv-cray/8.6.0
$ module load craype-x86-turin
$ module load cray-fftw
$ module load cmake/4.2.3

$ GCCDIR=/usr/lib64/gcc/x86_64-suse-linux/14
$ export CFLAGS="--gcc-install-dir=$GCCDIR"
$ export CXXFLAGS="--gcc-install-dir=$GCCDIR"
```

#### 3) build 디렉터리 생성 및 설치 경로 설정

GROMACS는 소스 디렉터리 안에 **build 디렉터리를 별도로 만들어** 컴파일합니다. 재빌드 시에는 build 디렉터리를 삭제한 뒤 진행해야 합니다.

```bash
$ cd <GROMACS 소스 경로>
$ mkdir build_cray_base    # 이 경로에서 컴파일 진행됨
$ cd build_cray_base
$ INSTALL_PATH=<설치 경로>
```

#### 4) cmake 실행

```bash
$ export CC=cc CXX=CC FC=ftn

$ cmake .. \
  -DCMAKE_INSTALL_PREFIX=$INSTALL_PATH \
  -DCMAKE_BUILD_TYPE=Release \
  -DCMAKE_PREFIX_PATH=$FFTW_ROOT \
  -DGMX_BUILD_OWN_FFTW=OFF \
  -DGMX_FFT_LIBRARY=fftw3 \
  -DGMX_MPI=ON \
  -DGMX_OPENMP=ON \
  -DGMX_CYCLE_SUBCOUNTERS=ON \
  -DGMX_GPU=OFF \
  -DGMX_SIMD=AVX_512 \
  -DGMX_USE_RDTSCP=ON \
  -DGMX_HWLOC=OFF \
  -DGMX_OPENMP_MAX_THREADS=512 \
  -DGMX_INSTALL_NBLIB_API=OFF \
  -DGMXAPI=OFF 2>&1 | tee config.log
```

#### 5) 빌드 및 설치

```bash
$ make -j 8 2>&1 | tee make.log
$ make install
```

**설치 확인**

정상적으로 설치되면 `<설치 경로>/bin` 아래에 실행 파일 `gmx_mpi`와 환경 설정 스크립트 `GMXRC`가 생성됩니다.

```bash
$ ls $INSTALL_PATH/bin
demux.pl  gmx-completion.bash  gmx-completion-gmx_mpi.bash  gmx_mpi  GMXRC  GMXRC.bash  GMXRC.csh  GMXRC.zsh  xplor2gmx.pl
```

### 나. 실행 방법

> * 5호기와 달리 MPI 실행은 `mpirun`이 아니라 **`srun`**&#xC744; 사용합니다.
> * 2일 이상 실행이 필요한 경우 `--partition=long_cpu`를 사용합니다.

#### 입력 파일 준비

예제 입력(STMV, 1,066,628 atoms)은 GROMACS heterogeneous parallelization benchmark(Zenodo 3893789)에서 받습니다. 압축을 해제한 디렉터리 아래 `stmv/topol.tpr`를 사용합니다.

```bash
$ wget https://zenodo.org/records/3893789/files/GROMACS_heterogeneous_parallelization_benchmark_info_and_systems_JCP.tar.gz
$ tar xzf GROMACS_heterogeneous_parallelization_benchmark_info_and_systems_JCP.tar.gz
```

#### 배치 스크립트 샘플 (`gromacs_cpu.sh`)

1노드 × 256 MPI rank(rank당 OpenMP 1 thread)로 실행하는 예제입니다. (1 Node, 256 Procs/N, 1 Thread/P)

{% tabs %}
{% tab title="시스템 설치 모듈 사용" %}
```bash
#!/bin/bash
#SBATCH --job-name=gromacs_cpu
#SBATCH --comment="field=mse;appl=gromacs"
#SBATCH --partition=normal_cpu
#SBATCH --nodes=1
#SBATCH --ntasks-per-node=256       # MPI rank 수/노드
#SBATCH --cpus-per-task=1           # OpenMP thread 수/rank
#SBATCH --time=01:00:00
#SBATCH --exclusive
#SBATCH --output=%x_%j.out
#SBATCH --error=%x_%j.out

# 1. 환경 설정 (시스템 설치 모듈 사용)
module purge
module load PrgEnv-cray/8.6.0
module load craype-x86-turin
module load cray-fftw
module load gromacs/2025.4

TPR=<STMV 경로>/stmv/topol.tpr

ulimit -s unlimited
export FI_CXI_RX_MATCH_MODE=hybrid
export FI_MR_CACHE_MONITOR=kdreg2
export OMP_NUM_THREADS=${SLURM_CPUS_PER_TASK}
export OMP_PLACES=cores
export OMP_PROC_BIND=close
export GMX_MAXBACKUP=-1             # 반복 실행 시 #md.log.1# 백업 파일 생성 방지

cd ${SLURM_SUBMIT_DIR}

# 2. 실행
srun --cpu-bind=cores gmx_mpi mdrun -s ${TPR} -g md_${SLURM_JOB_ID}.log \
  -notunepme -ntomp ${OMP_NUM_THREADS} -pin on -pinstride 1 \
  -pme cpu -nb cpu -bonded cpu -update cpu -dlb yes \
  -v -resethway -nsteps 50000 -noconfout

grep "Performance:" md_${SLURM_JOB_ID}.log
```
{% endtab %}

{% tab title="직접 설치한 경우" %}
```bash
#!/bin/bash
#SBATCH --job-name=gromacs_cpu
#SBATCH --comment="field=mse;appl=gromacs"
#SBATCH --partition=normal_cpu
#SBATCH --nodes=1
#SBATCH --ntasks-per-node=256       # MPI rank 수/노드
#SBATCH --cpus-per-task=1           # OpenMP thread 수/rank
#SBATCH --time=01:00:00
#SBATCH --exclusive
#SBATCH --output=%x_%j.out
#SBATCH --error=%x_%j.out

# 1. 환경 설정 (빌드에 사용한 모듈과 동일하게 로드)
module purge
module load PrgEnv-cray/8.6.0
module load craype-x86-turin
module load cray-fftw

GMX_DIR=<설치 경로>
TPR=<STMV 경로>/stmv/topol.tpr

ulimit -s unlimited
export FI_CXI_RX_MATCH_MODE=hybrid
export FI_MR_CACHE_MONITOR=kdreg2
export OMP_NUM_THREADS=${SLURM_CPUS_PER_TASK}
export OMP_PLACES=cores
export OMP_PROC_BIND=close
export GMX_MAXBACKUP=-1             # 반복 실행 시 #md.log.1# 백업 파일 생성 방지

cd ${SLURM_SUBMIT_DIR}

# 2. 실행
srun --cpu-bind=cores ${GMX_DIR}/bin/gmx_mpi mdrun -s ${TPR} -g md_${SLURM_JOB_ID}.log \
  -notunepme -ntomp ${OMP_NUM_THREADS} -pin on -pinstride 1 \
  -pme cpu -nb cpu -bonded cpu -update cpu -dlb yes \
  -v -resethway -nsteps 50000 -noconfout

grep "Performance:" md_${SLURM_JOB_ID}.log
```
{% endtab %}
{% endtabs %}

```bash
$ sbatch gromacs_cpu.sh
```

> * 성능은 로그 파일 끝의 `Performance:` 줄에서 확인합니다. 단위는 ns/day와 hour/ns입니다.

***

## 2. GPU 파티션 (GH200 Grace CPU)

### 설치 환경

<table data-search="false"><thead><tr><th>항목</th><th>내용</th></tr></thead><tbody><tr><td>시스템</td><td>6호기 한강 GPU 파티션</td></tr><tr><td>OS</td><td>SUSE Linux Enterprise Server 15 SP6</td></tr><tr><td>CPU</td><td>NVIDIA GH200 Grace 72-Core Processor × 4</td></tr><tr><td>메모리</td><td>480 GB (노드당)</td></tr><tr><td>컴파일러</td><td>GNU 14.3.0 (PrgEnv-gnu)</td></tr><tr><td>MPI</td><td>Cray MPICH 9.0.1</td></tr><tr><td>FFT</td><td>cray-fftw</td></tr><tr><td>GROMACS</td><td>2025.4</td></tr></tbody></table>

### 가. 설치 방법

#### 1) 소스 다운로드

디버깅 노드(gdebug01 또는 gdebug02)에 접속해서 진행합니다. 소스는 CPU 파티션과 동일하게 받아 압축을 해제합니다.

```bash
$ ssh gdebug01

$ wget https://ftp.gromacs.org/gromacs/gromacs-2025.4.tar.gz
$ tar xzf gromacs-2025.4.tar.gz
$ cd gromacs-2025.4
```

#### 2) 모듈 설정

```bash
$ module purge
$ module load PrgEnv-gnu/8.6.0
$ module load craype-arm-grace
$ module swap cray-mpich/9.1.0 cray-mpich/9.0.1
$ module load cray-fftw
$ module load cmake/4.2.3
```

#### 3) build 디렉터리 생성 및 설치 경로 설정

```bash
$ cd <GROMACS 소스 경로>
$ mkdir build_gnu_grace_base    # 이 경로에서 컴파일 진행됨, 재빌드 시 build 디렉터리 삭제 후 진행해야 함
$ cd build_gnu_grace_base
$ INSTALL_PATH=<설치 경로>
```

#### 4) cmake 실행

```bash
$ export CC=cc CXX=CC FC=ftn

$ cmake .. \
  -DCMAKE_INSTALL_PREFIX=$INSTALL_PATH \
  -DCMAKE_C_COMPILER=cc \
  -DCMAKE_CXX_COMPILER=CC \
  -DMPI_C_COMPILER=cc \
  -DMPI_CXX_COMPILER=CC \
  -DCMAKE_BUILD_TYPE=Release \
  -DCMAKE_PREFIX_PATH=$FFTW_ROOT \
  -DGMX_BUILD_OWN_FFTW=OFF \
  -DGMX_FFT_LIBRARY=fftw3 \
  -DGMX_GPU=OFF \
  -DGMX_MPI=ON \
  -DGMX_OPENMP=ON \
  -DGMX_SIMD=AUTO \
  -DGMX_CYCLE_SUBCOUNTERS=ON \
  -DGMX_HWLOC=OFF \
  -DGMX_OPENMP_MAX_THREADS=512 \
  -DGMX_INSTALL_NBLIB_API=OFF \
  -DGMXAPI=OFF 2>&1 | tee config.log
```

#### 5) 빌드 및 설치

```bash
$ make -j 8 2>&1 | tee make.log
$ make install
```

정상 완료 시 `<설치 경로>/bin` 아래에 `gmx_mpi`와 `GMXRC`가 생성됩니다. (CPU 파티션의 설치 확인 예시 참고)

### 나. 실행 방법

> * GPU를 사용하지 않고 노드의 Grace CPU 288코어만 사용합니다.
> * 입력 파일은 CPU 파티션의 입력 파일 준비와 동일합니다.

#### 배치 스크립트 샘플 (`gromacs_grace.sh`)

1노드 × 288 MPI rank(rank당 OpenMP 1 thread)로 실행하는 예제입니다. (1 Node, 288 Procs/N, 1 Thread/P)

{% tabs %}
{% tab title="시스템 설치 모듈 사용" %}
```bash
#!/bin/bash
#SBATCH --job-name=gromacs_grace
#SBATCH --comment="field=mse;appl=gromacs"
#SBATCH --partition=normal
#SBATCH --nodes=1
#SBATCH --ntasks-per-node=288
#SBATCH --gres=gpu:4
#SBATCH --time=01:00:00
#SBATCH --output=%x_%j.out
#SBATCH --error=%x_%j.out

# 1. 환경 설정 (시스템 설치 모듈 사용)
module purge
module load PrgEnv-gnu/8.6.0
module load craype-arm-grace
module swap cray-mpich/9.1.0 cray-mpich/9.0.1
module load cray-fftw
module load gromacs/2025.4_cpu

TPR=<STMV 경로>/stmv/topol.tpr

ulimit -s unlimited
export FI_MR_CACHE_MONITOR=kdreg2
export FI_CXI_RX_MATCH_MODE=hybrid
export OMP_NUM_THREADS=1
export GMX_MAXBACKUP=-1

cd ${SLURM_SUBMIT_DIR}

# 2. 실행
srun --cpus-per-task=1 --cpu-bind=cores gmx_mpi mdrun -s ${TPR} -g md_${SLURM_JOB_ID}.log \
  -ntomp 1 -pin on -pme cpu -nb cpu -bonded cpu -update cpu -dlb yes \
  -v -notunepme -resethway -nsteps 50000 -noconfout

grep "Performance:" md_${SLURM_JOB_ID}.log
```
{% endtab %}

{% tab title="직접 설치한 경우" %}
```bash
#!/bin/bash
#SBATCH --job-name=gromacs_grace
#SBATCH --comment="field=mse;appl=gromacs"
#SBATCH --partition=normal
#SBATCH --nodes=1
#SBATCH --ntasks-per-node=288
#SBATCH --gres=gpu:4
#SBATCH --time=01:00:00
#SBATCH --output=%x_%j.out
#SBATCH --error=%x_%j.out

# 1. 환경 설정 (빌드에 사용한 모듈과 동일하게 로드)
module purge
module load PrgEnv-gnu/8.6.0
module load craype-arm-grace
module swap cray-mpich/9.1.0 cray-mpich/9.0.1
module load cray-fftw

GMX_DIR=<설치 경로>
TPR=<STMV 경로>/stmv/topol.tpr

ulimit -s unlimited
export FI_MR_CACHE_MONITOR=kdreg2
export FI_CXI_RX_MATCH_MODE=hybrid
export OMP_NUM_THREADS=1
export GMX_MAXBACKUP=-1

cd ${SLURM_SUBMIT_DIR}

# 2. 실행
srun --cpus-per-task=1 --cpu-bind=cores ${GMX_DIR}/bin/gmx_mpi mdrun -s ${TPR} -g md_${SLURM_JOB_ID}.log \
  -ntomp 1 -pin on -pme cpu -nb cpu -bonded cpu -update cpu -dlb yes \
  -v -notunepme -resethway -nsteps 50000 -noconfout

grep "Performance:" md_${SLURM_JOB_ID}.log
```
{% endtab %}
{% endtabs %}

```bash
$ sbatch gromacs_grace.sh
```

***

## 3. GPU 파티션 (GH200, CUDA 버전)

### 설치 환경

<table data-search="false"><thead><tr><th>항목</th><th>내용</th></tr></thead><tbody><tr><td>시스템</td><td>6호기 한강 GPU 파티션</td></tr><tr><td>OS</td><td>SUSE Linux Enterprise Server 15 SP6</td></tr><tr><td>CPU</td><td>NVIDIA GH200 Grace 72-Core Processor × 4</td></tr><tr><td>메모리</td><td>480 GB (노드당)</td></tr><tr><td>컴파일러</td><td>GNU 14.3.0 (PrgEnv-gnu) + CUDA 12.8</td></tr><tr><td>MPI</td><td>Cray MPICH 9.0.1 (CUDA 12.x와 호환)</td></tr><tr><td>FFT</td><td>자체 빌드 FFTW (CPU), cuFFT (GPU)</td></tr><tr><td>GROMACS</td><td>2025.4</td></tr></tbody></table>

### 가. 설치 방법

#### 1) 소스 다운로드

디버깅 노드(gdebug01 또는 gdebug02)에 접속해서 진행합니다. 소스는 CPU 파티션과 동일하게 받아 압축을 해제합니다.

```bash
$ ssh gdebug01

$ wget https://ftp.gromacs.org/gromacs/gromacs-2025.4.tar.gz
$ tar xzf gromacs-2025.4.tar.gz
$ cd gromacs-2025.4
```

#### 2) 모듈 설정

```bash
$ module purge
$ module load PrgEnv-gnu
$ module load craype-arm-grace
$ module swap cray-mpich/9.1.0 cray-mpich/9.0.1    # CUDA 12.x는 cray-mpich/9.0.1과 호환
$ module load cuda/12.8
$ module swap cray-libsci cray-libsci/25.09.0
$ module load cray-pmi/6.1.16
$ module load craype-accel-nvidia90                # 반드시 cuda 모듈 다음
$ module load cmake/4.4.3
$ export LD_LIBRARY_PATH=${CRAY_LD_LIBRARY_PATH}:${LD_LIBRARY_PATH}    # 9.0.1 MPI/GTL 우선
```

#### 3) build 디렉터리 생성 및 설치 경로 설정

```bash
$ cd <GROMACS 소스 경로>
$ mkdir build_gnu_gpu_base    # 이 경로에서 컴파일 진행됨, 재빌드 시 build 디렉터리 삭제 후 진행해야 함
$ cd build_gnu_gpu_base
$ INSTALL_PATH=<설치 경로>
```

#### 4) cmake 실행

`GMX_BUILD_OWN_FFTW=ON`이면 cmake 단계에서 FFTW 소스를 내려받아 함께 빌드합니다.

```bash
$ export CC=cc CXX=CC FC=ftn

$ cmake .. \
  -DCMAKE_INSTALL_PREFIX=$INSTALL_PATH \
  -DCMAKE_C_COMPILER=cc \
  -DCMAKE_CXX_COMPILER=CC \
  -DCMAKE_CUDA_HOST_COMPILER=$(which g++-14) \
  -DCMAKE_CUDA_FLAGS="-I${MPICH_DIR}/include" \
  -DMPI_C_COMPILER=cc \
  -DMPI_CXX_COMPILER=CC \
  -DGMX_GPU=CUDA \
  -DCMAKE_CUDA_ARCHITECTURES=90 \
  -DGMX_MPI=ON \
  -DGMX_OPENMP=ON \
  -DGMX_SIMD=AUTO \
  -DGMX_BUILD_OWN_FFTW=ON \
  -DGMX_FFT_LIBRARY=fftw3 \
  -DGMX_INSTALL_NBLIB_API=OFF \
  -DCMAKE_BUILD_TYPE=Release 2>&1 | tee config.log
```

#### 5) 빌드 및 설치

```bash
$ make -j 8 2>&1 | tee make.log
$ make install
```

정상 완료 시 `<설치 경로>/bin` 아래에 `gmx_mpi`와 `GMXRC`가 생성됩니다. (CPU 파티션의 설치 확인 예시 참고)

### 나. 실행 방법

> * GPU 1개당 MPI rank 1개를 배치합니다 (`--ntasks-per-node`를 `--gres=gpu:` 값과 같게 설정).
> * 입력 파일은 CPU 파티션의 입력 파일 준비와 동일합니다.

#### 배치 스크립트 샘플 (`gromacs_gpu.sh`)

1노드 × GPU 4개, GPU당 1 MPI rank, rank당 72 threads로 실행하는 예제입니다. (1 Node, 4 GPUs/N, 1 Proc/G, 72 Thrds/P)

{% tabs %}
{% tab title="시스템 설치 모듈 사용" %}
```bash
#!/bin/bash
#SBATCH --job-name=gromacs_gpu
#SBATCH --comment="field=mse;appl=gromacs"
#SBATCH --partition=normal
#SBATCH --nodes=1
#SBATCH --ntasks-per-node=4
#SBATCH --cpus-per-task=72
#SBATCH --gres=gpu:4
#SBATCH --time=01:00:00
#SBATCH --exclusive
#SBATCH --output=%x_%j.out
#SBATCH --error=%x_%j.out

# 1. 환경 설정 (시스템 설치 모듈 사용)
module purge
module load PrgEnv-gnu
module load craype-arm-grace
module swap cray-mpich/9.1.0 cray-mpich/9.0.1    # CUDA 12.x는 cray-mpich/9.0.1과 호환
module load cuda/12.8
module swap cray-libsci cray-libsci/25.09.0
module load cray-pmi/6.1.16
module load craype-accel-nvidia90                # 반드시 cuda 모듈 다음
module load gromacs/2025.4_gpu

TPR=<STMV 경로>/stmv/topol.tpr

ulimit -s unlimited
export FI_CXI_DISABLE_HOST_REGISTER=1
export FI_MR_CACHE_MONITOR=kdreg2
export FI_CXI_RX_MATCH_MODE=hybrid
export OMP_NUM_THREADS=${SLURM_CPUS_PER_TASK}
export MPICH_GPU_SUPPORT_ENABLED=1      # GPU 직접 통신
export GMX_FORCE_GPU_AWARE_MPI=1
export GMX_ENABLE_DIRECT_GPU_COMM=1

cd ${SLURM_SUBMIT_DIR}

# 2. 실행 (GPU당 1 rank, rank마다 GH200 소켓 1개 할당)
srun --cpus-per-task=${SLURM_CPUS_PER_TASK} --cpu-bind=none \
  gmx_mpi mdrun -s ${TPR} -deffnm md \
    -nb gpu -pme gpu -bonded gpu -update gpu -npme 1 \
    -ntomp ${OMP_NUM_THREADS} -pin on \
    -nsteps 50000 -v

grep "Performance:" md.log
```
{% endtab %}

{% tab title="직접 설치한 경우" %}
```bash
#!/bin/bash
#SBATCH --job-name=gromacs_gpu
#SBATCH --comment="field=mse;appl=gromacs"
#SBATCH --partition=normal
#SBATCH --nodes=1
#SBATCH --ntasks-per-node=4
#SBATCH --cpus-per-task=72
#SBATCH --gres=gpu:4
#SBATCH --time=01:00:00
#SBATCH --exclusive
#SBATCH --output=%x_%j.out
#SBATCH --error=%x_%j.out

# 1. 환경 설정 (빌드에 사용한 모듈과 동일하게 로드)
module purge
module load PrgEnv-gnu
module load craype-arm-grace
module swap cray-mpich/9.1.0 cray-mpich/9.0.1    # CUDA 12.x는 cray-mpich/9.0.1과 호환
module load cuda/12.8
module swap cray-libsci cray-libsci/25.09.0
module load cray-pmi/6.1.16
module load craype-accel-nvidia90                # 반드시 cuda 모듈 다음
export LD_LIBRARY_PATH=${CRAY_LD_LIBRARY_PATH}:${LD_LIBRARY_PATH}

GMX_DIR=<설치 경로>
TPR=<STMV 경로>/stmv/topol.tpr

ulimit -s unlimited
export FI_CXI_DISABLE_HOST_REGISTER=1
export FI_MR_CACHE_MONITOR=kdreg2
export FI_CXI_RX_MATCH_MODE=hybrid
export OMP_NUM_THREADS=${SLURM_CPUS_PER_TASK}
export MPICH_GPU_SUPPORT_ENABLED=1      # GPU 직접 통신
export GMX_FORCE_GPU_AWARE_MPI=1
export GMX_ENABLE_DIRECT_GPU_COMM=1

cd ${SLURM_SUBMIT_DIR}

# 2. 실행 (GPU당 1 rank, rank마다 GH200 소켓 1개 할당)
srun --cpus-per-task=${SLURM_CPUS_PER_TASK} --cpu-bind=none \
  ${GMX_DIR}/bin/gmx_mpi mdrun -s ${TPR} -deffnm md \
    -nb gpu -pme gpu -bonded gpu -update gpu -npme 1 \
    -ntomp ${OMP_NUM_THREADS} -pin on \
    -nsteps 50000 -v

grep "Performance:" md.log
```
{% endtab %}
{% endtabs %}

```bash
$ sbatch gromacs_gpu.sh
```

> * `-npme 1`은 GPU 4개 중 1개를 PME 계산 전용으로 사용합니다.
