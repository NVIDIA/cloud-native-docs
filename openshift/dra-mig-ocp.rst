.. Date: Dec 03 2026
.. Author: nbugrovs

.. _dra-mig-ocp:

#########################################################################
Configuring and Verifying DynamicMIG with the DRA Driver on OpenShift
#########################################################################

************
Introduction
************

DynamicMIG extends the DRA-based GPU allocation workflow described in :ref:`dra-gpu-ocp` with on-demand Multi-Instance GPU partitioning.
The DRA driver creates and destroys MIG partitions when workloads request them, so you do not pre-configure partition geometry on the node.

``DynamicMIG`` is an **alpha** feature gate of the DRA driver and is disabled by default.

This guide is validated on Red Hat OpenShift Container Platform 4.22.24 and 5.0.3 with GPU Operator ${version}.
DynamicMIG is validated on A100, H100 and B200 GPUs.
The commands are identical on both OpenShift versions.
The only difference is the ``DRAPartitionableDevices`` feature gate, which OCP 5.0 enables by default and which you must enable explicitly on OCP 4.22.

.. important::

   A cluster can have either a ``GPUCluster`` resource for DRA or a ``ClusterPolicy`` resource for the Device Plugin, but not both.
   This page assumes the DRA installation from :ref:`dra-gpu-ocp` as its starting point.

*************
Prerequisites
*************

* Red Hat OpenShift Container Platform 4.22 or later.
* The DRA installation from :ref:`dra-gpu-ocp` completed, with NFD running and the GPU Operator installed.
* A MIG-capable GPU, such as an A100, H100, or B200.
* The GPU driver version must be 580 or later.

On OCP 4.22, you must enable the ``DRAPartitionableDevices`` feature gate before you install the GPU Operator:

.. code-block:: console

   $ cat <<EOF | oc apply -f -
   apiVersion: config.openshift.io/v1
   kind: FeatureGate
   metadata:
     name: cluster
   spec:
     featureSet: CustomNoUpgrade
     customNoUpgrade:
       enabled:
       - DRAPartitionableDevices
   EOF

The ``CustomNoUpgrade`` feature set blocks cluster upgrades.
OCP 5.0 enables ``DRAPartitionableDevices`` by default, and no ``FeatureGate`` resource is required.

Newly installed OCP 5.0 clusters use RHCOS 10 nodes, where the default driver image fails to load kernel modules.
Refer to :ref:`openshift-known-issues-ocp5-default-driver` for the affected driver versions and the workaround before you create the ``NVIDIADriver`` resource.
OCP 4.22 clusters use RHCOS 9 nodes, where the default driver image works unchanged.

*****************
Enable DynamicMIG
*****************

Create the ``GPUCluster`` resource with the ``DynamicMIG`` feature gate before you create the ``NVIDIADriver`` resource.
The ``GPUCluster`` controller assigns the ``nvidia.com/gpu.deploy.*`` placement labels that all operands select on.

#. Extract the default ``GPUCluster`` example from the CSV, add the ``DynamicMIG`` feature gate, and apply it:

   .. code-block:: console

      $ oc get csv -n nvidia-gpu-operator $STARTING_CSV -o jsonpath='{.metadata.annotations.alm-examples}' \
        | jq -r 'map(select(.kind == "GPUCluster")) | .[0]' \
        | jq '.spec.draDriver.featureGates = {"DynamicMIG": true}' \
        | oc apply -f -

   *Example Output*

   .. code-block:: console

      gpucluster.nvidia.com/gpu-cluster created

   ``DynamicMIG`` is mutually exclusive with ``PassthroughSupport``, ``NVMLDeviceHealthCheck``, and ``MPSSupport``.
   The driver refuses to start if you enable any of these gates together.

#. If the ``GPUCluster`` resource already exists from the DRA installation in :ref:`dra-gpu-ocp`, add the feature gate to the existing resource instead:

   .. code-block:: console

      $ oc patch gpucluster gpu-cluster -n nvidia-gpu-operator --type merge \
        -p '{"spec":{"draDriver":{"featureGates":{"DynamicMIG":true}}}}'

#. Create the ``NVIDIADriver`` resource as described in :ref:`dra-gpu-ocp`.

.. note::

   On Ampere GPUs, such as the A100, MIG mode must be enabled and current before the DRA kubelet plugin starts, because these GPUs cannot toggle MIG mode without a GPU reset.
   ``nvidia-smi -mig 1`` on a GPU that is in use only sets the pending mode, and the current mode stays ``Disabled`` until the GPU resets.
   If the plugin starts while the mode is disabled, it publishes a non-partitionable resource slice, and you must restart it after the mode becomes current.
   To enable MIG mode, free the GPU by deleting the DRA kubelet plugin and DCGM exporter pods, set the pending mode, and reboot the node:
   the pending mode becomes current at GPU initialization during boot.
   Hopper and later architectures, such as the H100 and B200, enable MIG mode on demand and require no manual step.

   .. code-block:: console

      $ oc exec -n nvidia-gpu-operator <driver-pod> -c nvidia-driver-ctr -- nvidia-smi --query-gpu=mig.mode.current,mig.mode.pending --format=csv

   *Example Output*

   .. code-block:: console

      mig.mode.current, mig.mode.pending
      Disabled, Disabled

   .. code-block:: console

      $ oc delete pod -n nvidia-gpu-operator -l app=nvidia-dra-driver-kubelet-plugin
      $ oc delete pod -n nvidia-gpu-operator -l app=nvidia-dcgm-exporter-dra
      $ oc exec -n nvidia-gpu-operator <driver-pod> -c nvidia-driver-ctr -- nvidia-smi -mig 1

   After the node returns ``Ready``, confirm that the mode is current, then restart the plugin:

   .. code-block:: console

      $ oc exec -n nvidia-gpu-operator <driver-pod> -c nvidia-driver-ctr -- nvidia-smi --query-gpu=mig.mode.current,mig.mode.pending --format=csv

   *Example Output*

   .. code-block:: console

      mig.mode.current, mig.mode.pending
      Enabled, Enabled

   .. code-block:: console

      $ oc delete pod -n nvidia-gpu-operator -l app=nvidia-dra-driver-kubelet-plugin

***********************
Verify the installation
***********************

#. Confirm that all managed pods are running:

   .. code-block:: console

      $ oc get pods -n nvidia-gpu-operator

   *Example Output*

   .. code-block:: console

      NAME                                            READY   STATUS    RESTARTS   AGE
      gpu-operator-69c4cbdbc5-94qtw                   1/1     Running   0          51m
      nvidia-dcgm-exporter-dra-wfg2b                  1/1     Running   1          26m
      nvidia-dra-driver-controller-78764c99f6-k9hrh   1/1     Running   1          47m
      nvidia-dra-driver-kubelet-plugin-2glzl          2/2     Running   0          8m3s
      nvidia-dra-validator-pfnhc                      1/1     Running   1          47m
      nvidia-gpu-driver-rhel10-67c949f55d-f7hzv       2/2     Running   0          8m13s

#. Confirm that the device class objects are available:

   .. code-block:: console

      $ oc get deviceclass

   *Example Output*

   .. code-block:: console

      NAME                                        AGE
      compute-domain-daemon.nvidia.com            16m
      compute-domain-default-channel.nvidia.com   16m
      gpu.nvidia.com                              16m
      mig.nvidia.com                              16m
      vfio.gpu.nvidia.com                         16m

#. Confirm that the resource slices advertise the GPU and every possible MIG partition:

   .. code-block:: console

      $ oc get resourceslices -o json | jq -r '[.items[] | select(.spec.devices != null) | .spec.devices[] | select(.name | test("mig")) | .name] | length'

   *Example Output*

   .. code-block:: console

      25

   .. code-block:: console

      $ oc get resourceslices -o json | jq -r '.items[] | select(.spec.devices != null) | .spec.devices[] | select(.name | test("mig")) | .name' | sed 's/gpu-0-mig-//;s/-[0-9]*$//' | sort | uniq -c

   *Example Output*

   .. code-block:: console

      4 1g10gb-15
      7 1g5gb-19
      7 1g5gb-me-20
      3 2g10gb-14
      2 3g20gb-9
      1 4g20gb-5
      1 7g40gb-0

   This output shows the complete MIG partition geometry of the GPU.
   If the count is zero, the DRA kubelet plugin started before the MIG mode was current, which occurs on Ampere GPUs.
   Restart the plugin as described in the note in `Enable DynamicMIG`_.

****************************
Running DynamicMIG workloads
****************************

Request any MIG device
======================

#. Create a project and a ``ResourceClaimTemplate`` object that uses the ``mig.nvidia.com`` device class, then a pod that references it:

   .. code-block:: console

      $ cat <<EOF | oc create -f -
      apiVersion: resource.k8s.io/v1
      kind: ResourceClaimTemplate
      metadata:
        namespace: mig-example
        name: any-mig
      spec:
        spec:
          devices:
            requests:
            - name: mig
              exactly:
                deviceClassName: mig.nvidia.com
      ---
      apiVersion: v1
      kind: Pod
      metadata:
        namespace: mig-example
        name: mig-pod
      spec:
        containers:
        - name: workload
          image: nvcr.io/nvidia/k8s/cuda-sample:vectoradd-cuda12.5.0-ubi8
          command: ["bash", "-c"]
          args: ["nvidia-smi -L; sleep 9999"]
          resources:
            claims:
            - name: mig
        resourceClaims:
        - name: mig
          resourceClaimTemplateName: any-mig
      EOF

#. Verify that the pod was allocated a MIG device:

   .. code-block:: console

      $ oc exec -n mig-example mig-pod -- nvidia-smi -L

   *Example Output*

   .. code-block:: console

      GPU 0: NVIDIA A100-PCIE-40GB (UUID: GPU-1785aa6b-6edf-f58e-2e29-f6ccd30f306f)
        MIG 1g.10gb     Device  0: (UUID: MIG-8484ddc5-b7f1-5d58-aa10-189e32fb3906)

#. Confirm that the partition was created on demand.
   The node had no MIG devices configured before the claim.
   The ``nvidia-smi`` output in the driver container now shows the instance that the DRA driver created:

   .. code-block:: console

      $ oc exec -n nvidia-gpu-operator <driver-pod> -c nvidia-driver-ctr -- nvidia-smi | sed -n '/MIG devices/,$p' | sed -n '5,7p'

   *Example Output*

   .. code-block:: console

      |==================+==================================+===========+=======================|
      |  0    5   0   0  |              30MiB /  9984MiB    | 14      0 |  1   0    1    0    0 |

Select a MIG profile with a CEL selector
========================================

#. Add a selector to the request:

   .. code-block:: yaml

      spec:
        spec:
          devices:
            requests:
            - name: mig
              exactly:
                deviceClassName: mig.nvidia.com
                selectors:
                - cel:
                    expression: "device.attributes['gpu.nvidia.com'].profile == '1g.5gb'"

#. Create a pod that references the template, then verify the allocated profile:

   .. code-block:: console

      $ oc exec -n mig-example mig-profile-pod -- nvidia-smi -L

   *Example Output*

   .. code-block:: console

      GPU 0: NVIDIA A100-PCIE-40GB (UUID: GPU-1785aa6b-6edf-f58e-2e29-f6ccd30f306f)
        MIG 1g.5gb      Device  0: (UUID: MIG-ae309e2b-bdc4-5238-bca2-a04ac9897153)

Request multiple MIG devices from the same GPU
===============================================

#. Combine two requests with a ``matchAttribute`` constraint on the parent GPU UUID:

   .. code-block:: yaml

      spec:
        spec:
          devices:
            requests:
            - name: mig-small
              exactly:
                deviceClassName: mig.nvidia.com
                selectors:
                - cel:
                    expression: "device.attributes['gpu.nvidia.com'].profile == '1g.5gb'"
            - name: mig-medium
              exactly:
                deviceClassName: mig.nvidia.com
                selectors:
                - cel:
                    expression: "device.attributes['gpu.nvidia.com'].profile == '2g.10gb'"
            constraints:
            - requests: []
              matchAttribute: "gpu.nvidia.com/parentUUID"

#. Create a pod that references the template, then verify the devices:

   .. code-block:: console

      $ oc exec -n mig-example multi-mig-pod -- nvidia-smi -L

   *Example Output*

   .. code-block:: console

      GPU 0: NVIDIA A100-PCIE-40GB (UUID: GPU-1785aa6b-6edf-f58e-2e29-f6ccd30f306f)
        MIG 2g.10gb     Device  0: (UUID: MIG-3b2131a7-3cf5-5637-8866-6ed1be68093f)
        MIG 1g.5gb      Device  1: (UUID: MIG-5ca452bd-ce72-56c3-b948-5b443fc2a93c)

Verify isolation with concurrent workloads
==========================================

#. Run two pods with different profiles and a CUDA sample workload in each.
   Each pod sees only its own memory and SM budget:

   .. code-block:: console

      $ oc exec -n mig-example iso-a -- nvidia-smi | grep -E 'MiB /'
      30MiB /  4864MiB    | 14      0

      $ oc exec -n mig-example iso-b -- nvidia-smi | grep -E 'MiB /'
      59MiB /  9984MiB    | 28      0

      $ oc exec -n mig-example iso-a -- /cuda-samples/vectorAdd | tail -1
      Test PASSED

      $ oc exec -n mig-example iso-b -- /cuda-samples/vectorAdd | tail -1
      Test PASSED

*********
Teardown
*********

Delete the workload pods and their resource claims, or delete the whole project.
The DRA driver automatically destroys the partitions it created:

.. code-block:: console

   $ oc delete project mig-example
   $ oc exec -n nvidia-gpu-operator <driver-pod> -c nvidia-driver-ctr -- nvidia-smi | sed -n '/MIG devices/,$p' | sed -n '5,7p'

*Example Output*

.. code-block:: console

   |==================+==================================+===========+=======================|
   |  No MIG devices found                                                                   |

.. warning::

   Do not run ``nvidia-smi mig`` or ``mig-parted`` on the node while the DRA kubelet plugin is running.
   Manual partition changes conflict with the driver's partition state and cause pod preparation or cleanup to fail.

****************
Troubleshooting
****************

* **No MIG partitions in the resource slices**: the DRA kubelet plugin discovered the GPU before the MIG mode was current.
  Check ``oc logs <plugin-pod> -c gpus | grep -i "MIG mode"``, then delete the plugin pod after the mode is current.
* **Driver pod crash-loops with the ``unzboot`` copy error**: the driver image is not compatible with the node OS.
  Refer to :ref:`openshift-known-issues-ocp5-default-driver` for the affected versions and the workaround.
* **All operator pods Pending after a driver change or node reboot**: the driver upgrade policy drains and cordons the node.
  Check ``oc get nodes`` for ``SchedulingDisabled`` and run ``oc adm uncordon <node>``.
* **DRA validator and DCGM exporter pods stay Pending**: with DynamicMIG enabled and MIG mode current, these pods request full GPUs and cannot be scheduled.
  The DynamicMIG workload path is not affected.
* **GPUCluster not ready with no operand pods**: the ``GPUCluster`` controller assigns the ``nvidia.com/gpu.deploy.*`` placement labels.
  With only an ``NVIDIADriver`` resource, nothing deploys.
  Create the ``GPUCluster`` resource, or label the node manually with ``nvidia.com/gpu.present=true``.
