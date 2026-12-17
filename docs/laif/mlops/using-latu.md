# Using LATU in your own work

[mlops-tutorial]: https://github.com/lumi-ai-factory/latu-mlops-tutorials
[kf-trainer]: https://www.kubeflow.org/docs/components/trainer/
[kfp-docs]: https://www.kubeflow.org/docs/components/pipelines/
[lumi-o-auth]: https://auth.lumidata.eu
[robot-account]: https://docs.csc.fi/accounts/how-to-create-new-user-account/index.html#getting-a-machine-to-machine-robot-account
[firecrest-token]: https://my.csc.fi/firecrest-token

This page describes how to use [LATU](latu.md) with your own code and data. The [LATU tutorial][mlops-tutorial] goes through the same steps with a complete example, and its [helper tools](#helper-tools) do most of the setup for you.

## Setting up a Kubeflow project

A Kubeflow project needs a few Kubernetes Secrets. One project member creates the shared Secrets once per project. Every member creates their own `lumi-<you>`: notebooks and pipelines use its LUMI-O keys.

| Secret | Contents | Created by | Helper |
|---|---|---|---|
| `mlflow-server-secret` | LUMI-O keys for the project's MLflow | one member, once per project | `mlflow_server.create_secret()` |
| `lumi-robot` (recommended) | The [robot account][robot-account]'s username and password, and LUMI-O keys | one member, once per project | `credentials.create_robot()` |
| `lumi-<you>` | Your LUMI-O keys, and your FirecREST token if you run jobs as yourself | every member | `credentials.create()` |

Every Kubeflow project has its own MLflow, which starts once `mlflow-server-secret` exists. MLflow stores its artifacts in LUMI-O. Notebooks and LUMI jobs send artifacts through the MLflow server, so they never need these keys.

A credential Secret (`lumi-robot` or `lumi-<you>`) is what a LUMI job runs with. Its name must start with `lumi-`. A job with `lumi-robot` runs on LUMI as the project's robot account, which gets new FirecREST tokens itself. FirecREST needs the robot account's username and password; CSC sends the password by SMS. The SSH keys mentioned on the robot account page are not needed. With `lumi-robot`, you don't need a FirecREST token of your own. To run jobs as yourself, get a personal FirecREST token at [my.csc.fi][firecrest-token] and add it to `lumi-<you>`. It expires every 24 hours: add or renew it with `credentials.update_token()`.

Create the LUMI-O keys at [auth.lumidata.eu][lumi-o-auth] for the LUMI project. LUMI-O keys belong to the project, so every member's keys reach the same buckets. Use a separate key pair for `lumi-robot` and for MLflow, so that they can be renewed without touching anyone's own keys. The keys expire after the period you choose when you create them, and you can extend it while they are still valid (see [LUMI-O access and authentication](../../storage/lumio/auth-lumidata-eu.md)).

!!! warning "Secrets are shared within the Kubeflow project"

    Members of a Kubeflow project can open each other's workspaces, and code in a workspace has the same rights in the project as a member: it can, for example, read every member's credential Secret and `lumi-robot`. Add to a project only people you trust with your LUMI keys, and run jobs only with your own credential Secret or `lumi-robot`.

Without the helpers, create a credential Secret with these keys:

| Key | Value |
|---|---|
| `FIRECREST_TOKEN` | Your FirecREST token (personal Secret, only to run jobs as yourself) |
| `FIRECREST_CLIENT_ID`, `FIRECREST_CLIENT_SECRET` | The robot account's username and password (`lumi-robot`) |
| `FIRECREST_URL` | `https://api.lumi.csc.fi/v1` |
| `FIRECREST_MACHINE` | `lumi` |
| `FIRECREST_ACCOUNT` | Your LUMI project, `project_<number>` |
| `FIRECREST_REMOTE_PATH` | The folder for the job files on LUMI, e.g. `/scratch/project_<number>` |
| `S3_ENDPOINT_URL` | `https://lumidata.eu` |
| `S3_REGION` | `lumi-prod` |
| `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY` | The LUMI-O keys |
| `AWS_S3_SIGNATURE_VERSION` | `s3v4` |
| `AWS_EC2_METADATA_DISABLED` | `true` |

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

The training code comes either from LUMI-O with `script-uri`, or as a Python function given as the `func` argument to `CustomTrainer`. With `script-uri`, the `func` argument is still required by the `CustomTrainer` API, but the `remote` runtime ignores it. With `func`, only the function's code goes to LUMI: the `packages_to_install` and `env` arguments of `CustomTrainer` are ignored, so install packages and set variables in the Slurm script. If a required annotation is missing, `train()` fails right away with the reason.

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

client.wait_for_job_status(job_id, timeout=3600)  # waits at most an hour; the default is 10 minutes

print(f"Training job completed successfully: {job_id}")
```

The helper [`credentials.user()`](#helper-tools) returns your Kubeflow username.

The `remote` runtime handles transferring the files to LUMI, submitting the Slurm job, and monitoring its execution. The job's files go to a folder of their own on LUMI (see [Files on LUMI](#files-on-lumi)). The Slurm script sets the LUMI resources and runs the training script (see [Writing the Slurm and training scripts](#writing-the-slurm-and-training-scripts)).

You can check the pod logs after the job is completed:
```python
print("\n".join(TrainerClient().get_job_logs(name=job_id, step="node-0")))
```

The pod log shows what the `remote` runtime did and, if the job completed, the job's output. If the job fails on LUMI, the error messages are in the Slurm output files. [`lumi.fetch_slurm_logs()`](#helper-tools) fetches them without logging in to LUMI.

Deleting the TrainJob, or a wait that times out, does not cancel the Slurm job: it keeps running on LUMI and uses the project's billing units. To stop it, cancel it on LUMI with `scancel <Slurm job ID>`. The TrainJob's annotation `remote.trainer.kubeflow.org/job-id` has the ID.

For a complete example, see the [LATU tutorial][mlops-tutorial].

## Files on LUMI

Every job gets a folder of its own on LUMI:

```text
<remote path>/kf_output/<user>/<date>/<TrainJob name>/
├── <Slurm script>           from slurm-uri
├── <training script>        from script-uri, or script.py for a Python function
├── .env                     LUMI-O keys and MLflow token
├── firecrest-<job ID>.out   Slurm output
├── firecrest-<job ID>.err   Slurm errors
└── ...                      anything else the job writes here
```

- `<remote path>` is `FIRECREST_REMOTE_PATH` in the credential Secret, `<user>` is the `user` annotation in lowercase letters, digits and dashes (`unknown` without it), and `<date>` is the day the job was submitted.
- The Slurm job runs in this folder, so relative paths in your scripts point here. Each job has its own folder, so it is a safe place for temporary files: jobs that run at the same time do not overwrite each other's files.
- The files belong to the LUMI account that the job ran as: you, or the robot account with `lumi-robot`.
- Only the job's owner can read `.env`.
- The `remote` runtime does not copy anything back to Kubeflow and does not delete the folder. Save the results you need in LUMI-O or MLflow, and remove old job folders on LUMI, e.g. with `rm -r`: they also contain keys in `.env`. See [Data storage options](../../storage/index.md) for the rules of the scratch area.

## Writing the Slurm and training scripts

The Slurm script sets the LUMI resources and runs the training script. In the script:

- Run `source .env` to get the LUMI-O and MLflow variables.
- Write the output to `firecrest-%j.out` and `firecrest-%j.err` (`#SBATCH --output` and `#SBATCH --error`). The `remote` runtime prints them in the pod log when the job completes, and `lumi.fetch_slurm_logs()` looks for them by these names.
- Run the training script by its file name: the name from `script-uri`, or `script.py` for a Python function.

For example:

```bash
#!/bin/bash
#SBATCH --job-name=my-training
#SBATCH --account=project_<number>
#SBATCH --partition=small-g
#SBATCH --time=00:15:00
#SBATCH --nodes=1
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=1
#SBATCH --gpus-per-task=1
#SBATCH --mem=8G
#SBATCH --output=firecrest-%j.out
#SBATCH --error=firecrest-%j.err

module purge
module use /appl/local/csc/modulefiles/
module load pytorch

source .env

# Print the output right away, so that it is in the log even if the job is cancelled
export PYTHONUNBUFFERED=1

srun python3 ./training_script.py
```

`.env` sets these variables:

| Variable | Contents |
|---|---|
| `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `S3_ENDPOINT_URL`, `S3_REGION` | The LUMI-O keys of the credential Secret |
| `MLFLOW_TRACKING_URI`, `MLFLOW_TRACKING_TOKEN` | The project's MLflow. The token is valid for 48 hours from the job's submission. Not set if the project has no MLflow. |
| `TRAINJOB_USER` | Your Kubeflow username from the `user` annotation, in the same form as the folder name. Not set without the annotation. |

The training script reads its data from LUMI-O and saves its results there or in MLflow:

```python
import os

import boto3
import mlflow
from botocore.config import Config

s3 = boto3.client(
    "s3",
    endpoint_url=os.environ["S3_ENDPOINT_URL"],
    aws_access_key_id=os.environ["AWS_ACCESS_KEY_ID"],
    aws_secret_access_key=os.environ["AWS_SECRET_ACCESS_KEY"],
    # boto3 1.36 and newer add checksums by default, which can make uploads to LUMI-O fail
    config=Config(request_checksum_calculation="when_required", response_checksum_validation="when_required"),
)
s3.download_file("<your-data-bucket>", "data.csv", "data.csv")

# MLflow reads the token from MLFLOW_TRACKING_TOKEN
mlflow.set_tracking_uri(os.environ["MLFLOW_TRACKING_URI"])
mlflow.set_experiment("my-experiment")

# Without the tag, MLflow shows the LUMI account that ran the job as the run's creator
user = os.getenv("TRAINJOB_USER")
with mlflow.start_run(tags={"mlflow.user": user} if user else None):
    mlflow.log_param("epochs", 10)
    # ... train, log metrics and the model ...

s3.upload_file("results.csv", "<your-data-bucket>", "results.csv")
```

## Pipelines

A [Kubeflow pipeline][kfp-docs] runs a LUMI job the same way as a notebook: a pipeline component calls `train()` and waits for the job. Make the credential Secret and the user pipeline parameters, so that each run sets them:

```python
from kfp import dsl


# Python 3.10 or newer gets the same Kubeflow SDK as your workspace
@dsl.component(base_image="python:3.11", packages_to_install=["kubeflow"])
def train_on_lumi(slurm_uri: str, script_uri: str, credentials: str, user: str):
    from kubeflow.trainer import CustomTrainer, TrainerClient
    from kubeflow.trainer.options import Annotations

    client = TrainerClient()
    job_id = client.train(
        runtime=client.get_runtime("remote"),
        trainer=CustomTrainer(
            func=lambda *args, **kwargs: None,
            num_nodes=1,
            resources_per_node={"cpu": 1, "memory": "1Gi"},
        ),
        options=[
            Annotations({
                "remote.trainer.kubeflow.org/slurm-uri": slurm_uri,
                "remote.trainer.kubeflow.org/script-uri": script_uri,
                "remote.trainer.kubeflow.org/credentials": credentials,
                "remote.trainer.kubeflow.org/user": user,
            })
        ],
    )
    # Fails the step if the job fails or takes longer than the timeout (seconds)
    client.wait_for_job_status(job_id, status={"Complete"}, timeout=3600)


@dsl.pipeline(name="train-on-lumi")
def train_pipeline(credentials: str = "lumi-robot", user: str = "<your-kubeflow-username>"):
    train_on_lumi(
        slurm_uri="s3://<your-training-bucket-name>/slurm_script.sh",
        script_uri="s3://<your-training-bucket-name>/training_script.py",
        credentials=credentials,
        user=user,
    ).set_caching_options(False)  # run the training every time
```

Compile the pipeline with `kfp.compiler.Compiler().compile(train_pipeline, "train_pipeline.yaml")` and upload the YAML file in the Kubeflow Pipelines UI. The run form asks for `credentials` and `user`.

Pipeline steps that use LUMI-O themselves need the LUMI-O keys. The helper [`attach_aws_secret()`](#helper-tools) (`from utils.kfp import attach_aws_secret`) gives a step the keys of a credential Secret as environment variables.

## Serving models with KServe

KServe can serve models from the project's MLflow in the Kubeflow cluster. The Kubeflow cluster has no GPUs, so KServe runs on CPUs, which limits it to small models. Pipeline 202 of the [LATU tutorial][mlops-tutorial] deploys a model with KServe as an example. The tutorial's helper `kserve.setup()` creates the resources KServe needs, once per project.

## Troubleshooting

| What happens | Why, and what to do |
|---|---|
| `train()` fails right away | A required annotation is missing or wrong. The error message says which. |
| `train()` succeeds, but the job never starts and the wait times out | The credential Secret does not exist, so the job's pod cannot start. Check its name; `credentials.check()` checks your own. |
| The job fails on LUMI | The error messages are in the Slurm output files: fetch them with `lumi.fetch_slurm_logs()`. |
| The Slurm errors say `No such file or directory` about a name in `<...>` | A placeholder is left in the Slurm script: the shell reads `<` as a file to read from. |
| The wait timed out, but the job still runs on LUMI | Cancel it on LUMI with `scancel` (see [Running jobs on LUMI](#running-jobs-on-lumi-with-the-remote-runtime)). |
| A pipeline run looks like it is still running, although a step has failed | Failed steps are retried a few times. Open the step's logs in the Kubeflow Pipelines UI. |
| A pipeline step fails without a log | It asks for more memory or CPU than the Kubeflow project allows, so it was not started at all. |

## Helper tools

The `utils` folder of the [LATU tutorial][mlops-tutorial] contains small Python modules for the setup and the everyday tasks on this page. They are plain Python: copy the folder to your own project in your workspace, or clone the tutorial repository and add it to your path:

```python
import sys

sys.path.insert(0, "/path/to/latu-mlops-tutorials")

from utils import credentials, lumi
```

The helpers work only in a Kubeflow workspace, because they use the workspace's access to the Kubernetes API. Functions that need a password or a secret key ask for it when they run, so it is not saved in the notebook. The modules need the packages `kubernetes`, `pyfirecrest` (`lumi`), `boto3` (`mlflow_server`) and `kfp[kubernetes]` (`kfp`).

| Module | Function | What it does |
|---|---|---|
| `credentials` | `create(lumi_project, remote_path, lumi_o_access_key)` | Creates your credential Secret `lumi-<you>`. Asks for your LUMI-O secret key and FirecREST token; leave the token empty if you run jobs with `lumi-robot`. |
| | `create_robot(robot_id, lumi_project, remote_path, lumi_o_access_key)` | Creates the project's `lumi-robot`. Asks for the robot account's password and the LUMI-O secret key. |
| | `update_token()` | Adds or replaces the FirecREST token in your credential Secret. |
| | `user()`, `secret_name()` | Your Kubeflow username and the name of your credential Secret. |
| | `load()` | The contents of your credential Secret, e.g. for a boto3 client in a notebook. |
| | `check()` | Prints whether your credential Secret exists. |
| `lumi` | `fetch_slurm_logs(trainjob_name, output_dir=".", num_lines=20)` | Prints the Slurm job's state, exit code and the last `num_lines` lines of its logs, and saves the logs as `firecrest-<job ID>.out` and `.err` in `output_dir`. Uses the credential Secret the job ran with. |
| `kfp` | `attach_aws_secret(task, credentials)` | Gives a pipeline step the LUMI-O keys of a credential Secret. |
| `mlflow_server` | `create_secret(lumi_o_access_key)` | Creates `mlflow-server-secret` and the MLflow bucket. Asks for the LUMI-O secret key. |
| | `renew_keys(lumi_o_access_key)` | Replaces MLflow's LUMI-O keys, e.g. before they expire. Asks for the new secret key, tests the keys, restarts MLflow and updates KServe's copy. |
| | `check()` | Prints whether the project's MLflow is running. |
| `kserve` | `setup()` | Creates the resources KServe needs, once per project: `s3creds`, a copy of MLflow's LUMI-O keys, and the ServiceAccount `kserve-sa`. |
| `k8s` | `create_secret(secret_name, data)`, `load_secret(secret_name)`, `patch_secret(secret_name, data)` | Creates, reads and updates Secrets in the Kubeflow project. `data` is a dict of keys and values. |
