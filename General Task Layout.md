## General Layout of Behavioral Paradigm

Regardless of the specific task, the general layout of the behavioral paradigm is as follows:

<div style="text-align:center;">

```mermaid
stateDiagram-v2
    direction LR
    state "Mouse holds lever in rest position for x ms" as S
    state "Cue Onset" as C
    state "Mouse moves lever to certain position" as M
    state "Mouse gets reward or punishment" as R
    state "Intertrial Interval" as I
    S --> C
    C --> M
    M --> R
    R --> I
    I --> S
```
</div>

Specifics will vary depending on the task, but the general layout will remain the same. The specifics will be broken down according to the paradigm in following sections.