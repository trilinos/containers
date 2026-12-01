# Pinned to amd64 ubi8.10-1794418922
ARG base_image=registry.access.redhat.com/ubi8/ubi@sha256:a39932231867d5289996e8deec63e2290092ed0bdf322b1863141bb0f880ac0c
FROM ${base_image}

# Disable all host repositories so that we're only using things from UBI
# (in the event that you're building a UBI container on a RHEL host, RedHat
# tries to 'help' and let you use your subscription inside the container)
RUN rm -rf /etc/rhsm-host
RUN yum -y --setopt=tsflags=nodocs update && yum clean all

RUN yum -y install gcc gcc-c++ xz bzip2 patch diffutils file make git python38 procps environment-modules gettext unzip libX11-devel

# FIXME: Remove this someday
RUN ln -s /usr/bin/python3 /usr/bin/python

RUN useradd runner
USER runner

# Pinned spack to v1.2.2
RUN bash -l -c "\
    mkdir -p /home/runner/spack && \
    cd /home/runner/spack && \
    git init && \
    git remote add origin https://github.com/spack/spack.git && \
    git fetch --depth=1 --no-tags origin 3e19345b6e12f5ff1b874f4059622fc6a1fd804a && \
    git switch --detach FETCH_HEAD"
RUN echo -e "export SPACK_ROOT=/home/runner/spack\nsource /home/runner/spack/share/spack/setup-env.sh\n" >> /home/runner/.bashrc
RUN bash -l -c "spack config add config:build_jobs:64"
# Pinned spack-packages to v2026.10.1
RUN bash -l -c "spack repo update builtin --scope defaults --commit 3ebd010da9b44edbfd14adc1f08d2c1a129e3f6a"
RUN bash -l -c "spack bootstrap now"

ARG compiler_version=

RUN bash -l -c "spack compiler find"
RUN bash -l -c " \
    (spack -C /home/runner install --deprecated gcc${compiler_version} target=x86_64 || true) && \
    spack -C /home/runner install --deprecated gcc${compiler_version} target=x86_64 && \
    spack clean --downloads"

RUN bash -l -c "spack module tcl refresh -y"
RUN rm -rf /home/runner/.spack
RUN bash -l -c "spack bootstrap now"
RUN bash -l -c "echo \"export MODULEPATH=/home/runner/spack/share/spack/modules/linux-\\\$(spack arch --operating-system)-x86_64\" >> /home/runner/.bashrc"
RUN bash -l -c "module load gcc && spack compiler find"

ARG mpi_version=
ARG cuda_version=

RUN mkdir /home/runner/environment
# Consider using here-documents once we get to Buildah 1.33.0+
# https://github.com/containers/buildah/issues/3474#issuecomment-1821752538
RUN echo -e "\
spack:\n\
  include:\n\
  - modules.yaml\n\
  definitions:\n\
  - compiler:\n\
    - gcc${compiler_version}\n\
  - packages:\n\
    - boost +program_options+system\n\
    - cgns\n\
    - hdf5 +hl\n\
    - metis\n\
    - netcdf-c +parallel-netcdf\n\
    - parallel-netcdf\n\
    - parmetis\n\
    - superlu-dist\n\
    - superlu@5\n\
    - zlib\n\
    - openmpi${mpi_version}+cuda\n\
    - matio\n\
    - python\n\
    - netlib-lapack\n\
    - googletest\n\
  concretizer:\n\
    unify: when_possible\n\
  specs:\n\
  - matrix:\n\
    - [\$packages]\n\
    - [\$%compiler]\n\
  - cuda${cuda_version}\n\
  - ccache\n\
  - gdb\n\
  - valgrind\n\
  - cmake\n\
  - ninja\n\
  - emacs\n\
  - gh\n\
  view: false\n\
  packages:\n\
    all:\n\
      target: [x86_64]\n" > /home/runner/environment/spack.yaml

RUN echo -e "\
modules:\n\
  prefix_inspections:\n\
    ./bin:\n\
      - PATH\n\
    ./lib:\n\
    - LIBRARY_PATH\n\
    - LD_LIBRARY_PATH\n\
    ./lib64:\n\
    - LIBRARY_PATH\n\
    - LD_LIBRARY_PATH\n\
    ./include:\n\
    - INCLUDE\n\
    ./man:\n\
      - MANPATH\n\
    ./share/man:\n\
      - MANPATH\n\
    ./share/aclocal:\n\
      - ACLOCAL_PATH\n\
    ./lib/pkgconfig:\n\
      - PKG_CONFIG_PATH\n\
    ./lib64/pkgconfig:\n\
      - PKG_CONFIG_PATH\n\
    ./share/pkgconfig:\n\
      - PKG_CONFIG_PATH\n\
    ./:\n\
      - CMAKE_PREFIX_PATH\n\
  default:\n\
    enable:\n\
      - tcl\n\
    tcl:\n\
      hash_length: 0\n\
      projections:\n\
        all: '{name}/{version}'\n\
      all:\n\
        conflict:\n\
        - '{name}'\n\
        environment:\n\
          set:\n\
            '{name}_ROOT': '{prefix}'\n\
            '{name}_VERSION': '{version}'\n\
            '{name}_BIN': '{prefix.bin}'\n\
            '{name}_INC': '{prefix.include}'\n\
            '{name}_LIB': '{prefix.lib}'\n\
        autoload: none\n\
      blas:\n\
        environment:\n\
          set:\n\
            'BLAS_ROOT': '{prefix}'\n\
            'LAPACK_ROOT': '{prefix}'\n\
      gcc:\n\
        environment:\n\
          set:\n\
            'COMPILER_ROOT': '{prefix}'\n\
      llvm:\n\
        environment:\n\
          set:\n\
            'COMPILER_ROOT': '{prefix}'" >> /home/runner/environment/modules.yaml

RUN echo -e "spack env activate /home/runner/environment\n" >> /home/runner/.bashrc

RUN bash -l -c "spack concretize --force --fresh"
# Export spack environment into a Makefile and run
# `make` twice to mimic a retry if a pull from spack mirror fails.
# Perform all the related cleanup under a single RUN to avoid
# including ghost files in the final image layer.
RUN bash -l -c " \
    cd /home/runner && \
    spack env depfile -o Makefile && \
    (make -j24 || true) && \
    make -j24 && \
    spack clean --downloads && \
    rm Makefile && \
    rm -rf .cache"

ENV OMPI_ALLOW_RUN_AS_ROOT=1
ENV OMPI_ALLOW_RUN_AS_ROOT_CONFIRM=1

CMD [ "/bin/bash" ]

# Image basename (useful for describing image characteristics, e.g. toolchain)
ARG AT2_image=
ENV AT2_IMAGE=${AT2_image}
# Image path as pushed (useful for referencing where to pull the image)
ARG AT2_image_fullpath=
ENV AT2_IMAGE_FULLPATH=${AT2_image_fullpath}

RUN bash -l -c "spack module tcl refresh -y %gcc${compiler_version}"
RUN echo -e "\
module load gcc\n\
module load openmpi\n\
module load cuda\n\
module load ccache\n\
module load valgrind\n\
module load gdb\n\
module load cmake\n\
module load ninja\n\
module load boost\n\
module load cgns\n\
module load hdf5\n\
module load metis\n\
module load netcdf-c\n\
module load parallel-netcdf\n\
module load parmetis\n\
module load superlu\n\
module load superlu-dist\n\
module load zlib\n\
module load matio\n\
module load python\n\
module load netlib-lapack\n\
module load emacs\n\
module load gh\n\
module load googletest\n\
\n\
export CCACHE_NODISABLE=true\n\
export CCACHE_BASEDIR=$HOME\n\
export CCACHE_NOHARDLINK=true\n\
export CCACHE_UMASK=077\n\
export CCACHE_MAXSIZE=100G\n\
\n\
if [ -d /ccache-dir ]; then\n\
  export CCACHE_DIR=/ccache-dir\n\
else\n\
  export CCACHE_DIR=$HOME/ccache-dir\n\
  mkdir -p \$CCACHE_DIR\n\
fi" >> /home/runner/.bashrc

# Setup artifact Dockerfile in image
ENV AT2_ARTIFACTS_DIR=/home/runner/artifacts
RUN mkdir $AT2_ARTIFACTS_DIR
COPY Dockerfile ${AT2_ARTIFACTS_DIR}/Dockerfile
# Set artifact Dockerfile default arguments as the used build-arguments
RUN sed -i "s/^\(ARG AT2_image=\).*/\1${AT2_image}/" ${AT2_ARTIFACTS_DIR}/Dockerfile
RUN sed -i "s|^\(ARG AT2_image_fullpath=\).*|\1${AT2_image_fullpath}|" ${AT2_ARTIFACTS_DIR}/Dockerfile
RUN sed -i "s/^\(ARG compiler_version=\).*/\1${compiler_version}/" ${AT2_ARTIFACTS_DIR}/Dockerfile
RUN sed -i "s/^\(ARG mpi_version=\).*/\1${mpi_version}/" ${AT2_ARTIFACTS_DIR}/Dockerfile
RUN sed -i "s/^\(ARG cuda_version=\).*/\1${cuda_version}/" ${AT2_ARTIFACTS_DIR}/Dockerfile

USER root
RUN echo -e "source /home/runner/.bashrc" >> /root/.bashrc
