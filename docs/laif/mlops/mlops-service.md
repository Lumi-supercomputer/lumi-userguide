# LATU

[lumi-k-docs]: https://docs.lumi-supercomputer.eu/runjobs/lumi-k/getting-started/lumi_k_what_is/
[kubeflow-docs]: https://www.kubeflow.org/docs/
[mlflow-docs]: https://mlflow.org/docs/latest/ml/
[firecrest-docs]: https://docs.csc.fi/computing/firecrest/
[lumi-o-docs]: https://docs.lumi-supercomputer.eu/storage/lumio/
[kf-env]: https://kf.apps.lumi-k.eu/
[mlops-tutorial]: https://github.com/CSCfi/kubeflow-instructions-notebooks
[kf-trainer]: https://www.kubeflow.org/docs/components/trainer/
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

!!! success "No HPC expertise required"

    With Kubeflow and the `remote` runtime, you can access LUMI's HPC resources directly through the Kubeflow Dashboard.

    You can submit and run jobs on LUMI without logging in to LUMI or using FirecREST yourself. You provide the Slurm script, and the `remote` runtime transfers the files, submits the job and monitors it.

## Getting started

Getting started with LATU only requires a few steps.

1. **Make sure** you have an active LUMI project with access to LUMI, LUMI-K, and LUMI-O. We strongly recommend a [robot account][robot-account] for the LUMI project: without one, every user needs a personal FirecREST token that expires every 24 hours.
2. **Log in** to CSC's [Kubeflow][kf-env] and create a Kubeflow project for your work.
3. **Set up** your workspace and credentials by following the instructions in the [LATU tutorial][mlops-tutorial].
4. **Start working** using Kubeflow and the available MLOps tools.

Once the setup is finished, you can create and run your machine learning workloads through Kubeflow and use LUMI's HPC resources with the `remote` runtime.

**That's it.** You do not need to log in to LUMI separately or use FirecREST yourself. You write the Slurm script that sets the LUMI resources, and the `remote` runtime submits the job and monitors it.

## Running jobs on LUMI with the `remote` runtime

!!! note "Using the service effectively"

    The `remote` runtime, LUMI-O, and MLflow are designed to work together as part of your machine learning workflow. LUMI-O provides project storage for data and other artifacts, while MLflow tracks experiments and manages models, with its artifacts stored in LUMI-O.

    If you are not familiar with using LUMI-O or MLflow in your training scripts and Kubeflow pipelines, the [LATU tutorial][mlops-tutorial] provides short, practical examples showing how these components can be integrated into your own work.

The `remote` runtime is used in the same way as other [Kubeflow Trainer][kf-trainer] runtimes. The main difference is that the `remote` runtime executes the job on LUMI instead of in the Kubeflow cluster.

`num_nodes` and `resources_per_node` set the resources of the small pod in Kubeflow that submits and monitors the job, not the resources on LUMI. Keep them at the minimum values shown in the example below. The LUMI resources are set in the Slurm script.

The job is configured with annotations:

| Annotation | Description |
|---|---|
| `remote.trainer.kubeflow.org/slurm-uri` | S3 URI of the Slurm script in LUMI-O (required) |
| `remote.trainer.kubeflow.org/script-uri` | S3 URI of the training script in LUMI-O (optional) |
| `remote.trainer.kubeflow.org/credentials` | The credential Secret the job runs with on LUMI: the robot account `lumi-robot` (recommended) or your own Secret `lumi-<you>` (required) |
| `remote.trainer.kubeflow.org/user` | Your Kubeflow username, which names your folder on LUMI (required with `lumi-robot`) |

The training code comes either from LUMI-O with `script-uri`, or as a Python function given as the `func` argument to `CustomTrainer`. With `script-uri`, the `func` argument is still required by the `CustomTrainer` API, but the `remote` runtime ignores it. If a required annotation is missing, `train()` fails right away with the reason.

For example, when both scripts are stored in LUMI-O:
```python
from kubeflow.trainer import TrainerClient, CustomTrainer
from kubeflow.trainer.options import Annotations

client = TrainerClient()

# Update the path to point to your own LUMI-O bucket.
training_bucket = "<your-training-bucket-name>"

job_id = client.train(
    runtime=client.get_runtime("remote"),
    trainer=CustomTrainer(
        func=lambda *args, **kwargs: None, # Required dummy function when using script-uri
        num_nodes=1,
        resources_per_node={
            "cpu": 1,
            "memory": "1Gi"
        }
    ),
    options=[
        Annotations({
            "remote.trainer.kubeflow.org/slurm-uri":
                f"s3://{training_bucket}/slurm_script.sh",
            "remote.trainer.kubeflow.org/script-uri":
                f"s3://{training_bucket}/training_script.py",
            # The robot account (recommended), or your own Secret lumi-<you>
            "remote.trainer.kubeflow.org/credentials": "lumi-robot",
            # Required with lumi-robot: names your folder on LUMI
            "remote.trainer.kubeflow.org/user": "<your-kubeflow-username>"
        })
    ],
)

print(f"Submitted training job to LUMI: {job_id}")
print("Waiting for the job to complete...")

client.wait_for_job_status(job_id)

print(f"Training job completed successfully: {job_id}")
```

In the [LATU tutorial][mlops-tutorial], `credentials.user()` fills in your Kubeflow username.

The `remote` runtime handles transferring the files to LUMI, submitting the Slurm job, and monitoring its execution. The job's files go to `<remote path>/kf_output/<user>/<date>/<job>/` on LUMI, where `<remote path>` is the folder set in the credential Secret.

The Slurm script sets the LUMI resources and runs the training script. In the script:

- Run `source .env` to get the LUMI-O and MLflow variables.
- Write the output to `firecrest-%j.out` and `firecrest-%j.err` (`#SBATCH --output` and `#SBATCH --error`), so that the `remote` runtime finds it.
- Run the training script by its file name: the name from `script-uri`, or `script.py` for a Python function.

You can check the pod logs after the job is completed:
```python
print("\n".join(TrainerClient().get_job_logs(name=job_id, step="node-0")))
```

The pod log shows what the `remote` runtime did and, if the job completed, the job's output. If the job fails on LUMI, the error messages are in the Slurm output files. The [LATU tutorial][mlops-tutorial] shows how to fetch them without logging in to LUMI.

For a complete example, see the [LATU tutorial][mlops-tutorial].
