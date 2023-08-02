Open Data Hub contains notebook images optimized with industry-leading tools and libraries required for data science workloads. Notebook images are pre-built and ready to be used immediately after OpenShift Data Science is installed or upgraded.

Workbench images are supported for a minimum of one year. Major updates to pre-configured notebook images occur approximately every six months. Therefore, two supported notebook images are typically available at any given time. If necessary, you can still access older notebook images from the registry, even if they are no longer supported. You can then add the older notebook images as custom notebook images to cater to the project’s specific requirements.

Open Data Hub contains the following workbench images with different variations:

| Workbenches          | ODH | RHODS | OS     | GPU | Runtimes |
|----------------------|-----|-------|--------|-----|----------|
| Jupyter Minimal      |  V  | V     | UBI8/9 | -   | -        |
| CUDA                 | V   | V     | UBI8/9 | V   | -        |
| Jupyter Data Science | V   | V     | UBI8/9 | -   | V        |
| Jupyter Tensorflow   | V   | V     | UBI8/9 | V   | V        |
| Jupyter PyTorch      | V   | V     | UBI8/9 | V   | V        |
| Jupyter TrustyAI     | V   | V     | UBI9   | -   | -        |
| Code Server          | V   | -     | C9S    | -   | -        |
| R Studio             | V   | -     | C9S    | V   | -        |
