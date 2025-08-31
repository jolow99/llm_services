# Copyright Amazon.com, Inc. or its affiliates. All Rights Reserved.
# SPDX-License-Identifier: MIT-0.

FROM vllm/vllm-apertus

RUN pip freeze | grep numpy > /tmp/constraints.txt && \
    pip install --force-reinstall --constraint /tmp/constraints.txt git+https://github.com/swiss-ai/transformers.git@model/apertus