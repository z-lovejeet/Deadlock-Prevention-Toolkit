# README update queue

Each `NN.patch` is one small change to the project README, with its commit message in `NN.msg`.
The workflow in `.github/workflows/readme-queue.yml` applies the lowest-numbered patch once a day at 12:00 IST, commits it, and removes it from this folder. When the folder holds no patches, the workflow does nothing.
