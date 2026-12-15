.. meta::
  :description: installing Ray for ROCm
  :keywords: installation instructions, Docker, AMD, ROCm, Ray

.. _ray-on-rocm-installation:

********************************************************************
Ray on ROCm installation
********************************************************************

System requirements
====================================================================

To use Ray `2.59.0 <https://github.com/AMD-Ecosystem/ray/tree/release/2.59.0.amd0>`__, you need the following prerequisites:

- **ROCm version:** `10.2.0 <https://rocm.docs.amd.com/en/docs-10.2.0/>`__
- **Operating system:** Ubuntu 24.04
- **GPU platform:** AMD Instinct™ MI300X, MI325X, MI350X and MI355X
- **PyTorch:** `2.14.0 <https://github.com/ROCm/pytorch/tree/release/2.14>`__
- **Python:** `3.14 <https://www.python.org/downloads/release/python-31410/>`__
- **vLLM:** `0.32.1 <https://github.com/vllm-project/vllm/releases/tag/v0.32.1rc0>`__

.. note::

   ``docker/Dockerfile.rocm10.2`` uses
   ``rocm/vllm:rocm10.2.0_ubuntu24.04_py3.14-pytorch_2.14.0_vllm-0.32.0``
   as its base image. vLLM publishes the 0.32.1 version listed above under that tag name.

Install Ray
================================================================================

To install Ray on ROCm, you have the following options:

* :ref:`build-ray-rocm-docker-image`
* :ref:`install-rocm-ray-bare-metal`
* :ref:`build-rocm-ray-from-source`

.. note::

   This release uses a pinned Ray master build, so ``pip`` reports version ``3.0.0.dev0`` instead of 2.59.0.

.. _build-ray-rocm-docker-image:

Build your own Docker image
--------------------------------------------------------------------------------------

1. Clone the `https://github.com/AMD-Ecosystem/ray/tree/release/2.59.0.amd0 <https://github.com/AMD-Ecosystem/ray/tree/release/2.59.0.amd0>`__ repository:

   .. code-block:: bash

      git clone https://github.com/AMD-Ecosystem/ray.git -b release/2.59.0.amd0

2. Build the Docker container using the Dockerfile in the ``ray/docker`` directory:

   .. code-block:: bash

      cd ray
      docker build -f docker/Dockerfile.rocm10.2 -t my-rocm-ray .

   .. note::

      The Dockerfile supports the following optional build arguments. Set them with
      ``--build-arg <name>=<value>``. If you don't set them, the build uses the
      default base image and the pinned Ray wheel that this release was validated with.

      - ``BASE_IMAGE``: the base image that provides ROCm, PyTorch, and vLLM.

      - ``RAY_VERSION``: the Ray build to install. Valid values are ``stable``
        (the latest Ray release), ``nightly`` (the latest nightly wheel), a version
        number such as ``2.59.0``, or the URL of a Ray wheel.

3. Launch and connect to the container:

   .. code-block:: bash

      docker run --rm -it \
         --device=/dev/dri \
         --device=/dev/kfd \
         -p 8265:8265 \
         --group-add video \
         --cap-add=SYS_PTRACE \
         --security-opt seccomp=unconfined \
         --privileged \
         -v $HOME/.ssh:/root/.ssh \
         -v $HOME:$HOME \
         --shm-size 128G \
         -w $PWD \
         --name rocm_ray \
         my-rocm-ray \
         /bin/bash

   .. note::

      The ``--shm-size`` parameter allocates shared memory for the container. It can be adjusted based on your system's resources.

   .. warning::

      ``--privileged``, ``--cap-add=SYS_PTRACE``, and ``--security-opt seccomp=unconfined`` reduce container isolation.
      The command also mounts ``$HOME`` and ``$HOME/.ssh`` into the container.
      Use this configuration on a trusted development host.
      On a shared or production host, drop the flags that your workload does not require.

4. Verify the installed Ray version:

   .. code-block:: bash

      pip3 freeze | grep ray

   Expected output:

   .. code-block::

      ray @ https://s3-us-west-2.amazonaws.com/ray-wheels/master/c50286910448ba6005a85da1e22eca94bba38428/ray-3.0.0.dev0-cp314-cp314-manylinux2014_x86_64.whl#sha256=d6ae2b51cb649f0c4869cbd7d8688380fb26c61158d9b997e5657dfe97ae7b48

.. _install-rocm-ray-bare-metal:

Install Ray on bare metal or a custom container
--------------------------------------------------------------------------------------

Follow these steps if you prefer to install ROCm manually on your host system or in a custom container.

1. Install ROCm. Follow the `ROCm installation guide <https://rocm.docs.amd.com/en/docs-10.2.0/install/rocm.html>`_ to install ROCm on your system.

   Once installed, verify your ROCm installation using:

   .. code-block:: bash

      amd-smi

   Expected output:

   .. code-block:: bash

      +------------------------------------------------------------------------------+
      | AMD-SMI            27.2.0+2a0e6e67                                           |
      | amdgpu Version:    6.16.13                                                   |
      | ROCm Version:      10.2.0                                                    |
      | VBIOS Version:     00182096                                                  |
      | FW PLDM:           00.25.06.00                                               |
      | Platform:          Linux Baremetal                                           |
      |-------------------------------------+----------------------------------------|
      | BDF                        GPU-Name | Mem-Uti   Temp   UEC       Power-Usage |
      | GPU  HIP-ID  OAM-ID  Partition-Mode | GFX-Uti    Fan               Mem-Usage |
      |=====================================+========================================|
      | 0000:0c:00.0    AMD Instinct MI300X | 0 %      37 °C   0           149/750 W |
      |   0       0       2        SPX/NPS1 | 0 %        N/A           284/196592 MB |
      |-------------------------------------+----------------------------------------|
      | 0000:22:00.0    AMD Instinct MI300X | 0 %      39 °C   0           153/750 W |
      |   1       1       1        SPX/NPS1 | 0 %        N/A           283/196592 MB |
      |-------------------------------------+----------------------------------------|
      | 0000:38:00.0    AMD Instinct MI300X | 0 %      37 °C   0           155/750 W |
      |   2       2       0        SPX/NPS1 | 0 %        N/A           283/196592 MB |
      |-------------------------------------+----------------------------------------|
      | 0000:5c:00.0    AMD Instinct MI300X | 0 %      36 °C   0           149/750 W |
      |   3       3       3        SPX/NPS1 | 0 %        N/A           283/196592 MB |
      |-------------------------------------+----------------------------------------|
      | 0000:9f:00.0    AMD Instinct MI300X | 0 %      36 °C   0           150/750 W |
      |   4       4       7        SPX/NPS1 | 0 %        N/A           283/196592 MB |
      |-------------------------------------+----------------------------------------|
      | 0000:af:00.0    AMD Instinct MI300X | 0 %      36 °C   0           148/750 W |
      |   5       5       5        SPX/NPS1 | 0 %        N/A           283/196592 MB |
      |-------------------------------------+----------------------------------------|
      | 0000:bf:00.0    AMD Instinct MI300X | 0 %      37 °C   0           154/750 W |
      |   6       6       4        SPX/NPS1 | 0 %        N/A           283/196592 MB |
      |-------------------------------------+----------------------------------------|
      | 0000:df:00.0    AMD Instinct MI300X | 0 %      39 °C   0           149/750 W |
      |   7       7       6        SPX/NPS1 | 0 %        N/A           283/196592 MB |
      +-------------------------------------+----------------------------------------+
      +------------------------------------------------------------------------------+
      | Processes:                                                                   |
      |  GPU      PID  Process Name     GTT_MEM  VRAM_MEM  MEM_USAGE   CU %     SDMA |
      |==============================================================================|
      |  No running processes found                                                  |
      +------------------------------------------------------------------------------+

2. Install the required version of Ray with ROCm support using pip:

   .. code-block:: bash

      pip install -U \
         "ray[default,serve] @ https://s3-us-west-2.amazonaws.com/ray-wheels/master/c50286910448ba6005a85da1e22eca94bba38428/ray-3.0.0.dev0-cp314-cp314-manylinux2014_x86_64.whl"

3. Verify the installed Ray version:

   .. code-block:: bash

      pip3 freeze | grep ray

   Expected output:

   .. code-block::

      ray @ https://s3-us-west-2.amazonaws.com/ray-wheels/master/c50286910448ba6005a85da1e22eca94bba38428/ray-3.0.0.dev0-cp314-cp314-manylinux2014_x86_64.whl#sha256=d6ae2b51cb649f0c4869cbd7d8688380fb26c61158d9b997e5657dfe97ae7b48

.. _build-rocm-ray-from-source:

Build Ray from source
--------------------------------------------------------------------------------------

Follow the `Building Ray from source guide <https://docs.ray.io/en/latest/ray-contribute/development.html>`__
to build Ray with ROCm support from source.

.. _ray-verify-installation:

Test the Ray installation
======================================================================================

Ray unit tests are optional for validating your installation if you used a
prebuilt Docker image from AMD ROCm Docker Hub. To run unit tests manually and
validate your installation fully, follow these steps:

1. After launching the container, test whether Ray detects ROCm devices as expected.

   .. code-block:: bash

      python3 -c "import ray; ray.init(); print(ray.cluster_resources())"

2. If the setup is successful, the output should list all available ROCm devices.

   Expected output (for example, on the MI325X node):

   .. code-block:: shell-session

      {'object_store_memory': 20401094656.0, 'memory': 2411852390400.0, 'CPU': 384.0, 'node:10.194.129.123': 1.0, 'GPU': 8.0, 'accelerator_type:AMD-Instinct-MI325X-OAM': 1.0, 'node:__internal_head__': 1.0}
