Welcome to the retinanet-examples wiki!

This fork is intended as a quickstart for the [Nvidia Real-time Redaction App](https://devblogs.nvidia.com/real-time-redaction-app-nvidia-deepstream-part-1-training/). This repo contains instructions, code, and examples allowing you to skip the training portion of part 1 and jump immediately to [part 2](https://devblogs.nvidia.com/real-time-redaction-app-nvidia-deepstream-part-2-deployment/): deploying on a Jetson device.

For history, background, and some details on the training data see the [wiki](https://github.com/krisk84/retinanet_for_redaction_with_deepstream/wiki) in my other fork.

All of my branches and instructions assume deployment on a Jetson device running the latest JetPack (L4T Release 32 with JetPack 4.3).

# Quickstart

1. Generally follow the instructions in part 2 but clone this repo instead of the Nvidia repo from step 1:

`git clone https://github.com/krisk84/retinanet-examples.git && cd retinanet-examples`

2. Run `./get_redaction.sh` to download my training data (60k iterations by default).

3. Follow the rest of the Nvidia part 2 tutorial.

4. Profit?

