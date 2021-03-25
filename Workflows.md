# Workflows

| Attribute       | Comment         |
|:--------------- |:--------------- |
| workflow_id     | workflow id     |
| workflow_name   | workflow name   |
| workflow_run_id | run id          |
| created_at      |                 |
| updated_at      |                 |
| state           | active/inactive |

# Runs

| Attribute       | Comment           |
|:--------------- |:----------------- |
| workflow_id     | workflow id       |
| workflow_run_id | run id            |
| author          | unique user uuid  |
| commit_sha      |                   |
| pull_requests   |                   |
| state           | completed/running |
| event           | push/merge        |
| conclusion      | failure/success   |
