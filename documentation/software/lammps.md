# LAMMPS

LAMMPS(Large-scale Atomic/Molecular Massively Parallel Simulator)는 분자동역학(MD) 시뮬레이션 프로그램입니다. 이 문서는 KISTI 6호기(한강) **CPU 파티션**과 **GPU 파티션(GH200)**&#xC5D0;서 LAMMPS를 설치하고 실행하는 방법을 설명합니다.

> * 이 문서는 LAMMPS 소스의 **stable\_30Sep2026** 버전 기준입니다.
> * GPU 파티션에서는 **GPU 패키지**와 **KOKKOS 패키지** 두 가지 가속 방식을 사용할 수 있습니다.

{% hint style="info" %}
LAMMPS 30Sep2026이 시스템에 설치되어 있습니다. 직접 설치하지 않고 사용하려면 각 배치 스크립트 샘플의 **시스템 설치 모듈 사용** 탭을 참고하세요. 설치된 버전은 `module avail lammps`로 확인할 수 있습니다.&#x20;
{% endhint %}

## 1. CPU 파티션

### 설치 환경

<table data-search="false"><thead><tr><th>항목</th><th>내용</th></tr></thead><tbody><tr><td>시스템</td><td>6호기 한강 CPU 파티션</td></tr><tr><td>OS</td><td>SUSE Linux Enterprise Server 15 SP6</td></tr><tr><td>CPU</td><td>AMD EPYC 9745 128-Core Processor × 2</td></tr><tr><td>메모리</td><td>768 GB (노드당)</td></tr><tr><td>컴파일러</td><td>GNU (PrgEnv-gnu)</td></tr><tr><td>MPI</td><td>Cray MPICH 9.1.0</td></tr><tr><td>LAMMPS</td><td>stable_30Sep2026</td></tr></tbody></table>

### 가. 설치 방법

#### 1) 소스 다운로드

디버깅 노드(cdebug01\~cdebug04)에 접속해서 진행합니다.

```bash
$ ssh cdebug01
$ git clone https://github.com/lammps/lammps.git
$ cd lammps    # 다운 받은 소스 경로로 이동
$ git checkout stable_30Sep2026
```

#### 2) 모듈 설정

GNU 컴파일러 환경을 로드합니다.

```bash
$ module purge
$ module load craype-x86-turin
$ module load xpmem
$ module load PrgEnv-gnu
$ module load cray-fftw
```

#### 3) build 디렉터리 생성 및 설치 경로 설정

LAMMPS는 소스 디렉터리 안에 **build 디렉터리를 별도로 만들어** 컴파일합니다. 재빌드 시에는 build 내용을 삭제한 뒤 진행해야 합니다.

```bash
$ cd <LAMMPS 소스 경로>
$ mkdir build    # 이 경로에서 컴파일 진행됨
$ cd build
$ INSTALL_PATH=<설치 경로>
```

#### 4) cmake 실행

```bash
$ cmake ../cmake \
  -DCMAKE_INSTALL_PREFIX=$INSTALL_PATH \
  -DCMAKE_C_COMPILER=cc \
  -DCMAKE_CXX_COMPILER=CC \
  -DCMAKE_Fortran_COMPILER=ftn \
  -DCMAKE_CXX_FLAGS="-O3 -march=native -ffp-contract=fast -flto=auto -funroll-loops" \
  -DFFT=FFTW3 \
  -DFFTW3_INCLUDE_DIR=$FFTW_ROOT/include \
  -DFFTW3_LIBRARY=$FFTW_ROOT/lib/libfftw3.so \
  -DBUILD_MPI=yes \
  -DPKG_OPT=yes \
  -DPKG_OPENMP=yes \
  -DPKG_KSPACE=yes \
  -DPKG_MOLECULE=yes \
  -DPKG_RIGID=yes \
  -DPKG_GRANULAR=yes \
  -DPKG_MANYBODY=yes \
  -DPKG_KOKKOS=yes \
  -DKokkos_ENABLE_OPENMP=yes \
  -DKokkos_ARCH_ZEN5=on
```

#### 5) 빌드 및 설치

```bash
$ make -j 8
$ make install
```

### 나. 실행 방법

#### 입력 파일 준비

예제 입력 파일은 LAMMPS 소스의 bench/에 있습니다. 작업 디렉터리로 복사해 사용합니다.

```bash
$ cp <LAMMPS 소스 경로>/bench/in.rhodo.scaled <LAMMPS 소스 경로>/bench/data.rhodo .
```

#### 배치 스크립트 샘플 (lammps\_cpu.sh)

1노드 × 128 MPI rank(rank당 OpenMP 2 threads)로 실행하는 예제입니다. (1 Node, 128 Procs/N, 2 Threads/P)

{% tabs %}
{% tab title="시스템 설치 모듈 사용" %}
```bash
#!/bin/bash
#SBATCH --time=00:10:00
#SBATCH --partition=normal_cpu
#SBATCH --nodes=1
#SBATCH --ntasks-per-node=128
#SBATCH --cpus-per-task=2
#SBATCH --comment etc

# 1. 환경 설정 (시스템 설치 모듈 사용)
module purge
module load craype-x86-turin
module load xpmem
module load PrgEnv-gnu
module load cray-fftw
module load lammps/30Sep2026

export FI_CXI_RX_MATCH_MODE=hybrid
export FI_MR_CACHE_MONITOR=kdreg2
export OMP_PLACES=threads
export OMP_PROC_BIND=spread
export OMP_NUM_THREADS=$SLURM_CPUS_PER_TASK

# 2. 실행
srun --cpus-per-task=$SLURM_CPUS_PER_TASK --distribution=block:block --cpu-bind=cores --mem-bind=local \
  lmp -sf omp -pk omp 0 -var x 1 -var y 1 -var z 1 -in ./in.rhodo.scaled
```
{% endtab %}

{% tab title="직접 설치한 경우" %}
```bash
#!/bin/bash
#SBATCH --time=00:10:00
#SBATCH --partition=normal_cpu
#SBATCH --nodes=1
#SBATCH --ntasks-per-node=128
#SBATCH --cpus-per-task=2
#SBATCH --comment etc

# 1. 환경 설정 (빌드에 사용한 모듈과 동일하게 로드)
module purge
module load craype-x86-turin
module load xpmem
module load PrgEnv-gnu
module load cray-fftw

LAMMPS_DIR=$INSTALL_PATH
export LD_LIBRARY_PATH=$LAMMPS_DIR/lib:$LD_LIBRARY_PATH

export FI_CXI_RX_MATCH_MODE=hybrid
export FI_MR_CACHE_MONITOR=kdreg2
export OMP_PLACES=threads
export OMP_PROC_BIND=spread
export OMP_NUM_THREADS=$SLURM_CPUS_PER_TASK

# 2. 실행
srun --cpus-per-task=$SLURM_CPUS_PER_TASK --distribution=block:block --cpu-bind=cores --mem-bind=local \
  $LAMMPS_DIR/bin/lmp -sf omp -pk omp 0 -var x 1 -var y 1 -var z 1 -in ./in.rhodo.scaled
```
{% endtab %}
{% endtabs %}

```bash
$ sbatch lammps_cpu.sh
```

## 2. GPU 파티션 (GH200, CUDA 버전)

### 설치 환경

<table data-search="false"><thead><tr><th>항목</th><th>내용</th></tr></thead><tbody><tr><td>시스템</td><td>6호기 한강 GPU 파티션</td></tr><tr><td>OS</td><td>SUSE Linux Enterprise Server 15 SP6</td></tr><tr><td>CPU</td><td>NVIDIA GH200 Grace 72-Core Processor × 4</td></tr><tr><td>메모리</td><td>480 GB (노드당)</td></tr><tr><td>컴파일러</td><td>NVHPC 25.3 + CUDA 12.8</td></tr><tr><td>MPI</td><td>Cray MPICH 9.0.1 (CUDA 12.x와 호환)</td></tr><tr><td>LAMMPS</td><td>stable_30Sep2026</td></tr></tbody></table>

### 가. 설치 방법

#### 1) 소스 다운로드

디버깅 노드(gdebug01 또는 gdebug02)에 접속해서 진행합니다.

```bash
$ ssh gdebug01
$ git clone https://github.com/lammps/lammps.git
$ cd lammps    # 다운 받은 소스 경로로 이동
$ git checkout stable_30Sep2026
```

#### 2) 모듈 설정

NVIDIA 컴파일러와 CUDA 12.8 환경을 로드합니다.

```bash
$ module purge
$ module load PrgEnv-nvidia
$ module load craype-arm-grace
$ module swap nvidia/26.3 nvidia/25.3
$ module swap cray-mpich/9.1.0 cray-mpich/9.0.1    # CUDA 12.x는 cray-mpich/9.0.1과 호환
$ module load cuda/12.8
$ module swap cray-libsci cray-libsci/25.09.0
$ module load cray-pmi/6.1.16
$ module load craype-accel-nvidia90
$ export LD_LIBRARY_PATH=/opt/cray/pe/mpich/9.0.1/gtl/lib/:$LD_LIBRARY_PATH
```

#### 3) build 디렉터리 생성 및 설치 경로 설정

```bash
$ cd <LAMMPS 소스 경로>
$ mkdir build    # 이 경로에서 컴파일 진행됨, 재빌드 시 build 내용 삭제 후 진행해야 함
$ cd build
$ INSTALL_PATH=<설치 경로>
$ NVPL_HOME=/apps/NVIDIA/hpc_sdk/Linux_aarch64/25.3/math_libs/nvpl    # CUDA 12.8
```

#### 4) cmake 실행

nvcc는 CMAKE\_CXX\_FLAGS 없이 호스트 컴파일러를 확인하므로, `--gcc-toolchain` 옵션을 컴파일러 명령 자체에 포함해야 합니다. 이를 위해 CC 래퍼를 먼저 생성합니다.

```bash
GCC_TC=/opt/cray/pe/gcc-native/12
cat > $PWD/CC-gcc <<EOF
#!/bin/bash
exec $(which CC) --gcc-toolchain=${GCC_TC} "\$@"
EOF
chmod +x $PWD/CC-gcc
```

```bash
$ cmake ../cmake \
  -DCMAKE_INSTALL_PREFIX=$INSTALL_PATH \
  -DCMAKE_C_COMPILER=cc \
  -DCMAKE_CXX_COMPILER=$PWD/CC-gcc \
  -DCMAKE_CXX_FLAGS="-O3 -mcpu=neoverse-v2 -Mfprelaxed" \
  -DMPI_CXX_FOUND=TRUE \
  -DMPI_C_FOUND=TRUE \
  -DCMAKE_PREFIX_PATH=$NVPL_HOME \
  -DFFT=NVPL \
  -DBUILD_MPI=yes \
  -DPKG_OPT=yes \
  -DPKG_OPENMP=yes \
  -DPKG_KSPACE=yes \
  -DPKG_MOLECULE=yes \
  -DPKG_RIGID=yes \
  -DPKG_GRANULAR=yes \
  -DPKG_MANYBODY=yes \
  -DPKG_GPU=yes \
  -DGPU_API=cuda \
  -DGPU_ARCH=sm_90 \
  -DGPU_PREC=mixed \
  -DPKG_KOKKOS=yes \
  -DFFT_KOKKOS=CUFFT \
  -DKokkos_ENABLE_CUDA=on \
  -DKokkos_ENABLE_OPENMP=on \
  -DKokkos_ARCH_ARMV9_GRACE=on \
  -DKokkos_ARCH_HOPPER90=on \
  -DKokkos_CUDA_COMPILER=nvcc \
  -DCUDA_HOST_COMPILER=$(which CC)
```

#### 5) 빌드 및 설치

```bash
$ make -j 8
$ make install
```

### 나. 실행 방법

#### 입력 파일 준비

예제 입력 파일은 LAMMPS 소스의 bench/에 있습니다. 작업 디렉터리로 복사해 사용합니다.

```bash
$ cp <LAMMPS 소스 경로>/bench/in.rhodo.scaled <LAMMPS 소스 경로>/bench/data.rhodo .
```

#### 1) GPU 패키지 이용

GPU 패키지는 pair 계산 등 일부만 GPU에서 처리하고 나머지는 CPU에서 처리하므로, GPU 하나에 여러 MPI 프로세스를 배치하면 성능이 향상됩니다. 이때 MPS를 사용하면 여러 프로세스의 작업이 하나의 CUDA context로 합쳐져 GPU에서 동시에 실행되므로 성능을 더 높일 수 있습니다. 아래 래퍼는 노드마다 MPS 데몬을 띄운 뒤 LAMMPS를 실행합니다.

* GPU당 프로세스가 하나인 경우(예: KOKKOS)에는 MPS가 필요 없습니다.

**MPS 래퍼 스크립트 (wrap\_mps.sh)**

```bash
#!/bin/bash
# Start one MPS daemon per node (local rank 0), then run the app
export CUDA_MPS_PIPE_DIRECTORY=/tmp/nvidia-mps-$SLURM_JOB_ID
export CUDA_MPS_LOG_DIRECTORY=/tmp/nvidia-log-$SLURM_JOB_ID
if [ "$SLURM_LOCALID" = "0" ]; then
  mkdir -p "$CUDA_MPS_PIPE_DIRECTORY" "$CUDA_MPS_LOG_DIRECTORY"
  echo quit | nvidia-cuda-mps-control 2>/dev/null   # stop leftover daemon if any
  nvidia-cuda-mps-control -d
fi
sleep 5                                             # give the daemon time to come up
exec "$@"
```

```bash
$ chmod +x wrap_mps.sh
```

* 확인: nvidia-smi에 nvidia-cuda-mps-server가 보이고, lmp 프로세스가 type M+C로 표시되면 MPS가 동작 중입니다.
* (선택) 실행 후 MPS 종료:

```bash
srun -N $SLURM_NNODES --ntasks-per-node=1 bash -c \
  'CUDA_MPS_PIPE_DIRECTORY=/tmp/nvidia-mps-$SLURM_JOB_ID; echo quit | nvidia-cuda-mps-control'
```

**배치 스크립트 샘플 (lammps\_gpu.sh)**

4노드 × 노드당 GPU 4개, GPU당 12 MPI rank, rank당 6 threads로 실행하는 예제입니다. (4 Nodes, 4 GPUs/N, 12 Procs/G, 6 Thrds/P)

{% tabs %}
{% tab title="시스템 설치 모듈 사용" %}
```bash
#!/bin/bash
#SBATCH --time=00:10:00
#SBATCH --partition=normal
#SBATCH --nodes=4
#SBATCH --ntasks-per-node=48
#SBATCH --gres=gpu:4
#SBATCH --comment="field=misc;appl=misc"
#SBATCH --exclusive

# 1. 환경 설정 (시스템 설치 모듈 사용)
module purge
module load PrgEnv-nvidia
module load craype-arm-grace
module swap nvidia/26.3 nvidia/25.3
module swap cray-mpich/9.1.0 cray-mpich/9.0.1    # CUDA 12.x는 cray-mpich/9.0.1과 호환
module load cuda/12.8
module swap cray-libsci cray-libsci/25.09.0
module load cray-pmi/6.1.16
module load craype-accel-nvidia90
module load lammps/30Sep2026

NTHREADS=6
NGPUS_NODE=4
NPROCS=$((SLURM_NNODES*SLURM_NTASKS_PER_NODE))
OPTS="--mpi=cray_shasta -N $SLURM_NNODES -n $NPROCS -c $NTHREADS --distribution=block:block --cpu-bind=cores "

set -x
export MPICH_GPU_SUPPORT_ENABLED=1
export FI_CXI_DISABLE_HOST_REGISTER=1
export FI_MR_CACHE_MONITOR=kdreg2
export FI_CXI_RX_MATCH_MODE=hybrid
export OMP_NUM_THREADS=$NTHREADS
export OMP_PROC_BIND=spread
export OMP_PLACES=threads

# 2. 실행 (MPS 래퍼 사용)
srun $OPTS ./wrap_mps.sh lmp -sf gpu -pk gpu $NGPUS_NODE omp $NTHREADS \
  -var x 4 -var y 4 -var z 4 -in ./in.rhodo.scaled
```
{% endtab %}

{% tab title="직접 설치한 경우" %}
```bash
#!/bin/bash
#SBATCH --time=00:10:00
#SBATCH --partition=normal
#SBATCH --nodes=4
#SBATCH --ntasks-per-node=48
#SBATCH --gres=gpu:4
#SBATCH --comment="field=misc;appl=misc"
#SBATCH --exclusive

# 1. 환경 설정 (빌드에 사용한 모듈과 동일하게 로드)
module purge
module load PrgEnv-nvidia
module load craype-arm-grace
module swap nvidia/26.3 nvidia/25.3
module swap cray-mpich/9.1.0 cray-mpich/9.0.1    # CUDA 12.x는 cray-mpich/9.0.1과 호환
module load cuda/12.8
module swap cray-libsci cray-libsci/25.09.0
module load cray-pmi/6.1.16
module load craype-accel-nvidia90
export LD_LIBRARY_PATH=/opt/cray/pe/mpich/9.0.1/gtl/lib/:$LD_LIBRARY_PATH

LAMMPS_DIR=<설치 경로>
export LD_LIBRARY_PATH=$LAMMPS_DIR/lib:$LD_LIBRARY_PATH

NTHREADS=6
NGPUS_NODE=4
NPROCS=$((SLURM_NNODES*SLURM_NTASKS_PER_NODE))
OPTS="--mpi=cray_shasta -N $SLURM_NNODES -n $NPROCS -c $NTHREADS --distribution=block:block --cpu-bind=cores "

set -x
export MPICH_GPU_SUPPORT_ENABLED=1
export FI_CXI_DISABLE_HOST_REGISTER=1
export FI_MR_CACHE_MONITOR=kdreg2
export FI_CXI_RX_MATCH_MODE=hybrid
export OMP_NUM_THREADS=$NTHREADS
export OMP_PROC_BIND=spread
export OMP_PLACES=threads

# 2. 실행 (MPS 래퍼 사용)
srun $OPTS ./wrap_mps.sh $LAMMPS_DIR/bin/lmp -sf gpu -pk gpu $NGPUS_NODE omp $NTHREADS \
  -var x 4 -var y 4 -var z 4 -in ./in.rhodo.scaled
```
{% endtab %}
{% endtabs %}

```bash
$ sbatch lammps_gpu.sh
```

#### 2) KOKKOS 이용

KOKKOS는 GPU당 MPI rank를 1개 배치하므로 MPS가 필요 없습니다.

**배치 스크립트 샘플 (lammps\_kokkos.sh)**

4노드 × 노드당 GPU 4개, GPU당 1 MPI rank, rank당 1 thread로 실행하는 예제입니다. (4 Nodes, 4 GPUs/N, 1 Procs/G, 1 Thrds/P)

{% tabs %}
{% tab title="시스템 설치 모듈 사용" %}
```bash
#!/bin/bash
#SBATCH --time=00:10:00
#SBATCH --partition=normal
#SBATCH --nodes=4
#SBATCH --ntasks-per-node=4
#SBATCH --gres=gpu:4
#SBATCH --comment="field=misc;appl=misc"
#SBATCH --exclusive

# 1. 환경 설정 (시스템 설치 모듈 사용)
module purge
module load PrgEnv-nvidia
module load craype-arm-grace
module swap nvidia/26.3 nvidia/25.3
module swap cray-mpich/9.1.0 cray-mpich/9.0.1
module load cuda/12.8
module swap cray-libsci cray-libsci/25.09.0
module load cray-pmi/6.1.16
module load craype-accel-nvidia90
module load lammps/30Sep2026

NGPUS_NODE=4
NPROCS=$((SLURM_NNODES*SLURM_NTASKS_PER_NODE))
OPTS="--mpi=cray_shasta -n $NPROCS --cpu-bind=cores "

export MPICH_GPU_SUPPORT_ENABLED=1
export FI_CXI_DISABLE_HOST_REGISTER=1
export FI_MR_CACHE_MONITOR=kdreg2
export FI_CXI_RX_MATCH_MODE=hybrid
export OMP_NUM_THREADS=1

# 2. 실행
srun $OPTS lmp -k on g $NGPUS_NODE t $OMP_NUM_THREADS -sf kk \
  -pk kokkos newton on neigh half comm device \
  -var x 4 -var y 4 -var z 4 -in ./in.rhodo.scaled
```
{% endtab %}

{% tab title="직접 설치한 경우" %}
```bash
#!/bin/bash
#SBATCH --time=00:10:00
#SBATCH --partition=normal
#SBATCH --nodes=4
#SBATCH --ntasks-per-node=4
#SBATCH --gres=gpu:4
#SBATCH --comment="field=misc;appl=misc"
#SBATCH --exclusive

# 1. 환경 설정 (빌드에 사용한 모듈과 동일하게 로드)
module purge
module load PrgEnv-nvidia
module load craype-arm-grace
module swap nvidia/26.3 nvidia/25.3
module swap cray-mpich/9.1.0 cray-mpich/9.0.1
module load cuda/12.8
module swap cray-libsci cray-libsci/25.09.0
module load cray-pmi/6.1.16
module load craype-accel-nvidia90
export LD_LIBRARY_PATH=/opt/cray/pe/mpich/9.0.1/gtl/lib/:$LD_LIBRARY_PATH

LAMMPS_DIR=<설치 경로>
export LD_LIBRARY_PATH=$LAMMPS_DIR/lib:$LD_LIBRARY_PATH

NGPUS_NODE=4
NPROCS=$((SLURM_NNODES*SLURM_NTASKS_PER_NODE))
OPTS="--mpi=cray_shasta -n $NPROCS --cpu-bind=cores "

export MPICH_GPU_SUPPORT_ENABLED=1
export FI_CXI_DISABLE_HOST_REGISTER=1
export FI_MR_CACHE_MONITOR=kdreg2
export FI_CXI_RX_MATCH_MODE=hybrid
export OMP_NUM_THREADS=1

# 2. 실행
srun $OPTS $LAMMPS_DIR/bin/lmp -k on g $NGPUS_NODE t $OMP_NUM_THREADS -sf kk \
  -pk kokkos newton on neigh half comm device \
  -var x 4 -var y 4 -var z 4 -in ./in.rhodo.scaled
```
{% endtab %}
{% endtabs %}

```bash
$ sbatch lammps_kokkos.sh
```
