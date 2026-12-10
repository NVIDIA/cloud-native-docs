.. headings # #, * *, =, -, ^, "

#####################################
vCluster with the NVIDIA GPU Operator
#####################################


************************************
About vCluster with the GPU Operator
************************************

vCluster, from vCluster Labs, provisions isolated clusters for tenants on infrastructure that you already operate.
Cluster types include managed Kubernetes, Slurm, and Ray.
This page covers the Kubernetes clusters that vCluster provisions.

Each cluster has its own Kubernetes control plane.
In production, vCluster runs the control plane in one of the following ways:

* As pods on an existing Kubernetes cluster, which is called the control plane cluster.
* Directly on bare metal servers or virtual machines with vCluster Standalone, without another Kubernetes cluster.

With private nodes, the worker nodes that join a cluster are dedicated to that cluster.
With vCluster Standalone, worker nodes are always private nodes.
The cluster owns the GPU software stack on its nodes.
You install the NVIDIA GPU Operator in the cluster with Helm, the same way that you install it on upstream Kubernetes.
Each tenant can run its own version of the GPU Operator and its operands without affecting other tenants.

AI Cloud providers and platform teams use this model to give each tenant a managed Kubernetes cluster with dedicated GPU nodes.

vCluster is listed as a distribution in the CNCF Certified Kubernetes software conformance program.

For more information, refer to the `vCluster documentation <https://www.vcluster.com/docs>`__.


******************************
Validated Configuration Matrix
******************************

vCluster Labs self-validated vCluster with the NVIDIA GPU Operator using the following components and versions:

.. list-table::
   :header-rows: 1

   * - Version
     - | NVIDIA
       | GPU Operator
     - | NVIDIA
       | GPU Driver
     - | Operating
       | System
     - | Container
       | Runtime
     - Kubernetes
     - Helm
     - NVIDIA GPU
     - Hardware Model
     - Date Validated

   * - | vCluster v0.38.0
       | Standalone
     - v26.7.3
     - | 615.71.09
       | pre-installed
     - Ubuntu 24.04.5 LTS
     - containerd 2.2.3
     - 1.36.6
     - v3.22.2
     - 2x NVIDIA L4
     - | Supermicro AS -2124BT-GAME-FS011
       | 2x AMD EPYC 7452
       | 256 GB RAM
     - December 2026

The validation used vCluster Standalone on a single bare metal server.
The server ran the control plane and joined the cluster as a private node.
The NVIDIA GPU driver and the NVIDIA Container Toolkit 1.20.1 were installed on the host before the GPU Operator.

For production, vCluster Labs recommends dedicated worker nodes instead of running workloads on the control plane node.
Refer to `Private nodes <https://www.vcluster.com/docs/vcluster/deploy/worker-nodes/private-nodes>`__ in the vCluster documentation.


*************
Prerequisites
*************

* You have a bare metal server or virtual machine with at least one NVIDIA GPU.
  The machine must run an operating system that vCluster and the GPU Operator both support.
  Refer to the `vCluster Standalone node requirements <https://www.vcluster.com/docs/vcluster/deploy/control-plane/binary/node-requirements>`__
  and to :external+gpuop:ref:`operator-platform-support` in the NVIDIA GPU Operator documentation.

* You have root access to the machine.

* The machine has outbound internet access.
  vCluster downloads from ``github.com`` and public container registries.
  The GPU Operator chart and images download from ``nvcr.io`` and ``registry.k8s.io``.

* You installed Helm v3 on the machine.

* You installed the NVIDIA GPU driver and the NVIDIA Container Toolkit on the host.
  Refer to :external+ctk:ref:`Installing the NVIDIA Container Toolkit <toolkit-install>`.

Confirm that the driver detects the GPUs:

.. code-block:: console

   $ nvidia-smi --query-gpu=name,driver_version --format=csv

*Example Output*

.. code-block:: output

   name, driver_version
   NVIDIA L4, 615.71.09
   NVIDIA L4, 615.71.09


******************************************
Configuring vCluster with the GPU Operator
******************************************

Perform the following steps as the root user on the machine.

Installing vCluster Standalone
==============================

#. Install vCluster Standalone:

   .. code-block:: console

      $ curl -sfL https://github.com/loft-sh/vcluster/releases/download/v0.38.0/install-standalone.sh \
          | sh -s -- --vcluster-name standalone

   The installer starts the control plane, installs containerd and the kubelet, and joins the machine to the cluster as a node.
   The installer also configures ``kubectl`` for the root user.

#. Confirm that the node is ready:

   .. code-block:: console

      $ kubectl get nodes

   *Example Output*

   .. code-block:: output

      NAME            STATUS   ROLES                  AGE   VERSION
      gpu-server-01   Ready    control-plane,master   20m   v1.36.6

Configuring the Container Runtime
=================================

vCluster installs containerd on the node and writes the containerd configuration file.
After you install vCluster, you must set the NVIDIA runtime as the default runtime.

#. Configure containerd with the ``nvidia-ctk`` command:

   .. code-block:: console

      $ nvidia-ctk runtime configure --runtime=containerd --set-as-default

#. Restart containerd:

   .. code-block:: console

      $ systemctl restart containerd

Installing the GPU Operator
===========================

vCluster does not require changes to the GPU Operator Helm chart values.
The following steps use the chart options for hosts with a pre-installed driver and toolkit.
Refer to :external+gpuop:ref:`preinstalled-drivers-and-toolkit` in the NVIDIA GPU Operator documentation.

#. Create the namespace for the GPU Operator:

   .. code-block:: console

      $ kubectl create namespace gpu-operator

#. Set the pod security enforcement policy for the namespace to privileged:

   .. code-block:: console

      $ kubectl label --overwrite namespace gpu-operator \
          pod-security.kubernetes.io/enforce=privileged

#. Install the GPU Operator:

   .. code-block:: console

      $ helm install --wait gpu-operator \
          -n gpu-operator \
          oci://nvcr.io/nvidia/cloud-native-charts/gpu-operator \
          --version=v26.7.3 \
          --set driver.enabled=false \
          --set toolkit.enabled=false


****************************************
Verifying vCluster with the GPU Operator
****************************************

#. Confirm that the GPU Operator pods are running or completed:

   .. code-block:: console

      $ kubectl get pods -n gpu-operator

   *Example Output*

   .. code-block:: output

      NAME                                                         READY   STATUS      RESTARTS   AGE
      gpu-feature-discovery-6zglv                                  1/1     Running     0          23s
      gpu-operator-5fb46cd57d-r4d56                                1/1     Running     0          50s
      gpu-operator-node-feature-discovery-gc-76b6659c8d-4c2sj      1/1     Running     0          50s
      gpu-operator-node-feature-discovery-master-ffd8c69c6-5hnsr   1/1     Running     0          50s
      gpu-operator-node-feature-discovery-worker-wwdvc             1/1     Running     0          50s
      nvidia-cuda-validator-d82qt                                  0/1     Completed   0          29s
      nvidia-dcgm-exporter-llmxt                                   1/1     Running     0          26s
      nvidia-device-plugin-daemonset-s5sqc                         1/1     Running     0          30s
      nvidia-operator-validator-c9q9d                              1/1     Running     0          34s

   The output does not include driver or container toolkit pods because the driver and toolkit are pre-installed on the host.

#. Confirm that the cluster policy is in the ``ready`` state:

   .. code-block:: console

      $ kubectl get clusterpolicy

   *Example Output*

   .. code-block:: output

      NAME             STATUS   AGE
      cluster-policy   ready    2026-12-09T12:38:09Z

#. View the nodes and the number of NVIDIA GPUs on each node:

   .. code-block:: console

      $ kubectl get nodes "-o=custom-columns=NAME:.metadata.name,GPUs:.metadata.labels.nvidia\.com/gpu\.count"

   *Example Output*

   .. code-block:: output

      NAME            GPUs
      gpu-server-01   2

#. Create a file, such as ``nvidia-smi.yaml``, with contents like the following:

   .. code-block:: yaml

      apiVersion: v1
      kind: Pod
      metadata:
        name: nvidia-smi
      spec:
        restartPolicy: Never
        containers:
        - name: nvidia-smi
          image: "nvcr.io/nvidia/k8s/cuda-sample:vectoradd-cuda12.5.0-ubuntu22.04"
          command: ["nvidia-smi"]
          resources:
            limits:
              nvidia.com/gpu: 1

#. Run the pod:

   .. code-block:: console

      $ kubectl apply -f nvidia-smi.yaml

#. View the logs from the container:

   .. code-block:: console

      $ kubectl logs pod/nvidia-smi

   *Example Output*

   .. code-block:: output

      Wed Dec  9 12:41:17 2026
      +-----------------------------------------------------------------------------------------+
      | NVIDIA-SMI 615.71.09              KMD Version: 615.71.09     CUDA UMD Version: 13.4     |
      +-----------------------------------------+------------------------+----------------------+
      | GPU  Name                 Persistence-M | Bus-Id          Disp.A | Volatile Uncorr. ECC |
      | Fan  Temp   Perf          Pwr:Usage/Cap |           Memory-Usage | GPU-Util  Compute M. |
      |                                         |                        |               MIG M. |
      |=========================================+========================+======================|
      |   0  NVIDIA L4                      Off |   00000000:01:00.0 Off |                    0 |
      | N/A   54C    P8             17W /   72W |       0MiB /  23034MiB |      0%      Default |
      |                                         |                        |                  N/A |
      +-----------------------------------------+------------------------+----------------------+

      +-----------------------------------------------------------------------------------------+
      | Processes:                                                                              |
      |  GPU   GI   CI              PID   Type   Process name                        GPU Memory |
      |        ID   ID                                                               Usage      |
      |=========================================================================================|
      |  No running processes found                                                             |
      +-----------------------------------------------------------------------------------------+

#. Remove the stopped pod:

   .. code-block:: console

      $ kubectl delete -f nvidia-smi.yaml

Refer to :external+gpuop:ref:`running sample gpu applications` for more workloads that verify the installation.


***************
Getting Support
***************

* vCluster product documentation: https://www.vcluster.com/docs

* vCluster Labs product support: support@vcluster.com

* Community support: `vCluster community Slack <https://slack.vcluster.com/>`__ and
  `GitHub issues <https://github.com/loft-sh/vcluster/issues>`__


*******************
Related Information
*******************

* `GPU and accelerator support in vCluster <https://www.vcluster.com/docs/vcluster/overview/gpu-and-accelerator-support>`__

* `vCluster Standalone <https://www.vcluster.com/docs/vcluster/deploy/control-plane/binary>`__

* `Private nodes <https://www.vcluster.com/docs/vcluster/deploy/worker-nodes/private-nodes>`__

* `vCluster in the CNCF Certified Kubernetes conformance results <https://github.com/cncf/k8s-conformance/tree/master/v1.36/vcluster-standalone>`__
