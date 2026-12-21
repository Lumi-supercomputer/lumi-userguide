# LATU

[lumi-k-docs]: ../../runjobs/lumi-k/getting-started/lumi_k_what_is.md
[kubeflow-docs]: https://www.kubeflow.org/docs/
[mlflow-docs]: https://mlflow.org/docs/latest/ml/
[firecrest-docs]: https://docs.csc.fi/supercomputing/firecrest/
[lumi-o-docs]: ../../storage/lumio/index.md
[kf-env]: https://kf.apps.lumi-k.eu/
[mlops-tutorial]: https://github.com/lumi-ai-factory/latu-mlops-tutorials
[robot-account]: https://docs.csc.fi/accounts/how-to-create-new-user-account/index.html#getting-a-machine-to-machine-robot-account

## Overview

LATU (LUMI AI Training & Use), the LUMI AI Factory MLOps service, brings together tools for developing, training and deploying ML models. It lets you manage ML workflows throughout the development lifecycle, all in one user interface.

One of the main tools in the service is **[Kubeflow][kubeflow-docs]**, which runs and orchestrates machine learning workloads on Kubernetes. **[MLflow][mlflow-docs]** is used for tracking experiments, managing models, and monitoring the results of training runs.

At the heart of the service is access to LUMI. Our custom Kubeflow Trainer `remote` runtime makes it possible to run jobs on LUMI directly from Kubeflow. The runtime uses **[FirecREST][firecrest-docs]** behind the scenes to transfer files, submit jobs, and monitor their execution on LUMI.

**[LUMI-O][lumi-o-docs]** provides object storage for project-related data and artifacts. It can be used to store datasets, trained models, scripts, and other files needed throughout the machine learning lifecycle, making them accessible to workloads running in the service.

This allows users to take advantage of LUMI's HPC resources and project storage through the familiar Kubeflow workflow, without having to interact with FirecREST or manually manage jobs on LUMI.

The service runs on **[LUMI-K][lumi-k-docs]**, the Kubernetes platform of LUMI.

## Terms

| Term | Meaning |
|---|---|
| **LATU** | LUMI AI Training & Use, the LUMI AI Factory MLOps service: Kubeflow, MLflow, KServe and the `remote` runtime, set up to work together with LUMI and LUMI-O |
| **LUMI-K** | The Kubernetes platform of LUMI that LATU runs on |
| **Kubeflow project** | Your project in Kubeflow (`kf-...`), with its own MLflow |
| **LUMI project** | Your LUMI computing project (`project_<number>`); LUMI jobs use its billing units |
| **Workspace** | Your JupyterLab in Kubeflow |
| **`remote` runtime** | Our Kubeflow Trainer runtime that runs training jobs on LUMI: it submits them to Slurm via FirecREST |
| **Credential Secret** | The FirecREST and LUMI-O keys a LUMI job runs with: the robot account's `lumi-robot` or your own `lumi-<you>` |

## Who is it for

LATU is for users who want to build and automate ML workflows and focus on their models rather than managing the infrastructure around them.

Whether you are building your first automated pipeline or running complex, resource-intensive workloads, the service provides tools to simplify and automate the work around your models.

!!! success "No LUMI login needed"

    With Kubeflow and the `remote` runtime, you can use LUMI's HPC resources directly from your Kubeflow notebooks and pipelines.

    You can submit and run jobs on LUMI without logging in to LUMI or using FirecREST yourself. You provide the Slurm script, and the `remote` runtime transfers the files, submits the job and monitors it.

## Getting started

**New here?** Follow the [LATU tutorial][mlops-tutorial]. Its README lists what you need and guides you through the setup step by step. [Using LATU in your own work](using-latu.md) is the reference once you know the basics.

In short:

1. **Make sure** you have an active LUMI project with access to LUMI, LUMI-K, and LUMI-O. We strongly recommend a [robot account][robot-account] for the LUMI project: without one, every user needs a personal FirecREST token that expires every 24 hours.
2. **Log in** to CSC's [Kubeflow][kf-env]. Create a Kubeflow project for your work in **Projects → + New Project**, and a workspace (your JupyterLab) in **Workspaces → Create workspace**. The README of the [LATU tutorial][mlops-tutorial] lists workspace settings that work for it.
3. **Set up** the Kubeflow project and your credentials, as described in [Using LATU in your own work](using-latu.md#setting-up-a-kubeflow-project). The [LATU tutorial][mlops-tutorial] does it step by step.
4. **Start working** using Kubeflow and the available MLOps tools.

Once the setup is finished, you can create and run your machine learning workloads through Kubeflow and use LUMI's HPC resources with the `remote` runtime.

[Using LATU in your own work](using-latu.md) describes how to run jobs on LUMI, where their files go, how to use LATU in pipelines, and the helper tools of the [LATU tutorial][mlops-tutorial].
