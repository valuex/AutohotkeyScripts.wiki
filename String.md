
# Longtext, Continuation 
``` autohotkey
use_gpu:=0
gpu_id:=1
template:=
(LTrim
"use_gpu " use_gpu                                            " # 是否使用 GPU 。1表示使用，0表示不使用。
gpu_id " gpu_id                                              " # GPU id 。使用 GPU 时有效。"
)
MsgBox template

```